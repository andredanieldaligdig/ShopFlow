# 01 - Decisions (v1)

Status: accepted. Edit here if you change your mind, and note the date.
Last updated: 2026-12-08

## Summary

| ID | Decision |
|---|---|
| D1 | Inventory changes are Owner-only |
| D2 | No discounts or VAT in v1 |
| D3 | Role is an enum, not a table |
| D4 | JWT in an httpOnly cookie, with CSRF protection |
| D5 | Login lasts 12 hours (absolute), no refresh tokens |
| D6 | Low-stock threshold defaults to 5, stored per product |
| D7 | Category required; protected "Uncategorized" default |
| D8 | Receipt number `SF-YYYYMMDD-0001`, daily reset |
| Deferred | Hosting platform: decide at deployment |

---

## D1 - Owner-only inventory changes
Restocking, damaged/lost stock, and adjustments are Owner-only. Staff affect stock only through completed sales.
**Why:** simpler permissions, fewer edge cases.

## D2 - No discounts or VAT in v1
Selling price is the final price. Sale total = sum(quantity x unit price). ShopFlow is not a tax or accounting application.
**Why:** avoids rounding and reporting complexity.

## D3 - Role is an enum, not a table
`UserRole { OWNER, STAFF }` on User, enforced by a NestJS guard.
**Why:** two fixed roles do not justify configurable permissions.

## D4 - JWT in an httpOnly cookie, with CSRF protection
Flags: httpOnly, secure (production), sameSite=lax. Look up the user on every request. CSRF protection required on state-changing requests.
**Why:** keeps the token out of JavaScript. JWT is chosen for learning value, not because it is inherently more secure than sessions.

## D5 - 12-hour absolute login, no refresh tokens
The token expires 12 hours after sign-in (fixed `exp`, not a sliding window).
**Why:** covers a full shift plus opening and closing tasks, while preventing sessions from living indefinitely on shared terminals.
**Trade-off:** a stolen token stays valid longer. Accepted for a small shop: the cookie is httpOnly, and deactivated users are locked out on their next request (BR-22).

Implementation notes:
- On any `401`, the frontend redirects to login with a clear "Session expired" message. It must never fail silently on a checkout request.
- Keep the in-progress cart in page memory. After re-authentication the same user resubmits with the **same idempotency key**, so a retry can never create a duplicate or orphaned sale. (A different user signing in on a shared terminal starts a new sale.)
- A `401` is returned before any sale processing begins, so an expired request never writes partial data.

## D6 - Low-stock threshold: default 5, editable per product
`lowStockThreshold` is a column on Product (default 5), editable by the Owner on the product form. Built in v1, not later.
**Why:** fast sellers need earlier warnings than slow ones.

Implementation notes:
- Store the value on the product row. Do not look up a global setting dynamically, so changing the default later only affects new products.
- BR-11 stays: a product is low stock when `stockQuantity <= lowStockThreshold`.

## D7 - Category required; protected "Uncategorized"
Every product must have a category. A seeded category named "Uncategorized" is the fallback. A category cannot be archived while it has active products.
**Why:** consistent reporting and filtering; no product is ever left without a category.

Implementation notes:
- Category gets an `isSystem` boolean. "Uncategorized" is seeded with `isSystem = true` and cannot be renamed or archived.
- Keep `isActive` for archiving (consistent with the rest of the model). Add `archivedAt` later only if the UI needs to show when.
- The "no active products" rule cannot be a CHECK constraint (it spans tables). Enforce it in the service, inside a transaction.
- Race protection: both the "create/move product into category" method and the "archive category" method first lock the Category row (`SELECT ... FOR UPDATE`), so a product cannot be added to a category at the moment it is being archived.
- Test: archiving a category with an active product fails; archiving or renaming "Uncategorized" fails.

## D8 - Receipt number `SF-YYYYMMDD-0001`
Format: `SF`, the business date, then a 4-digit sale count for that day. Example: `SF-20261208-0001`. The count restarts each day.

Implementation notes:
- Use a counter table, `DailyReceiptCounter(date, lastNumber)`, and one atomic statement: `INSERT ... ON CONFLICT (date) DO UPDATE SET lastNumber = lastNumber + 1 RETURNING lastNumber`.
- Take the number **last** in the sale transaction, after the stock updates, to hold the counter row lock as briefly as possible. If the sale rolls back, the number rolls back with it, so there are no gaps.
- The date part is the **Asia/Manila** date, even though timestamps are stored in UTC (matches BR-19), so late-night sales do not roll over early on a UTC server.
- `receiptNo` keeps a UNIQUE constraint as a safety net. A receipt number never changes, including when a sale is voided.
- Pad to 4 digits; allow the number to grow past 9999 rather than fail.

## Deferred - Hosting platform
Not decided. Nothing in the build phase depends on it. Decide at deployment, assuming free tiers (for example Render or Railway for the API and database, Vercel or Netlify for the frontend). Because this is a portfolio project, the deciding factors will be budget and ease of setup.

---

## Additional business rules (added in v1.1)
| ID | Rule |
|---|---|
| BR-13 | Each sale carries a unique idempotency key; resubmission returns the original sale. |
| BR-14 | Stock decrement is atomic and conditional; concurrent sales cannot oversell. |
| BR-15 | Only the Owner can void; a reason is required; only COMPLETED sales, only once. |
| BR-16 | Voided sales are excluded from revenue, counts, and top sellers. |
| BR-17 | Referenced users/products/categories are deactivated or archived, never deleted. |
| BR-18 | SKU is required and unique. |
| BR-19 | Money uses fixed-precision decimals (PHP); timestamps stored in UTC; business dates use Asia/Manila. |
| BR-20 | Stored stock must equal the sum of its inventory movements. |
| BR-21 | Staff cannot change inventory directly. |
| BR-22 | Deactivated users are locked out on the next request. |

## Rules added with D5 to D8
| ID | Rule |
|---|---|
| BR-23 | Every product belongs to exactly one category; "Uncategorized" is the default. |
| BR-24 | System categories (`isSystem`) cannot be renamed or archived. |
| BR-25 | A category with active products cannot be archived (enforced in the service under a row lock). |
| BR-26 | Receipt numbers are unique, gap-free on rollback, never changed, and dated in Asia/Manila. |
| BR-27 | Login tokens expire 12 hours after sign-in; there is no sliding renewal. |

## Schema changes these decisions require (for the ERD)
- Category: add `isSystem Boolean @default(false)`.
- Product: `categoryId` is required (non-null); `lowStockThreshold Int @default(5)`.
- Sale: `receiptNo String @unique`.
- New table: `DailyReceiptCounter { date (Manila date, primary key), lastNumber Int }`.

## Added exclusions
Partial returns/refunds, password reset by email, MFA, configurable roles, staff restocking, refresh tokens.

## Open items
- Exact CSRF mechanism (token vs. custom-header check plus strict CORS)
- Hosting platform (deferred, see above)
