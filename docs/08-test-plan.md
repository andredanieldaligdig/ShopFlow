# 08-test-plan

Status: draft v1. Every business rule must have at least one automated test (success criterion S6). Fill in the Status column as tests are written.

## 1. Test levels and tools

| Level | Tool | Scope | Location |
|---|---|---|---|
| Unit | Jest (api), Vitest (web) | Pure logic: totals, low-stock check, receipt formatting, money and date helpers | next to the code |
| Integration / API | Jest + Supertest against a real test database | Endpoints, transactions, constraints, guards | `apps/api/test/` |
| Concurrency | Jest + Supertest, parallel requests | Overselling, duplicate submission, receipt numbers | `apps/api/test/sales.e2e-spec.ts` |
| End to end | Playwright | Full flows through the browser | `apps/web/e2e/` |
| Manual exploratory | Checklist (section 6) | Usability and edge cases | before release |

## 2. Test environment rules

- Use a separate PostgreSQL database (`shopflow_test`, port 5433). Never run tests against development data.
- Run migrations, including the hand-written CHECK constraints, before the suite.
- Reset data between tests (truncate tables, then re-seed the Owner and "Uncategorized").
- Use real database transactions in tests. Do not mock Prisma for sale logic: the guarantees we are testing come from the database.
- Each test creates its own data and does not depend on test order.

## 3. Business rule coverage

| Rule | Test | Level | Status |
|---|---|---|---|
| BR-01 | Creating a product without a name is rejected | API | Planned |
| BR-02 | Price of 0 or negative is rejected by the API and by the CHECK constraint | API + DB | Planned |
| BR-03 | Negative stock is rejected by the service and by the CHECK constraint | API + DB | Planned |
| BR-04 | Quantity 0, negative, or fractional is rejected | API | Planned |
| BR-05 | Selling more than available returns 409 and writes nothing | API | Planned |
| BR-06 | A completed sale reduces stock by the sold quantity | API | Planned |
| BR-07 | A sale with an empty items list is rejected | API | Planned |
| BR-08 | Changing a product's price after a sale leaves the sale's unit price unchanged | API | Planned |
| BR-09 | Voiding restores stock and writes `VOID_REVERSAL` movements | API | Planned |
| BR-10 | `DAMAGED`, `LOST`, and `ADJUSTMENT` without a reason are rejected (API and CHECK) | API + DB | Planned |
| BR-11 | A product is low stock at exactly its threshold and above it is not | Unit | Planned |
| BR-12 | Staff get 403 on every Owner-only endpoint | API | Planned |
| BR-13 | Same `Idempotency-Key` sent twice creates one sale and returns the original | API | Planned |
| BR-14 | Two parallel requests for the last unit: exactly one succeeds | Concurrency | Planned |
| BR-15 | Only the Owner can void, a reason is required, and a second void fails with `SALE_ALREADY_VOIDED` | API | Planned |
| BR-16 | Voided sales are excluded from dashboard revenue, counts, and top products | API | Planned |
| BR-17 | Deleting is not offered; referenced rows cannot be removed (FK restrict) | DB | Planned |
| BR-18 | A duplicate SKU is rejected with `DUPLICATE_VALUE` | API + DB | Planned |
| BR-19 | Money values keep two decimals with no float drift; a sale at 23:30 Manila time gets the correct business date | Unit + API | Planned |
| BR-20 | For every product, `stockQuantity` equals the sum of its movements, after a mixed sequence of sales, restocks, adjustments, and voids | Integration | Planned |
| BR-21 | `PATCH /products/:id` ignores or rejects `stockQuantity`; Staff cannot call inventory endpoints | API | Planned |
| BR-22 | A deactivated user's next request returns 401 even with a valid token | API | Planned |
| BR-23 | A product cannot be created without a category | API + DB | Planned |
| BR-24 | Renaming or archiving "Uncategorized" returns `CATEGORY_PROTECTED` | API | Planned |
| BR-25 | Archiving a category with active products returns `CATEGORY_HAS_ACTIVE_PRODUCTS`; the race with a concurrent product create is safe | API + Concurrency | Planned |
| BR-26 | Receipt numbers are unique and sequential per day, with no gaps after a rolled-back sale; 20 parallel sales get 20 distinct numbers | Concurrency | Planned |
| BR-27 | A token older than 12 hours returns `SESSION_EXPIRED` | API | Planned |

## 4. Scenario tests (cross-rule)

| Scenario | Expectation |
|---|---|
| Sale with 3 items where item 2 has too little stock | `409`; items 1 and 3 keep their original stock; no sale, items, or movements saved |
| Sale fails after the stock updates (simulated database error) | Full rollback; stock and counter unchanged |
| Create sale, void it, void it again | Stock back to the original number; second call returns 409 |
| Staff requests another staff member's sale | 404 |
| Login with a wrong password 10 times quickly | Rate limited with 429 |
| State-changing request without a CSRF header | 403 |
| Last Owner tries to deactivate themselves | 409 `LAST_OWNER` |

## 5. End-to-end flows (Playwright)

1. Owner signs in, creates a category and a product with initial stock, sees it in the list.
2. Staff signs in, searches a product, adds quantity 2, completes the sale, sees the receipt, and the stock drops.
3. Staff tries to sell more than available and sees the stock error banner.
4. Staff cannot see Owner-only menu items, and opening an Owner URL redirects away.
5. Owner voids the sale with a reason and the stock is restored.
6. Session expiry: an expired token shows "Session expired" and the cart survives re-login.

## 6. Manual exploratory checklist

- [ ] Double-click Complete sale on a slow connection
- [ ] Quantity field: empty, 0, negative, decimal, very large number
- [ ] Browser back and refresh in the middle of a sale
- [ ] Small phone and tablet widths on the sale and product screens
- [ ] Two browsers selling the last unit at the same time
- [ ] Long product names and large totals in tables and receipts

## 7. Success criteria mapping

| Criterion | Verified by |
|---|---|
| S1 Sale completes in under 2 seconds | Timed integration test on a normal sale |
| S2 No overselling | BR-14 concurrency test |
| S3 No duplicate sales | BR-13 test |
| S4 Data integrity | Rollback scenarios and the BR-20 reconciliation test |
| S5 Security | BR-12, BR-21, BR-22 tests and the CSRF test |
| S6 Every rule has a test | This table, reviewed before release |
| S7 Documentation | Release checklist |
| S8 Deployment | Live demo check |

## 8. Definition of done for a feature slice

- Code, migration, and UI complete
- Tests for the rules the slice touches written and passing
- Lint and build pass locally and in CI
- Swagger shows the new endpoints
- This file's Status column updated
