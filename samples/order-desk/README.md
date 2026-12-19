# order-desk (writes enabled)

The [sales-db](../sales-db) model for [Persidom MCP](../../README.md), with writes enabled for orders and customers. The descriptor's
`tools.writes` allows `Order: [create, update]` and `Customer: [create, update]`, so the operations in
`model/*_write.yaml` with those entities and actions become tools and the rest stay hidden. See [../README.md](../README.md#order-desk).

| Tool | Action | Entity | Lock | Exposed |
|---|---|---|---|---|
| `create_order` | create | Order, with its lines | starts at version 1; lines copy the product's price and name; total is summed | yes |
| `update_order` | update | Order (status only, while OPEN) | `version` | yes |
| `create_customer` | create | Customer | starts at version 1 | yes |
| `update_customer` | update | Customer | `version` | yes |
| `add_order_line` | create | OrderLine (open orders only) | `orderVersion` (checked and incremented); copies the product's price and name; recomputes the order's total | yes |
| `change_line_quantity` | update | OrderLine | `orderVersion` | no: existing lines are immutable |
| `remove_order_line` | delete | OrderLine | `orderVersion` | no |
| `reprice_product` | update | Product | `version` | no: add `Product: [update]` to `tools.writes` |

[`tests/`](tests) has two [definition tests](../../docs/testing-a-definition.md), run with `--test`: an order created
with its lines and a line added with the version it returned, and a shipped order that refuses a change from a stale
version (`CONFLICT`) and a new line (`PRECONDITION_FAILED`). Each is rolled back.
