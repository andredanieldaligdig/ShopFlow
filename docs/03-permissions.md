# 03 - Permission matrix

| Action | Owner | Staff |
|---|---|---|
| View dashboard and reports | Yes | No |
| Manage products and categories | Yes | No |
| View/search products and stock | Yes | Yes (read-only) |
| Restock, adjust, damaged/lost | Yes | No |
| View inventory movement history | Yes | No |
| Record a sale | Yes | Yes |
| View sales history | All | Own only |
| Void a sale | Yes | No |
| Manage user accounts | Yes | No |

Enforcement is server-side (NestJS guard). The frontend only hides controls.
