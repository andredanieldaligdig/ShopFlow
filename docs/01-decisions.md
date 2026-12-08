# 01 - Decisions (v1)

Status: accepted. Edit here if you change your mind, and note the date.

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

## Additional business rules (added in v1.1)
| ID | Rule |
|---|---|
| BR-13 | Each sale carries a unique idempotency key; resubmission returns the original sale. |
| BR-14 | Stock decrement is atomic and conditional; concurrent sales cannot oversell. |
| BR-15 | Only the Owner can void; a reason is required; only COMPLETED sales, only once. |
| BR-16 | Voided sales are excluded from revenue, counts, and top sellers. |
| BR-17 | Referenced users/products/categories are deactivated or archived, never deleted. |
| BR-18 | SKU is required and unique. |
| BR-19 | Money uses fixed-precision decimals (PHP); timestamps stored in UTC. |
| BR-20 | Stored stock must equal the sum of its inventory movements. |
| BR-21 | Staff cannot change inventory directly. |
| BR-22 | Deactivated users are locked out on the next request. |

## Added exclusions
Partial returns/refunds, password reset by email, MFA, configurable roles, staff restocking.

## Open items
- Token expiry (proposed 8h) and exact CSRF mechanism
- Default low-stock threshold (proposed 5)
- Is category required on every product? Archived-category behavior?
- Receipt number format; hosting platform
