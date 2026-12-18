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
java -jar persidom-mcp-server.jar edit --definition <dir> set-kind Country reference
java -jar persidom-mcp-server.jar edit --definition <dir> set-kind SpecialOffer reference --ttl 1h
java -jar persidom-mcp-server.jar edit --definition <dir> set-kind Product external
java -jar persidom-mcp-server.jar edit --definition <dir> set-kind Order writable
```

- `--ttl` takes a number and a unit: `30s`, `30m`, `1h`, `1d`, up to 24 days. It applies to `reference` only.
- Several entities can change in one edit, comma separated: `set-kind ProductCategory,ProductSubcategory reference`. Entities that refer to each other must become `reference` together.
- Every edit is validated against the database. If it breaks a rule below, nothing changes and the message says what to do.

## What a kind writes into the mapping file

A kind is an EclipseLink configuration you can read. `set-kind` records the kind as a property of the entity, and
writes the EclipseLink settings that make it work right beside it, in the entity's mapping file
(`model/<Entity>.xml`):

| Kind | `read-only` on `<entity>` | `<cache>` |
|---|---|---|
| `reference` | `read-only="true"` | `<cache isolation="SHARED" type="FULL"/>`, with `<expiry>` in milliseconds from `--ttl` |
| `external` | `read-only="true"` | `<cache isolation="ISOLATED"/>` |
| `writable` | none | `<cache isolation="ISOLATED"/>` |

For example, `set-kind SpecialOffer reference --ttl 1h` gives:

```xml
<entity class="SpecialOffer" access="VIRTUAL" read-only="true">
    <table name="specialoffer" schema="sales"/>
    <cache isolation="SHARED" type="FULL"><expiry>3600000</expiry></cache>
    <property name="mcp.kind" value="reference"/>
```

`init` writes every entity this way as `external`, so a new definition is complete from the start.

### Tuning the settings

The file is the configuration, so you can change it by hand. The kind fixes two things only: whether the entity is
read-only, and whether its cache is shared (`SHARED` for `reference`, `ISOLATED` for the others). Anything else is
yours to set. For a `reference` entity, that means its cache [type and size](https://eclipse.dev/eclipselink/documentation/latest/jpa/extensions/jpa-extensions.html#cache),
an `<expiry>` in milliseconds, or an `<expiry-time-of-day>` such as a nightly refresh:

```xml
<cache isolation="SHARED" type="SOFT" size="500">
    <expiry-time-of-day hour="3"/>
</cache>
```

When the server starts, it checks each mapping against its kind. A setting that breaks the kind is refused, and the
message names the entity, what is wrong and the command that puts it right:

```text
Customer is writable, but its mapping has <cache isolation="SHARED">, where it needs ISOLATED.
Fix Customer's mapping file, or run edit set-kind Customer writable to write the kind's settings
```

Running `set-kind` again rewrites the kind's settings. For a `reference` entity it keeps the cache type and size you
chose and replaces the expiry with `--ttl` (or removes it, without `--ttl`).

### Definitions made with 0.1.0-alpha.4 and earlier

Earlier definitions kept only the `mcp.kind` property (and `mcp.cache-ttl` for a time to live), and the server
applied the settings itself. Those definitions still run: an entity whose mapping has neither `read-only` nor
`<cache>` gets its kind's settings at startup, and the server warns. To write the settings into the files, run once:

```sh
java -jar persidom-mcp-server.jar migrate --definition <dir>
```

`migrate` adds `read-only`, `<cache>` and an explicit `mcp.kind` to each such entity, turns `mcp.cache-ttl` into
`<expiry>`, and leaves the rest of each file as it was. A hand-written mapping file gets the same treatment.

To see what is set, run the server with `--validate`. It lists every entity with its kind, such as `Customer (writable), Product (external), Country (reference, ttl 1h)`. Agents see the same in `describe_entity`'s `kind`.

## Making an entity writable takes two steps

Servers are read-only by default, and a write needs two separate choices:

1. **The entity is `writable`** in the model (`edit set-kind Order writable`). This says the table is one this server may change.
2. **The entity's actions are listed in `tools.writes`** in `persidom.yaml` (`Order: [create, update]`). This switches the write tools on for this deployment.

A `writable` entity that is not in `tools.writes` is simply read-only and uncached. That lets the same model serve a deployment with writes switched off.

Every entity a write tool changes must be `writable`, not only the one the tool is named for:

- the entity it creates, updates or deletes;
- the rows it creates along with it, such as an order's lines in `create_order`;
- the entity it is locked through, such as the order whose version `add_order_line` checks and increments.

An entity locked through a writable one (an order line through its order) is writable too. `set-kind Order writable` makes its lines writable in the same edit, and `set-kind Order external` takes them back to `external`, so you rarely need to set a line's kind yourself.

## Rules, and what the errors mean

The server checks these when it starts, and `edit` checks them before it saves a change.

| Rule | Why | The message, and the fix |
|---|---|---|
| A `reference` entity may refer only to `reference` entities | A cached row that points at uncached rows would serve them stale, or pull them into the shared cache | `Customer is a reference entity, so it is cached, but it refers to entities that are not: orders (Order, writable)`. Make the target `reference` too, remove a collection (`edit remove-attribute Customer orders`), or unlink a to-one (`edit unlink`) |
| Only `writable` entities may be listed in `tools.writes` | Read-only entities cannot be changed | `tools.writes allows [create, update] on Customer, which is external (the default)`. Run `edit set-kind Customer writable` |
| Everything a write tool changes is `writable` | Otherwise the database would not receive part of the change | `create_order changes entities that are not writable ... OrderLine (the rows it creates as 'lines') is external (the default)`. Run the `set-kind` command the message gives |
| An entity locked through a writable one cannot be marked `reference` or `external` | Its rows change with its lock holder's | `OrderLine is locked through Order, which is writable, so it is writable too`. Remove the line's own kind or set it to `writable` |
| Only a `reference` entity has a time to live | Nothing else is cached | `only a reference entity has a cache time to live`, or `a cache expiry, which only a reference entity has`. Remove `--ttl` or the `<expiry>`, or make the entity `reference` |
| The mapping's `read-only` and `<cache isolation>` match the kind | They are what the kind means | `Product is external, but its mapping has no read-only="true"`. Fix the file, or run the `set-kind` command the message gives |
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
