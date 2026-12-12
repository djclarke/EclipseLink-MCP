# Row history and as-of reads

Row history keeps every version of a row that agents change, in a history table in the same database. With it,
agents and auditors can see how a row changed over time (`entity_history`) and read data as it was at any moment
(`asOf`). The precise rules are in [server definition 2.10](../design/server-definition.md#210-change-history-and-change-records),
and the [Chinook sample](../samples/chinook/README.md) walks through turning it on.

History is off until you turn it on for an entity. The design-time skill recommends it for every
[writable](entity-kinds.md) entity, together with [change records](audit.md#change-records).

## How it works

For each entity with history, a table such as `audit.track_hist` holds the entity's mapped columns plus two times:

| Column | Meaning |
|---|---|
| `row_start` | When this version became current |
| `row_end` | When it was replaced or deleted. Empty for the current version |

EclipseLink's `HistoryPolicy` writes it. An update closes the open version and inserts the new one with the same
time, and a delete closes it. Both happen in the write's own transaction, so a rolled-back change leaves no history.
The times come from the database's clock, so several server instances agree on the order of changes.

Row history records changes made **through this server**. If other applications also write the table, a complete
history needs the database's own mechanism, such as triggers or temporal tables.

## Turning it on

The server's account has no rights to create tables, so turning history on is one step for the DBA and one for the
definition.

**1. Ask for history.** Run `edit history` for each entity:

```sh
java -jar eclipselink-mcp-server.jar edit --definition defs/store history Track audit.track_hist
```

Without a table name, the default is `<TABLE>_HIST` beside the entity's table. While the table is missing, the edit
changes nothing and prints the statements the DBA must run: the `CREATE TABLE`, a first version of every existing
row (so the first change keeps the values from before), and the grants. H2 and PostgreSQL syntax are supported.

**2. The DBA runs the statements.** Then run the same `edit history` again, and it goes through.

**3. Check.** `--validate` lists the history tables on its `history:` line. The server also checks every history table
and column each time it starts.

An entity locked through a parent (an order line through its order) needs history on the parent too, so an order
and its lines can be read as of the same time. `edit history Track none` turns history off again.

## What agents get

Once any entity keeps history, the server adds a tool and a parameter.

### `entity_history`

Every version of one row, oldest first:

```json
{ "entity": "Customer", "id": 1,
  "versions": [
    { "rowStart": "2026-12-10T19:38:07.730351Z", "rowEnd": "2026-12-10T19:38:34.704711Z",
      "item": { "id": 1, "city": "São José dos Campos", "version": 1, "supportRep": { "id": 3 } } },
    { "rowStart": "2026-12-10T19:38:34.704711Z", "rowEnd": null,
      "item": { "id": 1, "city": "Laval", "version": 2, "supportRep": { "id": 3 } } } ] }
```

Items have `find_entity`'s shape and value formats. `rowEnd` is null for the current version, and set on the last
version of a deleted row. Who made each change isn't returned: that is in the change records, for auditors.

### `asOf` on `find_entity` and `query_entities`

```json
{ "entity": "Track", "id": 1, "select": ["name", "unitPrice", "album.title"], "asOf": "2026-12-10T14:30:00Z" }
```

- The time is ISO-8601 with an offset (`Z` or `-05:00`). A time without an offset is refused as ambiguous.
- Related entities the read loads are read as of the same time.
- Every entity the read reaches through `select`, `filter` or `orderBy` must keep history, because one without it
  can only be read as it is now. Other to-one relationships are shown as their key.
- A row that didn't exist at that time, or before history was turned on, is `NOT_FOUND`.
- `count` counts as of the same time.
- The parameter's description names the entities that keep history, so agents know where it works.

To see related data as it was at one version, pass that version's `rowStart` as `asOf` to `find_entity`.

## Confidential attributes

History keeps every mapped attribute, including those marked `confidential` with
[`edit audit`](audit.md#what-an-audit-line-may-show). History is evidence of what a row was, so whoever reads it
(auditors, `entity_history`, `asOf` reads) is expected to apply the data protection policies that govern that data.
`confidential` still keeps values out of audit lines and change records. See the decision,
[S13b](../design/decisions.md#s13b-row-history-keeps-every-attribute).

## Protecting the history

History tables should belong to a role other than the server's account. The account needs only `SELECT` and
`INSERT` on them, plus `UPDATE` of `row_end` alone, which closing a version needs (a column grant on PostgreSQL). It
never needs `DELETE`. Startup, `--validate` and `edit` warn when the account could alter the trail. The Chinook
sample also adds a trigger that refuses changes to a closed version.

Retention and erasure requests (GDPR Art. 17, for example) must cover history tables too. The table owner's role
does that outside the server, which never deletes history.

## What it costs

In the Chinook sample on PostgreSQL 16, an `update_track` call goes from one statement to five in one transaction,
and the median time goes from 2.9 ms to 3.8 ms. Reads don't change unless they ask for `asOf`. Storage starts with one
version of every existing row, then grows by one row per change. The sample's
[impacts table](../samples/chinook/README.md#what-changes) has the details.

## Not built yet

- `asOf` on named queries and reports.
- History of entities with inheritance or mapped to several tables.
