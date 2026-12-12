# Entity kinds: reference, external and writable

Every entity in a server definition has a **kind**. The kind answers one question: *who changes this table's rows while the server is running?* The answer decides two things for you:

- whether the server may **cache** the rows, or must read the database on every call;
- whether agents may **change** the rows through write tools.

This page is the user guide. The implementer's rules are in [server definition 2.8](../design/server-definition.md#28-entity-kinds-reference-external-and-writable).

## The three kinds

| Kind | Who changes the rows | Agents can | Caching |
|---|---|---|---|
| `reference` | Nobody while the server runs, or only a release or a rare planned update. Countries, currencies, categories, shipping methods. | Read | **Cached** and shared by all callers, until the server restarts or an optional time to live passes |
| `external` (the default) | Other applications and back-end systems, but never this server. Prices set by a pricing system, customers kept in a CRM. | Read | **Never cached.** Every call reads the database |
| `writable` | This server's write tools, and possibly other applications too. Orders an agent places. | Read, and write through the tools you enable | **Never cached** |

An entity you have not classified is `external`. That is the safe default: it is read-only and always current. The only cost is speed, so nothing forces you to classify a table until you want caching or writes.

## Choosing a kind

Ask of each table: *can its rows change while the server is running, and if so, who changes them?*

1. **Agents should change them through this server:** `writable`.
2. **Something else changes them during the day:** `external`.
3. **They change only with a release, or rarely and on a schedule:** `reference`. If they can change between restarts, add a time to live so a change shows up without one.

When in doubt, choose `external`. It is always correct, and `reference` is only faster. Choose `reference` for small lookup tables: a cached entity keeps every row it has read in memory.

A real judgment call is a product catalogue. If prices change only when a new catalogue ships, `reference` is right. If a pricing system changes them during the day, the table is `external`.

## Setting a kind

The [design-time skill](../skills/configure-server-from-schema/SKILL.md) asks the question above for each entity and runs the command for you. By hand, use `edit set-kind`:

```sh
java -jar eclipselink-mcp-server.jar edit --definition <dir> set-kind Country reference
java -jar eclipselink-mcp-server.jar edit --definition <dir> set-kind SpecialOffer reference --ttl 1h
java -jar eclipselink-mcp-server.jar edit --definition <dir> set-kind Product external
java -jar eclipselink-mcp-server.jar edit --definition <dir> set-kind Order writable
```

- `--ttl` takes a number and a unit: `30s`, `30m`, `1h`, `1d`. It applies to `reference` only.
- Several entities can change in one edit, comma separated: `set-kind ProductCategory,ProductSubcategory reference`. Entities that refer to each other must become `reference` together.
- Every edit is validated against the database. If it breaks a rule below, nothing changes and the message says what to do.

The command records the kind in the model file as a property of the entity:

```xml
<entity class="Product" access="VIRTUAL">
    <property name="mcp.kind" value="reference"/>
    <property name="mcp.cache-ttl" value="1h"/>
```

To see what is set, run the server with `--validate`. It lists every entity with its kind, such as `Customer (writable), Product (external), Country (reference, ttl 1h)`. Agents see the same in `describe_entity`'s `kind`.

## Making an entity writable takes two steps

Servers are read-only by default, and a write needs two separate choices:

1. **The entity is `writable`** in the model (`edit set-kind Order writable`). This says the table is one this server may change.
2. **The entity's actions are listed in `tools.writes`** in `eclipselink-mcp.yaml` (`Order: [create, update]`). This switches the write tools on for this deployment.

A `writable` entity that is not in `tools.writes` is simply read-only and uncached. That lets the same model serve a deployment with writes switched off.

Every entity a write tool changes must be `writable`, not only the one the tool is named for:

- the entity it creates, updates or deletes;
- the rows it creates along with it, such as an order's lines in `create_order`;
- the entity it is locked through, such as the order whose version `add_order_line` checks and increments.

An entity locked through a writable one (an order line through its order) is writable automatically, so you rarely need to set a line's kind yourself.

## Rules, and what the errors mean

The server checks these when it starts, and `edit` checks them before it saves a change.

| Rule | Why | The message, and the fix |
|---|---|---|
| A `reference` entity may refer only to `reference` entities | A cached row that points at uncached rows would serve them stale, or pull them into the shared cache | `Customer is a reference entity, so it is cached, but it refers to entities that are not: orders (Order, writable)`. Make the target `reference` too, remove a reverse list (`edit remove-attribute Customer orders`), or unlink a to-one (`edit unlink`) |
| Only `writable` entities may be listed in `tools.writes` | Read-only entities cannot be changed | `tools.writes allows [create, update] on Customer, which is external (the default)`. Run `edit set-kind Customer writable` |
| Everything a write tool changes is `writable` | Otherwise the database would not receive part of the change | `create_order changes entities that are not writable ... OrderLine (the rows it creates as 'lines') is external (the default)`. Run the `set-kind` command the message gives |
| An entity locked through a writable one cannot be marked `reference` or `external` | Its rows change with its lock holder's | `OrderLine is locked through Order, which is writable, so it is writable too`. Remove the line's own kind or set it to `writable` |
| Only a `reference` entity has a time to live | Nothing else is cached | `only a reference entity has a cache time to live`. Remove `--ttl` or make the entity `reference` |
| A `reference` entity cannot be multitenant | The cache is shared by every caller | Keep tenant data `external` or `writable` ([multitenancy](multitenancy.md)) |
| In a multitenant model, a shared entity cannot be `writable` | One tenant's agent would change rows every tenant sees | Make it `reference` or `external` ([multitenancy](multitenancy.md)) |

Any kind may refer to a `reference` entity, and `external` and `writable` entities may refer to each other freely. Each side of a relationship is read by its own kind: an uncached order line still gets its cached product from the cache.

## What agents and callers see

- **Stale reads are possible only for `reference` data**, and only until the time to live passes or the server restarts. `find_entity` with `refresh: true` reads the database for any kind.
- **`external` and `writable` data is always current.** Each tool call reads the database, so an agent never sees a row older than its call.
- **Write tools copy current values.** When `create_order` copies a product's price onto a line, it reads the database, even if the product is cached `reference` data.
- **Named reports always read the database**, whatever the kinds of the entities they use.
- With several server instances, each has its own cache of `reference` data. Since that data is read-only, instances can differ only for as long as the time to live.

## Worked example: AdventureWorks

The [AdventureWorks sample](../samples/adventureworks/README.md) classifies its 20 entities like this:

| Kind | Entities | Reasoning |
|---|---|---|
| `reference` | ProductCategory, ProductSubcategory, ShipMethod, AddressType; SpecialOffer with `--ttl 1h` | Catalogue and lookup tables change only with a release. Marketing adds offers now and then, so they expire hourly |
| `external` | Product, Customer, Store, SalesPerson, SalesTerritory, Person, Address, StateProvince and others | Prices, people and stores change during the day. A territory's sales totals change with every order, so the provinces that refer to it cannot be cached either |
| `writable` | SalesOrderHeader, SalesOrderDetail, EmailAddress | What the sample's write tools change |

Two things it had to do to satisfy the rules:

- It removed the list of products from ProductSubcategory, because a cached subcategory may not refer to uncached products. Products still refer to their subcategory.
- It made ProductCategory and ProductSubcategory `reference` in one edit, because they refer to each other.

## Kinds and multitenancy

In a [multitenant](multitenancy.md) model, the kind and the tenancy of each entity go together:

| | Tenant entity (rows belong to one tenant) | Shared entity (every tenant sees it) |
|---|---|---|
| `reference` | Never: the cache is shared by every caller | Yes: a catalogue or lookup table cached for all tenants |
| `external` | Yes | Yes |
| `writable` | Yes | Never: a change would reach every tenant |

A model that is not multitenant has only shared entities, and any kind is allowed.
