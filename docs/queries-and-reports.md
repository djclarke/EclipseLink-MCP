# Named queries and reports

The generic read tools let an agent explore. Named queries and reports give it one tool per use case, with a fixed
shape you designed and reviewed: the right amount of related data, or the right totals, in one call. Agents supply
only parameters and paging, never the filter, the joins or the shape.

| | Named query | Named report |
|---|---|---|
| File | `queries/<name>.yaml` | `reports/<name>.yaml` |
| Tool | `query_<name>` | `report_<name>` |
| Returns | Entities with a declared part of their related graph (nested JSON) | Flat rows of selected values and aggregates |
| Use it for | "An order with its customer and its lines" | "Sales and order count per region for a quarter" |
| Built on | A JPA query with batch loading | An EclipseLink `ReportQuery` |

One query or report goes in each file, so reviews and diffs stay small. The precise rules are in
[server definition 2.4 and 2.5](../design/server-definition.md#24-named-reports-reportsyaml).

## Named queries

```yaml
name: order_details                 # the tool is query_order_details
title: Order details
description: Orders for one customer region, each with its customer and its lines.
root: Order
filter:
  and:
    - { path: customer.region, op: eq, param: region }
    - { path: status, op: eq, param: status }    # dropped when the optional status isn't given
orderBy: [{ by: orderDate, dir: desc }]
parameters:
  region: { type: string, required: true, description: "Customer region: EAST, WEST or NORTH" }
  status: { type: string, description: "OPEN, SHIPPED or CANCELLED (default: any)" }
graph:                              # what is loaded AND what is returned
  - orderDate
  - status
  - total
  - customer.name
  - lines.quantity
  - lines.price
  - lines.product.name
  - lines.product.category
```

An agent calls it with `{ "region": "EAST", "pageSize": 20 }` and gets:

```json
{ "query": "order_details", "entity": "Order",
  "items": [ { "id": 1004, "version": 1, "orderDate": "2026-09-02", "status": "CANCELLED", "total": "240.00",
               "customer": { "id": 3, "version": 1, "name": "Initech" },
               "lines": [ { "id": 5, "quantity": 2, "price": "120.00",
                            "product": { "id": 2, "version": 1, "name": "Gadget", "category": "HARDWARE" } } ] } ],
  "nextCursor": "bzox" }
```

- **The graph is the shape.** It lists attributes and relationship paths. Every object also carries its key, and
  its version if it has one, so an agent can go on to `find_entity` or a write tool.
- **The graph is the load plan.** Each relationship level is read in one batch statement for the whole page. The
  query above costs four statements per page (orders, customers, lines, products), whether the page has 3 rows or
  500.
- **References are free.** A to-one relationship outside the graph is returned as its key (`"customer": { "id": 3 }`),
  read from the row's foreign key without another query.
- The tool's description lists the graph, so an agent can pick the query whose shape fits its question.

## Named reports

```yaml
name: sales_by_region               # the tool is report_sales_by_region
title: Sales by region
description: Total order value and order count per customer region for a date range, excluding cancelled orders.
root: Order
select:
  - { path: customer.region, as: region }
  - { aggregate: count, path: id, as: orderCount }
  - { aggregate: sum, path: total, as: totalValue }
filter:
  and:
    - { path: orderDate, op: ge, param: fromDate }
    - { path: orderDate, op: lt, param: toDate }
    - { path: status, op: ne, value: CANCELLED }
groupBy: [customer.region]
orderBy: [{ by: totalValue, dir: desc }]
parameters:
  fromDate: { type: date, required: true, description: "Start of the range, inclusive" }
  toDate:   { type: date, required: true, description: "End of the range, exclusive" }
joins:
  customer: inner                   # inner (default) or outer
```

With `{ "fromDate": "2026-01-01", "toDate": "2027-01-01" }`, the sample database gives:

```json
{ "report": "sales_by_region",
  "columns": [ { "name": "region", "type": "string" }, { "name": "orderCount", "type": "integer" },
               { "name": "totalValue", "type": "string" } ],
  "rows": [ { "region": "NORTH", "orderCount": 1, "totalValue": "12000.00" },
            { "region": "WEST", "orderCount": 3, "totalValue": "6131.00" },
            { "region": "EAST", "orderCount": 2, "totalValue": "1870.00" } ] }
```

- Aggregates are `count`, `sum`, `avg`, `min` and `max`. `count` is an integer, `avg` a number, and `sum`, `min` and
  `max` keep their column's type, so a sum of decimals is a decimal string.
- `joins` makes a relationship an outer join, so rows with no related entity still count.
- Reports always read the database, whatever the [kinds](entity-kinds.md) of the entities they use.

## Parameters

Queries and reports declare their parameters with a type, whether they are required, and a description agents see.

| Type | Agents pass |
|---|---|
| `string`, `integer`, `boolean` | the JSON value |
| `decimal` | a string (or a number) |
| `date` | `"2026-11-23"` |
| `timestamp` | a local date-time, `"2026-11-23T08:00:00"` |
| `timestamptz` | a date-time with offset, `"2026-11-23T08:00:00-05:00"` |

A date or time parameter must match the column it is compared with. Many databases keep dates in `TIMESTAMP`
columns (Chinook's `invoice_date` holds only midnights), so a date range over one is declared `type: timestamp`
and agents pass `"2025-01-01T00:00:00"`. Validation names the type to use when they don't match.

A filter leaf uses `param:` for a caller's value or `value:` for a fixed one. A leaf whose optional parameter isn't
passed is dropped from the filter. The filter grammar is the one in [Reading data](reading-data.md#filters).

## Checking them

Every query and report is checked when the server starts and on `--validate`: each path, parameter type, aggregate
and join must resolve, and every declared parameter must be used. Startup fails with a message naming the file. Try
one before you commit it:

```sh
java -jar eclipselink-mcp-server.jar call --definition defs/sales report_sales_by_region \
  '{"fromDate":"2026-01-01","toDate":"2027-01-01"}'
```

`edit` keeps them working while the model changes. `rename-entity` updates their `root:`, and an edit that would
break one (renaming an attribute a report uses) is refused until you update the YAML.

## Not built yet

- `asOf` on named queries and reports. They read current data only. Use `find_entity` or `query_entities` for
  [as-of reads](history-and-as-of.md).
- A per-query JSON binding file to rename or flatten attributes (option B in
  [spec 4.8](../design/server-definition.md#48-loading-related-data-and-json-shapes)).
