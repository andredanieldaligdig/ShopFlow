# 07 - API specification

Status: draft v1. This is the plan. Once the backend exists, Swagger/OpenAPI (`/api/docs`) is generated from the code and becomes the source of truth. Update this file if the two ever disagree.

## 1. Conventions

| Topic | Rule |
|---|---|
| Base path | `/api` |
| Format | JSON requests and responses |
| Auth | JWT in an httpOnly cookie, set by login |
| CSRF | All POST, PATCH, and DELETE requests need an `X-CSRF-Token` header (see `06-architecture.md`) |
| Money | Decimal strings, for example `"350.00"`; currency is PHP |
| Dates | ISO 8601 in UTC, for example `2026-12-08T03:15:00Z` |
| IDs | UUID strings |
| Pagination | `?page=1&pageSize=20` (max 100). Responses use `{ "data": [...], "page": 1, "pageSize": 20, "total": 134 }` |
| Idempotency | `POST /sales` requires an `Idempotency-Key` header (a UUID created when the sale screen opens) |

## 2. Error format

```json
{
  "statusCode": 409,
  "code": "INSUFFICIENT_STOCK",
  "message": "Not enough stock for one or more items.",
  "details": [{ "productId": "…", "requested": 2, "available": 1 }]
}
```

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Body, query, or params fail validation. `details` lists the fields. |
| 400 | `IDEMPOTENCY_KEY_MISSING` | `POST /sales` without the header |
| 401 | `INVALID_CREDENTIALS` | Wrong email or password, or inactive account (same message, to avoid revealing which) |
| 401 | `SESSION_EXPIRED` | Missing, invalid, or expired token |
| 403 | `FORBIDDEN` | Role not allowed, or CSRF check failed |
| 404 | `NOT_FOUND` | Resource missing, or not visible to this user (for example another staff member's sale) |
| 409 | `INSUFFICIENT_STOCK` | A sale or adjustment would make stock negative |
| 409 | `SALE_ALREADY_VOIDED` | Void on a sale that is not `COMPLETED` |
| 409 | `CATEGORY_HAS_ACTIVE_PRODUCTS` | Archiving a category that still has active products |
| 409 | `CATEGORY_PROTECTED` | Renaming or archiving a system category |
| 409 | `DUPLICATE_VALUE` | Email, SKU, or category name already used |
| 409 | `LAST_OWNER` | Deactivating or demoting the only active Owner |
| 422 | `PRODUCT_UNAVAILABLE` | Selling an archived product |
| 429 | `RATE_LIMITED` | Too many login attempts |
| 500 | `INTERNAL_ERROR` | Anything unexpected; details are logged, not returned |

## 3. Endpoints

Access: **Any** = signed-in Owner or Staff. **Owner** = Owner only.

### Auth

| Method and path | Access | Request | Success response |
|---|---|---|---|
| `POST /auth/login` | Public | `{ email, password }` | 200 `{ user }`, sets JWT and CSRF cookies |
| `POST /auth/logout` | Any | none | 204, clears cookies |
| `GET /auth/me` | Any | none | 200 `{ id, email, name, role }` |

### Users

| Method and path | Access | Request | Success response |
|---|---|---|---|
| `GET /users` | Owner | `?page` | 200 paginated users (no password hashes) |
| `POST /users` | Owner | `{ email, name, password, role }` | 201 user |
| `PATCH /users/:id` | Owner | any of `{ name, role, isActive, password }` | 200 user |

Users are never deleted. Deactivating takes effect on the user's next request (BR-22).

### Categories

| Method and path | Access | Request | Success response |
|---|---|---|---|
| `GET /categories` | Any | `?includeInactive` (Owner only) | 200 categories |
| `POST /categories` | Owner | `{ name }` | 201 category |
| `PATCH /categories/:id` | Owner | `{ name?, isActive? }` | 200 category |

### Products

| Method and path | Access | Request | Success response |
|---|---|---|---|
| `GET /products` | Any | `?search&categoryId&lowStock=true&isActive&page&pageSize` | 200 paginated products |
| `GET /products/:id` | Any | none | 200 product |
| `POST /products` | Owner | `{ sku, name, categoryId, price, lowStockThreshold?, initialStock? }` | 201 product |
| `PATCH /products/:id` | Owner | any of `{ sku, name, categoryId, price, lowStockThreshold, isActive }` | 200 product |

Rules:
- Staff see only active products. Owner can filter with `isActive`.
- `stockQuantity` can never be set through `PATCH`. Stock changes only through sales and inventory adjustments, so the ledger always reconciles (BR-20, BR-21).
- `initialStock`, if greater than 0, creates a `RESTOCK` movement with reason "Initial stock" in the same transaction.
- Archiving is `PATCH { "isActive": false }`. Archived products stay on past sales.

Product response:

```json
{
  "id": "…", "sku": "MS-001", "name": "Wireless Mouse",
  "category": { "id": "…", "name": "Accessories" },
  "price": "350.00", "stockQuantity": 20, "lowStockThreshold": 5,
  "isLowStock": false, "isActive": true
}
```

### Inventory (Owner only)

| Method and path | Access | Request | Success response |
|---|---|---|---|
| `POST /inventory/adjustments` | Owner | `{ productId, type, quantityChange, reason? }` | 201 movement |
| `GET /inventory/movements` | Owner | `?productId&type&from&to&page` | 200 paginated movements |

Rules:
- `type` is `RESTOCK`, `DAMAGED`, `LOST`, or `ADJUSTMENT`.
- Sign by type: `RESTOCK` positive, `DAMAGED` and `LOST` negative, `ADJUSTMENT` either.
- `reason` is required for `DAMAGED`, `LOST`, and `ADJUSTMENT` (BR-10).
- A change that would make stock negative returns `409 INSUFFICIENT_STOCK`.
- Staff view stock through `GET /products`.

### Sales

| Method and path | Access | Request | Success response |
|---|---|---|---|
| `POST /sales` | Any | header `Idempotency-Key`; body `{ paymentMethod, items: [{ productId, quantity }] }` | 201 sale, or 200 original sale on replay |
| `GET /sales` | Any | `?from&to&status&createdById&page` | 200 paginated sales |
| `GET /sales/:id` | Any | none | 200 sale with items |
| `POST /sales/:id/void` | Owner | `{ reason }` | 200 voided sale |

Rules:
- `paymentMethod` is `CASH`, `CARD`, or `EWALLET`.
- Items need unique `productId` values and integer quantities of 1 or more. The frontend merges repeat scans into one line.
- Unit prices and the total are computed by the server from the database. Prices sent by the client are ignored.
- Staff see only their own sales in `GET /sales`. Another user's sale returns `404`.
- A void requires a non-empty `reason` and works only on `COMPLETED` sales, once (BR-15).

Create sale, request:

```json
POST /api/sales
Idempotency-Key: 6f1c2d3e-…

{ "paymentMethod": "CASH",
  "items": [{ "productId": "…", "quantity": 2 }] }
```

Response:

```json
{
  "id": "…", "receiptNo": "SF-20261208-0001", "status": "COMPLETED",
  "paymentMethod": "CASH", "total": "700.00",
  "createdBy": { "id": "…", "name": "Ana" },
  "createdAt": "2026-12-08T03:15:00Z",
  "items": [{ "productId": "…", "productName": "Wireless Mouse",
              "unitPrice": "350.00", "quantity": 2, "lineTotal": "700.00" }]
}
```

### Reports (Owner only)

Revenue, counts, and top sellers exclude voided sales (BR-16). Periods use the Asia/Manila business day.

| Method and path | Request | Response |
|---|---|---|
| `GET /reports/dashboard` | none | Today's revenue, transaction count, active products, low-stock count, 7-day trend, top 5 products, 5 recent sales |
| `GET /reports/sales` | `?from&to&groupBy=day\|week\|month` | Revenue and transaction count per period |
| `GET /reports/top-products` | `?from&to&limit` | Products ranked by units sold |
| `GET /reports/payment-methods` | `?from&to` | Revenue and count per payment method |
| `GET /reports/inventory-summary` | none | Stock value at current prices, low-stock and out-of-stock lists |
| `GET /reports/sales/export.csv` | `?from&to` | CSV file download |

## 4. Permission summary

| Area | Owner | Staff |
|---|---|---|
| Auth | all | all |
| Users | all | none |
| Categories | read and write | read |
| Products | read and write | read (active only) |
| Inventory adjustments and movements | all | none |
| Sales: create | yes | yes |
| Sales: list and detail | all sales | own sales only |
| Sales: void | yes | none |
| Reports | all | none |

Every row is enforced by `RolesGuard` on the server and covered in `rbac.e2e-spec.ts`.
