# Named queries and reports

The generic read tools let an agent explore. Named queries and reports give it one tool per use case, with a fixed
shape you designed and reviewed: the right amount of related data, or the right totals, in one call. Agents supply
only parameters and paging, never the filter, the joins or the shape.

Both are standard JPQL `<named-query>` elements in the mapping file of the entity they read, `model/<Entity>.xml`,
next to the mappings they depend on. What the `SELECT` returns decides the kind of tool:

| | Named query | Named report |
|---|---|---|
| JPQL | Selects one entity: `SELECT o FROM Order o ...` | Selects values: `SELECT o.customer.region AS region, SUM(o.total) AS total ...` |
| Tool | `query_<name>` | `report_<name>` |
| Returns | Entities with a declared part of their related graph (nested JSON) | Flat rows, one column per `AS` name |
| Use it for | "An order with its customer and its lines" | "Sales and order count per region for a quarter" |
| Shape | A `<named-entity-graph>` of the same name | The select list |

The tool name comes from the part of the query name after the entity: `Order.orderDetails` is the tool
`query_order_details`. **Every named query in the model is a tool** (decision S24), so a query you don't want
agents to call does not belong in the model. The precise rules are in
[server definition 2.12](../design/server-definition.md).

## Named queries

```xml
<entity class="Order" access="VIRTUAL">
    <table name="ORDERS"/>
    <named-query name="Order.orderDetails">
        <description>Orders for one customer region, each with its customer and its lines.</description>
        <query>
            SELECT o FROM Order o
            WHERE o.customer.region = :region AND o.status = :status
            ORDER BY o.orderDate DESC
        </query>
        <hint name="mcp.title" value="Order details"/>
        <hint name="mcp.optional" value="status"/>
        <hint name="mcp.param.region" value="Customer region: EAST, WEST or NORTH"/>
        <hint name="mcp.param.status" value="OPEN, SHIPPED or CANCELLED (default: any)"/>
    </named-query>
    ...
    <named-entity-graph name="Order.orderDetails">      <!-- what is loaded AND what is returned -->
        <named-attribute-node name="orderDate"/>
        <named-attribute-node name="status"/>
        <named-attribute-node name="total"/>
        <named-attribute-node name="customer" subgraph="customer"/>
        <named-attribute-node name="lines" subgraph="lines"/>
        <subgraph name="customer">
            <named-attribute-node name="name"/>
        </subgraph>
        <subgraph name="lines">
            <named-attribute-node name="quantity"/>
            <named-attribute-node name="price"/>
            <named-attribute-node name="product" subgraph="lines.product"/>
        </subgraph>
        <subgraph name="lines.product">
            <named-attribute-node name="name"/>
            <named-attribute-node name="category"/>
        </subgraph>
    </named-entity-graph>
    <attributes>...</attributes>
</entity>
```

You rarely write the graph by hand: `edit add-query` builds it from attribute paths (see
[Adding one](#adding-one)). An agent calls the tool with `{ "region": "EAST", "pageSize": 20 }` and gets:

```json
{ "query": "order_details", "entity": "Order",
  "items": [ { "id": 1004, "version": 1, "orderDate": "2026-09-02", "status": "CANCELLED", "total": "240.00",
               "customer": { "id": 3, "version": 1, "name": "Initech" },
               "lines": [ { "id": 5, "quantity": 2, "price": "120.00",
                            "product": { "id": 2, "version": 1, "name": "Gadget", "category": "HARDWARE" } } ] } ],
  "nextCursor": "bzox" }
```

- **The graph is the shape.** It lists attributes and relationship paths. Every object also carries its key, and
  its version if it has one, so an agent can go on to `find_entity` or a write tool. A query with no graph returns
  the entity's default shape, as `find_entity` does.
- **The graph is the load plan.** Each relationship level is read in one batch statement for the whole page. The
  query above costs four statements per page (orders, customers, lines, products), whether the page has 3 rows or
  500.
- **References are free.** A to-one relationship outside the graph is returned as its key (`"customer": { "id": 3 }`),
  read from the row's foreign key without another query.
- The graph is found by name: the one named like the query, or the one a `mcp.graph` hint names, so several queries
  can share a graph.
- The tool's description lists the graph, so an agent can pick the query whose shape fits its question.
- Paging is stable: the server adds the entity's key to the `ORDER BY`.

## Named reports

```xml
<named-query name="Order.salesByRegion">
    <description>Total order value and order count per customer region for a date range, excluding cancelled orders.</description>
    <query><![CDATA[
        SELECT o.customer.region AS region, COUNT(o.id) AS orderCount, SUM(o.total) AS totalValue
        FROM Order o
        WHERE o.orderDate >= :fromDate AND o.orderDate < :toDate AND o.status <> 'CANCELLED'
        GROUP BY o.customer.region
        ORDER BY totalValue DESC
    ]]></query>
    <hint name="mcp.title" value="Sales by region"/>
    <hint name="mcp.param.fromDate" value="Start of the range, inclusive"/>
    <hint name="mcp.param.toDate" value="End of the range, exclusive"/>
</named-query>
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

- Each select item becomes a column named by its `AS` alias; give every item one. The aliases can be used in
  `ORDER BY`.
- `COUNT` is an integer, `AVG` a number, and `SUM`, `MIN` and `MAX` keep their attribute's type, so a sum of decimals
  is a decimal string.
- Paths such as `o.customer.region` are inner joins. Use `LEFT JOIN o.customer c` and select `c.region` to keep rows
  with no related entity.
- A `<` or `&` in the JPQL goes in a CDATA section, as above, or is written `&lt;` and `&amp;`.
- Reports always read the database, whatever the [kinds](entity-kinds.md) of the entities they use.

## Parameters

Parameters are JPQL named parameters (`:region`). Their types come from what they are compared with, so
`o.orderDate >= :fromDate` takes a date and `o.total > :min` a decimal. Agents pass:

| Compared with | Agents pass |
|---|---|
| text, whole number, true/false | the JSON value |
| decimal | a string (or a number) |
| date | `"2026-11-23"` |
| timestamp | a local date-time, `"2026-11-23T08:00:00"` |
| timestamp with time zone | a date-time with offset, `"2026-11-23T08:00:00-05:00"` |

Many databases keep dates in `TIMESTAMP` columns (Chinook's `invoice_date` holds only midnights), so a date range
over one takes `"2025-01-01T00:00:00"`. The tool's description gives an example of each.

Every parameter is required unless the `mcp.optional` hint lists it. When an optional parameter isn't passed, the
comparisons that use it are dropped from the `WHERE` (or `HAVING`) clause: with no `status`,
`o.customer.region = :region AND o.status = :status` reads as `o.customer.region = :region`.

## Hints

The query's own hints describe its tool. The runtime reads them and does not pass them to EclipseLink.

| Hint | Value |
|---|---|
| `mcp.title` | The tool's title |
| `mcp.param.<name>` | What a parameter means, for agents |
| `mcp.optional` | Parameters agents may leave out, comma-separated |
| `mcp.graph` | The entity graph to load and return, when it is not named like the query |
| `mcp.tool` | The tool name without its prefix, when the one from the query name doesn't suit |

The `<description>` is the tool's description. EclipseLink query hints that only tune the query, such as
`eclipselink.batch` or `eclipselink.jdbc.fetch-size`, are passed through. Hints that would change what the tool
means (read-only, cache usage, refresh, locking, result type, fetch or load graphs, history) are refused, because
the server sets those itself.

## Adding one

`edit add-query` adds a named query to an entity's mapping file and validates it against the database, like any
other edit:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales add-query Order orderDetails \
  "SELECT o FROM Order o WHERE o.customer.region = :region AND o.status = :status ORDER BY o.orderDate DESC" \
  --description "Orders for one customer region, each with its customer and its lines." \
  --hint "mcp.title=Order details" --hint "mcp.optional=status" \
  --hint "mcp.param.region=Customer region: EAST, WEST or NORTH" \
  --graph "orderDate, status, total, customer.name, lines.quantity, lines.price, lines.product.name"
```

`--graph` takes attribute paths and writes the entity graph of the same name. `edit remove-query Order.orderDetails`
removes a query, and its graph unless another query uses it. You can also edit the XML by hand; `--validate` checks
it.

## Checking them

Every named query is checked when the server starts and on `--validate`, which lists each tool with its query
name. EclipseLink compiles the JPQL, so a path, entity or parameter that doesn't resolve fails startup with a message
naming the query and its file. The server also refuses:

- anything but a `SELECT` (an `UPDATE` or `DELETE` belongs in a [named write](writes-and-locking.md)). A `SELECT` by primary
  key, such as `WHERE o.id = :orderId`, is fine: its tool returns one row, or none;
- native SQL in the JPQL: `FUNCTION`, `SQL`, `OPERATOR`, `COLUMN` and `TABLE`;
- positional parameters (`?1`), hints it doesn't know, and `mcp.optional` or `mcp.param` entries for parameters the
  query doesn't use.

Try one before you commit it:

```sh
java -jar persidom-mcp-server.jar call --definition defs/sales report_sales_by_region \
  '{"fromDate":"2026-01-01","toDate":"2027-01-01"}'
```

`edit` keeps them working while the model changes: `rename-entity` updates the JPQL, the query and graph names, and
`rename-attribute` updates the paths in queries and graphs that reach the attribute.

## Moving from YAML queries and reports

Definitions made for 0.1.0-alpha.3 and earlier kept queries in `queries/*.yaml`, reports in `reports/*.yaml` and writes in
`writes/*.yaml`. The server no longer reads those folders and says so at startup. Convert a definition once:

```sh
java -jar persidom-mcp-server.jar migrate --definition defs/sales
```

`migrate` writes each query and report as JPQL in its root entity's mapping file (with an entity graph for a
query's `graph`), moves each write to `model/<Entity>.<label>_write.yaml`, and removes the old files. Tool names
stay the same. Review the diff and run `--validate`.

## Not built yet

- `asOf` on named queries and reports. They read current data only. Use `find_entity` or `query_entities` for
  [as-of reads](history-and-as-of.md).
- A hint to keep a named query out of the tool list (roadmap J5, on request).
- A per-query JSON binding file to rename or flatten attributes (option B in
  [spec 4.8](../design/server-definition.md#48-loading-related-data-and-json-shapes)).
