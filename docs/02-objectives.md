# 02 - Objectives and success criteria

## Objective
Build a reliable, secure, and maintainable full-stack application that helps small retail businesses manage daily sales and inventory operations while demonstrating professional software engineering practices.

## Success criteria
| # | Area | Criterion | Verified by |
|---|---|---|---|
| S1 | Sales | A valid sale completes within 2 s under normal local test conditions | Timed integration test |
| S2 | Inventory | No overselling, including simultaneous attempts on the last unit | Parallel-request test |
| S3 | Idempotency | Repeated submission creates one sale | Repeat-request test |
| S4 | Integrity | Sale, items, stock, and movements stay consistent; failures leave no partial data | Rollback test; BR-20 reconciliation test |
| S5 | Security | Staff cannot reach Owner-only operations; CSRF protection active | Authorization and CSRF tests |
| S6 | Testing | Every business rule has at least one automated test | Rule-to-test table |
| S7 | Docs | ERD, API docs, README, architecture diagram exist | Release checklist |
| S8 | Deployment | Hosted app with seed data and demo credentials | Live demo check |

These are targets to verify, not claims the app already meets.
