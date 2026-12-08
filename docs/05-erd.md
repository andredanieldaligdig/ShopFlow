# 05 - Entity relationship diagram (ERD)

Status: draft v1 for review. Reflects decisions D1 to D8 and rules BR-01 to BR-27 in `01-decisions.md`.
Field names use camelCase to match the Prisma schema. In PostgreSQL they can be mapped to snake_case with `@map`.

## Diagram

```mermaid
erDiagram
    USER ||--o{ SALE : "creates"
    USER |o--o{ SALE : "voids"
    USER ||--o{ INVENTORY_MOVEMENT : "performs"
    CATEGORY ||--o{ PRODUCT : "groups"
    PRODUCT ||--o{ SALE_ITEM : "sold as"
    PRODUCT ||--o{ INVENTORY_MOVEMENT : "tracked by"
    SALE ||--|{ SALE_ITEM : "contains"
    SALE |o--o{ INVENTORY_MOVEMENT : "causes"

    USER {
        uuid id PK
        string email UK
        string name
        string passwordHash
        enum role "OWNER or STAFF"
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    CATEGORY {
        uuid id PK
        string name UK
        boolean isActive
        boolean isSystem "true for Uncategorized"
        datetime createdAt
    }

    PRODUCT {
        uuid id PK
        string sku UK
        string name
        uuid categoryId FK
        decimal price "12,2 and greater than 0"
        int stockQuantity "0 or more"
        int lowStockThreshold "default 5"
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    SALE {
        uuid id PK
        string receiptNo UK "SF-YYYYMMDD-0001"
        string idempotencyKey "unique per creator"
        uuid createdById FK
        enum paymentMethod "CASH CARD EWALLET"
        decimal total "12,2"
        enum status "COMPLETED or VOIDED"
        uuid voidedById FK "null until voided"
        string voidReason "null until voided"
        datetime voidedAt "null until voided"
        datetime createdAt
    }

    SALE_ITEM {
        uuid id PK
        uuid saleId FK
        uuid productId FK
        string productName "snapshot"
        decimal unitPrice "snapshot, 12,2"
        int quantity "greater than 0"
        decimal lineTotal "12,2"
    }

    INVENTORY_MOVEMENT {
        uuid id PK
        uuid productId FK
        enum type "see enums below"
        int quantityChange "signed, not 0"
        int stockAfter "0 or more"
        string reason "required for some types"
        uuid saleId FK "null unless sale related"
        uuid createdById FK
        datetime createdAt
    }

    DAILY_RECEIPT_COUNTER {
        date businessDate PK "Asia/Manila date"
        int lastNumber
    }
```

`DAILY_RECEIPT_COUNTER` has no relationships. It is a utility table whose value is copied into `Sale.receiptNo` (D8).

## Enums

| Enum | Values |
|---|---|
| `UserRole` | `OWNER`, `STAFF` |
| `PaymentMethod` | `CASH`, `CARD`, `EWALLET` |
| `SaleStatus` | `COMPLETED`, `VOIDED` |
| `MovementType` | `SALE`, `RESTOCK`, `DAMAGED`, `LOST`, `ADJUSTMENT`, `VOID_REVERSAL` |

## Relationships and delete behavior

| Relationship | Cardinality | Notes |
|---|---|---|
| Category to Product | one to many | `Product.categoryId` is required (BR-23). |
| User to Sale (creator) | one to many | `Sale.createdById` is required. |
| User to Sale (voider) | one to many, optional | `Sale.voidedById` is null until a void. |
| Sale to SaleItem | one to many (at least 1) | BR-07. Enforced in the service layer. |
| Product to SaleItem | one to many | The item keeps a name and price snapshot (BR-08). |
| Product to InventoryMovement | one to many | The movement ledger (BR-20). |
| Sale to InventoryMovement | one to many, optional | Set for `SALE` and `VOID_REVERSAL` types. |
| User to InventoryMovement | one to many | The actor. |

All foreign keys use `ON DELETE RESTRICT`. Nothing referenced by history can be hard-deleted (BR-17); use `isActive` instead.

## Unique constraints

| Table | Constraint | Purpose |
|---|---|---|
| User | `email` | One account per email |
| Category | `name` | No duplicate category names |
| Product | `sku` | BR-18 |
| Sale | `receiptNo` | BR-26 |
| Sale | `(createdById, idempotencyKey)` | BR-13: blocks duplicate sales |
| SaleItem | `(saleId, productId)` | One line per product in a sale |

## CHECK constraints (database-level safety net)

These are added by hand in a migration, because Prisma does not generate CHECK constraints.

| Table | Check | Rule |
|---|---|---|
| Product | `price > 0` | BR-02 |
| Product | `stockQuantity >= 0` | BR-03 |
| Product | `lowStockThreshold >= 0` | D6 |
| SaleItem | `quantity > 0` | BR-04 |
| SaleItem | `unitPrice > 0` | BR-02 |
| Sale | `total >= 0` | Sanity check |
| InventoryMovement | `quantityChange <> 0` | A movement must change stock |
| InventoryMovement | `stockAfter >= 0` | BR-03 |
| InventoryMovement | `type NOT IN ('DAMAGED','LOST','ADJUSTMENT') OR reason IS NOT NULL` | BR-10 |
| InventoryMovement | `type NOT IN ('SALE','VOID_REVERSAL') OR saleId IS NOT NULL` | Traceability |
| InventoryMovement | sign matches type: `SALE`, `DAMAGED`, `LOST` are negative; `RESTOCK`, `VOID_REVERSAL` are positive; `ADJUSTMENT` is either | Catches wrong-sign bugs |
| Sale | `status = 'COMPLETED' OR (voidedById, voidedAt, voidReason are all not null)` | BR-15 |
| Sale | `status = 'VOIDED' OR (voidedById, voidedAt, voidReason are all null)` | Consistent void fields |

## What the database cannot enforce (service layer and tests)

| Rule | Where it lives |
|---|---|
| `Sale.total` equals the sum of its `lineTotal` values, and each `lineTotal = unitPrice x quantity` | Computed in `sales.service.ts`; tested |
| A sale has at least one item (BR-07) | Service validation |
| `stockQuantity` equals the sum of `quantityChange` per product (BR-20) | Reconciliation test |
| A category with active products cannot be archived; system categories are protected (BR-24, BR-25) | Service, under a Category row lock |
| Only COMPLETED sales can be voided, once (BR-15) | Service, inside the void transaction |
| Staff cannot adjust stock (BR-21) | Role guard |

## Indexes

Only indexes with a clear query behind them. Unique constraints already create their own indexes.

| Index | Query it supports |
|---|---|
| `Product(categoryId)` | Filter products by category |
| `Product(isActive, name)` | Product list and search |
| `Sale(createdAt)` | Date filters, daily and monthly reports |
| `Sale(createdById, createdAt)` | Staff viewing their own history |
| `Sale(status, createdAt)` | Reports that exclude voided sales (BR-16) |
| `SaleItem(saleId)` | Load a sale's items |
| `SaleItem(productId)` | Top-selling products report |
| `InventoryMovement(productId, createdAt)` | Per-product movement history |
| `InventoryMovement(saleId)` | Find the movements for a sale or its void |

Do not add more until a real query is slow.

## Seed data

- One Owner account (created by the seed script, never by public sign-up).
- Category "Uncategorized" with `isSystem = true`.
- Demo products, a few demo staff, and sample sales for the live demo.

## Review checklist

- [ ] Every business rule BR-01 to BR-27 maps to a table, constraint, or service check
- [ ] No hard deletes anywhere (all FKs restrict)
- [ ] Money is `Decimal(12,2)`, never float
- [ ] Both snapshot fields on SaleItem are present (`productName`, `unitPrice`)
- [ ] Idempotency uniqueness is per creator, not global
- [ ] Ready to translate directly into `schema.prisma`
