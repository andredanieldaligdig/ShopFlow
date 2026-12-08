# 06 - Architecture

Status: draft v1. Reflects decisions D1 to D8 in `01-decisions.md` and the ERD in `05-erd.md`.

## 1. Overview

ShopFlow is a modular monolith: one React single-page app (frontend), one NestJS application (backend), and one PostgreSQL database. The frontend talks to the backend only through a REST API over HTTP and JSON. Business rules and permissions are enforced on the server; the frontend is never trusted.

Microservices were rejected: one backend organized into modules is enough for a single store, and splitting it would add operational cost without solving a real problem.

## 2. System diagram

```mermaid
flowchart LR
    U["Browser<br/>Owner or Staff"] --> W["Frontend<br/>React + Vite + TypeScript"]
    W -->|"REST API<br/>HTTP + JSON + cookies"| A["Backend<br/>NestJS + TypeScript"]
    A -->|"Prisma ORM"| D[("PostgreSQL")]
    A -.->|"Swagger UI"| S["API docs<br/>/api/docs"]
```

## 3. Local environment

| Service | Technology | Port (proposed) |
|---|---|---|
| Frontend dev server | Vite | 5173 |
| Backend | NestJS | 3000 |
| Database | PostgreSQL 16 in Docker | 5432 |
| Test database | PostgreSQL 16 in Docker (separate) | 5433 |

`docker-compose.yml` starts both databases. The apps run directly on the host during development.

## 4. Backend modules

| Module | Responsibility |
|---|---|
| `auth` | Login, logout, current user, JWT cookie, CSRF token |
| `users` | Create, deactivate, and list accounts (Owner only) |
| `categories` | Category CRUD, system category protection |
| `products` | Product CRUD, search and filters, archive |
| `inventory` | Stock adjustments and the movement ledger |
| `sales` | Create sale (atomic, idempotent), list, detail, void |
| `reports` | Dashboard figures, sales reports, top products, CSV export |
| `database` | `PrismaService`, transaction helpers |
| `common` | Guards, decorators, exception filter, money and date utilities |

Each module follows the same shape: controller (HTTP in and out), service (business rules), DTOs (validated input). Only services touch the database, and only through Prisma.

## 5. Request pipeline

Every request passes through the same stages, in this order:

| Stage | What it does |
|---|---|
| 1. CORS and security headers | Allow only the frontend origin; `helmet` headers |
| 2. Cookie parser and rate limiter | Read the JWT cookie; throttle `POST /auth/login` |
| 3. `JwtAuthGuard` | Verify the token, then load the user from the database and reject if missing or inactive (BR-22) |
| 4. `CsrfGuard` | For POST, PATCH, DELETE: require a valid CSRF token header (D4) |
| 5. `RolesGuard` | Check `@Roles()` against the user's role (BR-12) |
| 6. `ValidationPipe` | Validate and transform the DTO; reject unknown fields |
| 7. Controller and service | Business rules; database work inside a transaction where needed |
| 8. Exception filter | Convert any error to the standard error shape (see `07-api-spec.md`) |

Stack traces and internal messages are never returned to the client.

## 6. Authentication and CSRF (D4, D5)

- **Login:** `POST /auth/login` checks the password hash, then sets two cookies: the JWT (`httpOnly`, `secure` in production, `sameSite=lax`, absolute 12-hour expiry) and a CSRF token cookie readable by JavaScript.
- **Requests:** the browser sends the JWT cookie automatically. For state-changing requests the frontend also copies the CSRF token into an `X-CSRF-Token` header. The server compares the header to the cookie.
- **Expiry:** after 12 hours any request returns `401 SESSION_EXPIRED` and the frontend redirects to login with a "Session expired" message. There are no refresh tokens.
- **Deactivation:** the user is loaded on every request, so a deactivated account stops working immediately.
- **Open item:** the double-submit token approach above is the proposal. Confirm it, or switch to a custom-header check with strict CORS, before building the auth slice.

## 7. Sale completion sequence

```mermaid
sequenceDiagram
    actor Staff
    participant UI as React app
    participant API as NestJS
    participant DB as PostgreSQL

    Staff->>UI: Add items, choose payment, click Complete sale
    UI->>API: POST /sales with Idempotency-Key and CSRF header
    API->>API: Authenticate, authorize, validate
    API->>DB: Find sale by user and idempotency key
    alt Sale already exists
        DB-->>API: Existing sale
        API-->>UI: 200 original sale
    else New sale
        API->>DB: BEGIN
        loop Each item in productId order
            API->>DB: UPDATE product stock WHERE stock is enough
            alt No row updated
                API->>DB: ROLLBACK
                API-->>UI: 409 INSUFFICIENT_STOCK
            end
        end
        API->>DB: Insert sale items and inventory movements
        API->>DB: Take next receipt number (daily counter)
        API->>DB: Insert sale
        API->>DB: COMMIT
        API-->>UI: 201 sale with receipt number
    end
    UI-->>Staff: Show receipt and refreshed stock
```

If two identical requests race, the unique constraint on `(createdById, idempotencyKey)` makes the second insert fail. The service rolls back and returns the sale the first request created.

The void flow follows the same pattern in one transaction: lock the sale, require status `COMPLETED`, set `VOIDED` with who, when, and why, add stock back, write `VOID_REVERSAL` movements.

## 8. Cross-cutting rules

| Concern | Approach |
|---|---|
| Money | `Decimal(12,2)` in the database; strings in JSON (`"350.00"`); never floating point (BR-19) |
| Time | Stored in UTC; business dates and report periods use Asia/Manila |
| Errors | One shape: `{ statusCode, code, message, details }`; stable `code` values |
| Validation | DTO validation on the server for every input; frontend validation is only for convenience |
| Transactions | Sales, voids, adjustments, and category archiving each run in one database transaction |
| Authorization | Server-side guards on every protected route; the UI only hides controls |
| Logging | Request log without secrets or passwords; no stack traces to clients |

## 9. Configuration

Secrets live in environment variables. Only `.env.example` files are committed.

| Variable | App | Purpose |
|---|---|---|
| `DATABASE_URL` | api | PostgreSQL connection string |
| `JWT_SECRET` | api | Signs login tokens |
| `JWT_EXPIRES_IN` | api | `12h` (D5) |
| `CORS_ORIGIN` | api | Allowed frontend origin |
| `NODE_ENV` | api | Controls the `secure` cookie flag and logging |
| `VITE_API_URL` | web | Backend base URL |

## 10. Deployment (deferred)

The hosting platform is undecided (see `01-decisions.md`). Whatever is chosen, the shape is the same: static frontend, one backend service, one managed PostgreSQL database, HTTPS everywhere, environment variables set in the host's dashboard, and migrations run with `prisma migrate deploy` on release.
