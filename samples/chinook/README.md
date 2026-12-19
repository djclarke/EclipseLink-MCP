# Chinook music store

A complete, read-write [Persidom MCP](../../README.md) server over [Chinook](https://github.com/lerocha/chinook-database), the
well-known sample database of a digital music store: artists, albums and tracks; customers, invoices and the
employees who support them; playlists. It runs on PostgreSQL.

This sample stands on its own: everything it uses is in this folder, plus the runtime JAR.

| Folder or file | What it is |
|---|---|
| [db/setup-postgresql.sh](db/setup-postgresql.sh) | Downloads Chinook, checks it, and creates the `chinook` database on PostgreSQL |
| [db/chinook-mcp-postgresql.sql](db/chinook-mcp-postgresql.sql) | What a DBA adds so agents can write safely: lock versions, generated keys, two accounts |
| [db/history-postgresql.sql](db/history-postgresql.sql) | What a DBA adds to turn row history on, a separate step |
| [chinook-generated](chinook-generated) | The raw `init` output for all 11 tables, untouched. A golden test keeps it current. |
| [shape-music-store.sh](shape-music-store.sh) | The validated `edit` commands that turn that output into the music-store model |
| [music-store](music-store) | The finished server: the shaped model, 6 named reports, 4 named queries and 14 write operations |
| [enable-history.sh](enable-history.sh) | Turns row history on in a copy of the music store |
| [from-scratch](from-scratch/README.md) | A demo walkthrough: generate a server for stock Chinook with the Claude skill, from an empty folder |
| [h2](h2) | The H2 copy the automated tests use. You do not need it to run the sample. |

## The database

Chinook models an online music store in the style of iTunes. Each table is a noun in the store, connected by
foreign keys:

```mermaid
erDiagram
    artist ||--o{ album : "releases"
    album ||--o{ track : "contains"
    genre |o--o{ track : "classifies"
    media_type ||--o{ track : "is format of"
    playlist ||--o{ playlist_track : "lists"
    track ||--o{ playlist_track : "appears on"
    customer ||--o{ invoice : "buys"
    invoice ||--o{ invoice_line : "has"
    track ||--o{ invoice_line : "sold as"
    employee |o--o{ customer : "supports"
    employee |o--o{ employee : "manages"

    artist {
        int artist_id PK "generated (added)"
        varchar name
        int version "added"
    }
    album {
        int album_id PK "generated (added)"
        varchar title
        int artist_id FK
        int version "added"
    }
    track {
        int track_id PK "generated (added)"
        varchar name
        int album_id FK
        int media_type_id FK
        int genre_id FK
        varchar composer
        int milliseconds
        int bytes
        numeric unit_price
        int version "added"
    }
    genre {
        int genre_id PK
        varchar name
    }
    media_type {
        int media_type_id PK
        varchar name
    }
    playlist {
        int playlist_id PK "generated (added)"
        varchar name
        int version "added"
    }
    playlist_track {
        int playlist_id PK, FK
        int track_id PK, FK
        timestamp added_at "added"
        int position "added"
    }
    customer {
        int customer_id PK "generated (added)"
        varchar first_name
        varchar last_name
        varchar company
        varchar address
        varchar city
        varchar state
        varchar country
        varchar postal_code
        varchar phone
        varchar fax
        varchar email
        int support_rep_id FK
        int version "added"
    }
    employee {
        int employee_id PK
        varchar last_name
        varchar first_name
        varchar title
        int reports_to FK
        timestamp birth_date
        timestamp hire_date
        varchar address "and city, state, country, postal_code"
        varchar phone "and fax, email"
    }
    invoice {
        int invoice_id PK "generated (added)"
        int customer_id FK
        timestamp invoice_date
        varchar billing_address "and billing city, state, country, postal code"
        numeric total
    }
    invoice_line {
        int invoice_line_id PK "generated (added)"
        int invoice_id FK
        int track_id FK
        numeric unit_price
        int quantity
    }
```

The diagram shows the PostgreSQL port that this sample loads, with its snake_case names. Columns marked
"added" are not in upstream Chinook: [db/chinook-mcp-postgresql.sql](db/chinook-mcp-postgresql.sql) adds them
(see [What the sample adds to Chinook](#what-the-sample-adds-to-chinook)). The SQLite tutorial has the
[original diagram](https://www.sqlitetutorial.net/sqlite-sample-database/) of the SQLite version, whose names
are plural and CamelCase (`albums`, `AlbumId`).

The 1.4.5 data: 275 artists, 347 albums, 3,503 tracks in 25 genres and 5 media types, 59 customers, 8 employees,
412 invoices with 2,240 lines (2021 to 2025), and 18 playlists.

## Set it up

You need Java 21, Maven 3.9.10 or later (on a Mac: `brew install openjdk@21 maven`) and a PostgreSQL server. Run
every command from the repository root, in one terminal (bash or zsh). Once it is set up, go to [Run it](#run-it);
[How it was made](#how-it-was-made) is background.

**1. Build the server and fetch the PostgreSQL driver**, which the runtime does not bundle:

```sh
mvn -q package -DskipTests                                 # builds target/persidom-mcp-server-*.jar
mvn -q dependency:copy -Dartifact=org.postgresql:postgresql:42.7.4 -DoutputDirectory=target/chinook/drivers
```

**2. A PostgreSQL server you can reach as a superuser**, version 14 or later, with `psql` on your `PATH`. Any of:

```sh
# Homebrew on a Mac. The superuser is your macOS user, so leave out PGUSER below.
brew install postgresql@16
brew services start postgresql@16
export PATH="$(brew --prefix postgresql@16)/bin:$PATH"

# Docker. The superuser is postgres, with the password you choose here.
docker run -d --name chinook-db -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:17
export PGUSER=postgres PGPASSWORD=postgres
```

The Docker container has its own `psql`, but the script runs yours, so install one too (on a Mac,
`brew install libpq` and put `$(brew --prefix libpq)/bin` on your `PATH`).

**3. Create the database**, about five seconds:

```sh
PGHOST=localhost sh samples/chinook/db/setup-postgresql.sh
```

Run it again whenever you want the shipped data back. The AdventureWorks sample can share the server: both use an
`mcp_reader` account with the same password, which the scripts create only if it is missing.

`setup-postgresql.sh`:

1. downloads `Chinook_PostgreSql.sql` from the upstream [v1.4.5 tag](https://github.com/lerocha/chinook-database/tree/v1.4.5)
   into `target/chinook/` once, and stops unless its SHA-256 is
   `e3fde5c1a5b51a2a91429a702c9ca6e69ba56e6c7f5e112724d70c3d03db695e`;
2. runs it, which drops and recreates the `chinook` database;
3. runs `chinook-mcp-postgresql.sql`;
4. with `--with-history` only, runs `history-postgresql.sql` too, for a database that starts with history on. Leave
   it out to follow [Turn on history](#turn-on-history) step by step.

With `--stock` instead, it stops after step 2 and adds only two accounts: Chinook exactly as upstream ships it, for
the [from-scratch walkthrough](from-scratch/README.md).

Chinook itself is never committed to this repository. Only the Persidom MCP JAR is needed at run time, plus
the PostgreSQL JDBC driver, which the runtime does not bundle; `--drivers` points at it.

## How it was made

This is the flow the [configure-server-from-schema](../../skills/configure-server-from-schema/SKILL.md) skill
drives with a data owner, done once and recorded.

**1. Make the database writable safely.** Upstream Chinook has no optimistic lock versions and no generated keys,
so agents could only read it. [What the sample adds](#what-the-sample-adds-to-chinook) lists the changes.

**2. Generate.** `init` reads the schema through the read-only account and writes a starter definition for every
table ([chinook-generated](chinook-generated), with its own README listing entities and relationships). It finds
the five `version` columns and the seven identity keys by itself.

```sh
export CHINOOK_DB_PASSWORD=reader
java -jar target/persidom-mcp-server-*.jar init \
  --url jdbc:postgresql://localhost:5432/chinook --user mcp_reader --password-env CHINOOK_DB_PASSWORD \
  --drivers target/chinook/drivers --name chinook --include '*' --out samples/chinook/chinook-generated
```

A golden test keeps [chinook-generated](chinook-generated) in step with `init` ([h2/README.md](h2/README.md)).

**3. Shape the model.** [shape-music-store.sh](shape-music-store.sh) is the list of `edit` commands: keys renamed to
`id`; `Invoice.invoiceLines` renamed to `lines`; the collections agents use with their parent added with
`add-inverse` (an album's tracks, an artist's albums, a customer's invoices, an employee's customers and
`directReports`, a playlist's `tracks`), while a genre's 1,297 tracks stay out as `init` left them; a playlist's tracks kept in `position` order with `ordered`; employees' birth dates and everyone's fax numbers removed; `PlaylistTrack` locked through its playlist;
descriptions added; and what audit lines may show: customers' phone and email marked `confidential`, track prices
marked `values`. Row history is a later, separate step ([Turn on history](#turn-on-history)). Each edit is validated
against the database and undone if it breaks anything. The model in
[music-store/model](music-store/model) is the script's output, with the licence header added.

```sh
DRIVERS=target/chinook/drivers sh samples/chinook/shape-music-store.sh    # writes target/chinook/music-store
```

**4. Reports, queries and writes.** The JPQL named queries in the [music-store](music-store) mapping files, the
`model/*_write.yaml` write files, and `tools.writes` in its descriptor.

## Run it

```sh
export CHINOOK_DB_PASSWORD=store        # mcp_store: the account allowed only the sample's changes
JAR=$(ls target/persidom-mcp-server-*.jar | grep -v original)
java -jar "$JAR" --definition samples/chinook/music-store --drivers target/chinook/drivers --validate
java -jar "$JAR" call --definition samples/chinook/music-store --drivers target/chinook/drivers \
  report_top_artists '{"pageSize":5}'
```

`report_top_artists` prints the five artists with the most tracks, Iron Maiden first with 213. Next, try the
read tools in [What agents can do](#what-agents-can-do), and the writes, conflicts and constraint violation in
[Write](#write); they run as dry runs unless you add `--commit`. After a `--commit`, run step 3 again to reset.

The definition has [tests](../../docs/testing-a-definition.md) in [music-store/tests](music-store/tests): the
best-selling report, a playlist built track by track, two editors and a `CONFLICT`, an invoice, and writes the
server refuses. Each runs in a transaction that is rolled back, so they change nothing:

```sh
java -jar "$JAR" --definition samples/chinook/music-store --drivers target/chinook/drivers --test
```

Add `--writes none` to run only the two read tests, as with the read-only `mcp_reader` account.

Any MCP client that starts a stdio server can use it, with the command, arguments and environment below. Claude
Desktop and Claude Code are shown here; [Connecting agents and clients](../../docs/connecting-clients.md) covers
Eclipse Theia, VS Code and your own agent.

**Claude Desktop:** add the server to `~/Library/Application Support/Claude/claude_desktop_config.json` (Settings,
Developer, Edit Config), then quit and reopen Claude Desktop. Desktop does not read your shell's `PATH`, so give
the full path to `java` (`/opt/homebrew/opt/openjdk@21/bin/java` with Homebrew), the JAR, the definition and the
drivers:

```json
{
  "mcpServers": {
    "chinook": {
      "command": "/opt/homebrew/opt/openjdk@21/bin/java",
      "args": ["-jar", "/path/to/Persidom-MCP/target/persidom-mcp-server-0.2.0-SNAPSHOT.jar",
               "--definition", "/path/to/Persidom-MCP/samples/chinook/music-store",
               "--drivers", "/path/to/Persidom-MCP/target/chinook/drivers"],
      "env": { "CHINOOK_DB_PASSWORD": "store" }
    }
  }
}
```

**Claude Code**, from the repository root:

```sh
claude mcp add chinook -e CHINOOK_DB_PASSWORD=store -- java -jar "$PWD/$JAR" \
  --definition "$PWD/samples/chinook/music-store" --drivers "$PWD/target/chinook/drivers"
```

The descriptor defaults to `jdbc:postgresql://localhost:5432/chinook` as `mcp_store`; `CHINOOK_DB_URL` and
`CHINOOK_DB_USER` override them.

## What agents can do

### Read

The four built-in tools work on every entity: `list_entities`, `describe_entity`, `find_entity` and
`query_entities` (filters, select paths, sorting, paging). With history turned on
([Turn on history](#turn-on-history)), `entity_history` returns every version of one row, and `asOf` on
`find_entity` and `query_entities` reads entities as they were at a time (Employee, Genre and MediaType keep no
history, so paths into them are refused as of a time). The named tools answer common questions in one call:

| Tool | Answers |
|---|---|
| `report_top_artists` | Artists with the most tracks (`pageSize` for a top N) |
| `report_best_selling_artists` | Copies sold per artist for a date range, optionally one `genre` |
| `report_album_summary` | Per album: tracks, total and average length, total size; optionally one `genre` |
| `report_sales_by_country` | Invoices and sales per billing country, for a date range |
| `report_sales_by_genre` | Copies sold per genre, for a date range |
| `report_sales_by_support_rep` | Sales of each support agent's customers, for a date range |
| `query_album_tracks` | Albums by artist name or pattern, with their tracks, genre and media type |
| `query_customer_invoices` | One customer's invoices, newest first, with lines, tracks and albums |
| `query_playlist_tracks` | Playlists by name or pattern, with their version and tracks in playing order |
| `query_org_chart` | Employees with their manager, direct reports and customers |

Amounts come back as strings (`"0.99"`), and dates as ISO-8601, by the fixed type contract.

### Write

| Entity | Allowed | Tools | Lock |
|---|---|---|---|
| Customer | create, update | `create_customer`, `update_customer` | `version` |
| Invoice | create | `create_invoice` (with its lines) | none needed: a new invoice cannot conflict, and an issued one never changes |
| Artist | create, update | `create_artist`, `update_artist` | `version` |
| Album | create, update | `create_album` (with its tracks), `update_album` | `version` |
| Track | create, update | `add_track`, `update_track` | `version` |
| Playlist | create, update, delete | `create_playlist`, `update_playlist`, `delete_playlist` | `version` |
| PlaylistTrack | create, update, delete | `add_playlist_track`, `move_playlist_track`, `remove_playlist_track` | through its playlist |

Employees, genres, media types and invoice lines are read-only: they are not listed under `tools.writes`.

What the operations show:

- **A parent with its children in one transaction.** `create_invoice` takes a customer and its lines and creates
  them together. `create_album` does the same for an album and its tracks. The database assigns every id.
- **Snapshots.** Each invoice line copies the track's current price, and the invoice copies the customer's current
  address, so repricing a track or moving a customer later does not change past invoices.
- **Totals.** The invoice total is the sum of quantity × unit price over its lines.
- **Optimistic locking with no server state.** Every item carries its `version`; an update passes it back and gets
  the new one. A stale version gets `CONFLICT`, with the read to make before deciding, with the user, whether the
  change is a duplicate, a conflict, or still applies.
- **Locking through a parent.** A playlist entry has no version of its own. Adding or removing one checks and
  increments the playlist's version (`playlistVersion`), so two people editing the same playlist cannot both win.
- **Order.** A playlist plays its tracks in `position` order, 0 for the first. `add_playlist_track` adds a track
  at the end or at a position, `move_playlist_track` moves one, and `remove_playlist_track` closes the gap; the
  server renumbers the other tracks in the same transaction, as ordinary updates, so row history sees each move.
- **The database has the last word.** Deleting a playlist that still has tracks gets `CONSTRAINT_VIOLATION`.

`call` runs write tools as a dry run, rolled back, unless you pass `--commit`:

```sh
C() { java -jar "$JAR" call --definition samples/chinook/music-store --drivers target/chinook/drivers "$@"; }   # bash and zsh
C create_invoice '{"customer":2,"lines":[{"track":1,"quantity":1},{"track":2,"quantity":2}]}'
C update_track '{"id":1,"version":1,"unitPrice":"1.29"}'          # new price; sold lines keep 0.99
C add_playlist_track '{"playlistId":18,"trackId":1,"playlistVersion":1}'
C add_playlist_track '{"playlistId":18,"trackId":1,"playlistVersion":0}'   # CONFLICT: read the playlist again
C add_playlist_track '{"playlistId":18,"trackId":2,"playlistVersion":1,"position":0}'      # first; 597 moves to 1
C move_playlist_track '{"id":{"playlistId":18,"trackId":597},"playlistVersion":1,"position":0}'
C remove_playlist_track '{"id":{"playlistId":18,"trackId":597},"playlistVersion":1}'
C delete_playlist '{"id":18,"version":1}'                          # CONSTRAINT_VIOLATION: it has a track
```

### Turn on history

The sample runs as a plain read-write server first: the base setup has no audit tables and `music-store` keeps no
history, so every write is just the write. Turning history on is two steps, one for the DBA and one for the
definition, and changes what the server does on every write. This is the walkthrough to show it.

**1. The definition asks for history.** [enable-history.sh](enable-history.sh) copies `music-store` to
`target/chinook/music-store-history` and runs `edit history <Entity> audit.<table>_hist` for every entity agents
change. Each edit is checked against the database, so before the DBA has done anything the first one stops, changes
nothing and prints exactly what the DBA must run:

```sh
export CHINOOK_DB_PASSWORD=store
DRIVERS=target/chinook/drivers sh samples/chinook/enable-history.sh
# Edit not applied: Artist keeps row history in audit.artist_hist, which is missing, ... Ask the DBA to run:
# CREATE SCHEMA IF NOT EXISTS audit;
# CREATE TABLE audit.artist_hist AS SELECT artist_id, name, version FROM artist WHERE 1 = 0;
# ... a first version of every existing row, and the grants for mcp_store
```

**2. The DBA creates the audit schema.** [db/history-postgresql.sql](db/history-postgresql.sql) is those
statements for all eight tables, plus the change table, a trigger and the grants. It runs in well under a second:

```sh
PGHOST=localhost psql -d chinook -f samples/chinook/db/history-postgresql.sql
```

**3. Run the script again.** Every edit now goes through, the descriptor gets an `audit` block for change records,
and the script ends with `--validate`, whose new `history:` line lists the eight tables. Point Claude, or `call`, at
`target/chinook/music-store-history` instead of `samples/chinook/music-store`.

#### What changes

| | Without history (`music-store`) | With history (`music-store-history`) |
|---|---|---|
| Database | Chinook plus versions, keys and accounts | Also an `audit` schema: a `<table>_hist` table for each of the 8 tables agents change, and `mcp_change` |
| Storage | 2.3 MB of tables | Plus 2.0 MB: one first version of each of the 15,569 shipped rows, then one row per change |
| Definition | No `mcp.history` | `mcp.history` on 8 entities (ORM XML properties) and `audit.changes` in the descriptor |
| Tools | 29 | 30: `entity_history` added, and `find_entity` and `query_entities` gain `asOf` |
| `update_track` | 1 `UPDATE` | 1 `UPDATE`, then `SELECT NOW()`, `UPDATE track_hist` (close the old version), `INSERT track_hist` (the new one) and `INSERT mcp_change`: 5 statements, one transaction |
| `create_customer` | 1 `INSERT` | Plus `SELECT NOW()`, `INSERT customer_hist` and `INSERT mcp_change` |
| `add_playlist_track` | `UPDATE playlist` (its version) and `INSERT playlist_track`, plus an `UPDATE playlist_track` for each track whose position moves | Plus a new playlist version in `playlist_hist`, a version in `playlist_track_hist` for the new entry and for each track that moved, and the change record |
| Time per `update_track` | 2.9 ms median, 4.7 ms p95 | 3.8 ms median, 6.4 ms p95 |
| Startup | Checks the database | Also checks every history table and column, and warns if `mcp_store` could alter the trail |
| What `mcp_store` needs | `INSERT`, `UPDATE`, `DELETE` on the sample's tables | Also `SELECT` and `INSERT` on the audit tables and `UPDATE` of `row_end` alone |

The times are 500 updates of one track through the server's tools, in one JVM, against PostgreSQL 16 on the same
machine, after a warm-up; yours will differ, but the extra round trips are the cost. Reads do not change unless they
ask for `asOf`. A failed or refused write still leaves nothing: the history rows and change record are rolled back
with it.

#### What you get

Every change agents make leaves two records in the `audit` schema, written on the write's own connection in the same
transaction as the change, so a change is never committed without them:

- **Row history.** Every version of each row in `audit.<table>_hist`: the mapped columns, `row_start` (when the
  version became current) and `row_end` (when it was replaced or deleted; empty for the current one). EclipseLink's
  `HistoryPolicy` writes them. The times come from the database's clock, so several server instances agree on the
  order of changes.
- **Change records.** One row per write call in `audit.mcp_change`: when, who, which tool, the entity and key, the
  versions before and after, and the names of the attributes changed.

Values live in the history, where the database's grants protect them; change records carry names. Two marks in the
model change that: track prices are `values`, so a price change also records the old and new price; customers'
phone and email are `confidential`, so change records never carry their values and logs mask them. History keeps
them like every other column: whoever reads it applies the data protection policies.

After `C --commit update_track '{"id":1,"version":1,"unitPrice":"1.29"}'`, an auditor (as `mcp_reader`) can ask who
changed track 1 and what it looked like before and after:

```sql
SELECT c.changed_at, c.caller, c.tool, c.attributes, h.version, h.unit_price, h.row_start, h.row_end
FROM audit.mcp_change c
JOIN audit.track_hist h ON h.track_id = CAST(c.entity_key AS INT) AND h.version IN (c.version_before, c.version_after)
WHERE c.entity = 'Track' AND c.entity_key = '1'
ORDER BY h.row_start;
```

The two rows show the version-1 price, 0.99, closed at the moment version 2, at 1.29, became current. Agents see
the same versions, without the caller, with `entity_history`, and can read any entity as it was at a time with
`asOf` ([scenarios 6 and 7](SCENARIOS.md#6-catalog-manager-when-did-this-price-change)).

`mcp_store` may only add to the trail: `SELECT` and `INSERT` on the audit tables, and `UPDATE` of `row_end` alone
(a PostgreSQL column grant), which `HistoryPolicy` needs to close a version. A trigger refuses any update of a
history row that is already closed.

To go back to plain read-write, use `samples/chinook/music-store` again; the audit tables can stay, and
`setup-postgresql.sh` without `--with-history` removes them with the rest of the database.

### Entity kinds and tenancy

Recorded here until the runtime supports `set-kind` (roadmap K1); until then every entity is read fresh from the
database on each call, which is always safe.

| Entity | Kind | Why |
|---|---|---|
| Genre, MediaType | `reference` | Changed only by a release of the catalog |
| Employee | `external` | Changed by the HR system, never by agents |
| Customer, Invoice, Artist, Album, Track, Playlist, PlaylistTrack | `writable` | Agents change them through this server |

Chinook is one store, so nothing is multitenant.

## Agentic scenarios

[SCENARIOS.md](SCENARIOS.md) walks through seven tasks an agent would do for the store, each with the user's
prompt, the tools called in order, the result and what it shows: curating a playlist from the best-selling
artists, two editors changing the same playlist (`CONFLICT`, refresh, decide with the user), a customer buying
the rest of an album, a customer charged twice, and a sales manager's review of the support team run on the base
server. With history turned on, two more ask when a price changed and what an album looked like before it.

## The SQLite tutorial, lesson by lesson

The [SQLite Tutorial](https://www.sqlitetutorial.net/) teaches SQL with Chinook. An MCP server deliberately does not
accept SQL, so this is how each lesson's question is asked here, and where it cannot be. "query_entities" means
the built-in tool with a filter, `select`, `orderBy` and paging.

| Lesson | Here |
|---|---|
| [SELECT](https://www.sqlitetutorial.net/sqlite-select/) | `query_entities` with `select: ["id","name","composer","unitPrice"]` on `Track` |
| [ORDER BY](https://www.sqlitetutorial.net/sqlite-order-by/) | `orderBy` in `query_entities`, reports and queries |
| [SELECT DISTINCT](https://www.sqlitetutorial.net/sqlite-distinct/) | A report with `groupBy` and no aggregates; not ad hoc |
| [Column and table aliases](https://www.sqlitetutorial.net/sqlite-tutorial/sqlite-column-aliases-and-table-aliases/) | `as` in report columns; mapped attribute names replace column names everywhere |
| [WHERE](https://www.sqlitetutorial.net/sqlite-where/), [AND](https://www.sqlitetutorial.net/sqlite-and-operator/), [OR](https://www.sqlitetutorial.net/sqlite-or-operator/) | The filter grammar: `and`, `or`, `not` over `eq`, `ne`, `lt`, `le`, `gt`, `ge` |
| [LIMIT](https://www.sqlitetutorial.net/sqlite-limit/) | `pageSize` and the returned `nextCursor`, capped by `limits.maxPageSize` |
| [BETWEEN](https://www.sqlitetutorial.net/sqlite-between/) | `between`, or `ge` and `lt` as in the sales reports' date ranges |
| [IN](https://www.sqlitetutorial.net/sqlite-in/) | `in` and `notIn` with a list of values (not a subquery) |
| [LIKE](https://www.sqlitetutorial.net/sqlite-like/) | `like`, as in `query_album_tracks` (`"Led%"`) |
| [GLOB](https://www.sqlitetutorial.net/sqlite-glob/) | Not covered: SQLite-specific; use `like` |
| [IS NULL](https://www.sqlitetutorial.net/sqlite-is-null/) | `isNull` and `isNotNull`, e.g. tracks with no composer |
| [JOIN](https://www.sqlitetutorial.net/sqlite-join/), [INNER JOIN](https://www.sqlitetutorial.net/sqlite-inner-join/) | Paths through relationships: `album.artist.name` in a filter, `select`, report or query `graph` |
| [LEFT JOIN](https://www.sqlitetutorial.net/sqlite-left-join/) | Relationships in a `graph` or `select` keep rows with no match (`genre: null`); `joins: { path: outer }` in a report |
| [RIGHT JOIN](https://www.sqlitetutorial.net/sqlite-right-join/), [FULL OUTER JOIN](https://www.sqlitetutorial.net/sqlite-full-outer-join/) | Not covered: start from the other entity instead |
| [CROSS JOIN](https://www.sqlitetutorial.net/sqlite-cross-join/) | Not covered: no relationship to follow, by design |
| [SELF JOIN](https://www.sqlitetutorial.net/sqlite-self-join/) | `Employee.reportsTo` and `directReports`: `query_org_chart` |
| [GROUP BY](https://www.sqlitetutorial.net/sqlite-group-by/) | Named reports: `report_album_summary` is the lesson's tracks per album, with sum, min/max/avg of length and size |
| [HAVING](https://www.sqlitetutorial.net/sqlite-having/) | Not yet: reports filter rows before grouping, not groups after it. "Albums with more than 15 tracks" is `report_album_summary` sorted by `trackCount`. |
| [UNION](https://www.sqlitetutorial.net/sqlite-union/), [EXCEPT](https://www.sqlitetutorial.net/sqlite-except/), [INTERSECT](https://www.sqlitetutorial.net/sqlite-intersect/) | Not covered: one entity per call; agents combine results themselves |
| [Subquery](https://www.sqlitetutorial.net/sqlite-subquery/) | Usually a path: "tracks of the album 'Let There Be Rock'" is a filter on `album.title`; "customers supported by employees in Canada" is a filter on `supportRep.country`. Subqueries in `FROM` or `SELECT` are not covered. |
| [Correlated subquery](https://www.sqlitetutorial.net/sqlite-subquery/), [EXISTS](https://www.sqlitetutorial.net/sqlite-exists/) | Mostly a report: "albums under 10 MB" is `report_album_summary` by `totalBytes`. No ad hoc EXISTS. |
| [CASE](https://www.sqlitetutorial.net/sqlite-case/) | Not covered: no computed columns |
| [INSERT](https://www.sqlitetutorial.net/sqlite-insert/) | `create_*` write operations: one named operation per scenario, never a free-form insert |
| [UPDATE](https://www.sqlitetutorial.net/sqlite-update/) | `update_*` operations: only the attributes listed, with the `version` read |
| [DELETE](https://www.sqlitetutorial.net/sqlite-delete/) | `delete_playlist`, `remove_playlist_track`; nothing else can be deleted |
| [REPLACE](https://www.sqlitetutorial.net/sqlite-replace-statement/), [UPSERT](https://www.sqlitetutorial.net/sqlite-upsert/) | Not covered, by design: a create of an existing key gets `ALREADY_EXISTS`, and an update needs the version read |
| [RETURNING](https://www.sqlitetutorial.net/sqlite-returning/) | Every write returns the row as written, with its generated id and new version |
| [Transaction](https://www.sqlitetutorial.net/sqlite-transaction/) | Each write call is one transaction, including an invoice with its lines; `call` without `--commit` rolls back |
| [Aggregate functions](https://www.sqlitetutorial.net/sqlite-avg/) (avg, count, max, min, sum) | `aggregate:` in named reports |

The lessons on creating and altering tables, views, indexes, triggers and full-text search are about the database
itself, not about reading or changing its data, so they have no counterpart here.

## What the sample adds to Chinook

Every change this sample makes to upstream Chinook 1.4.5 is listed here, and a test
(`ChinookSampleTest.readmeListsEveryChangeToStockChinook`) fails if a setup script changes the schema or the
accounts without a row below. [db/chinook-mcp-postgresql.sql](db/chinook-mcp-postgresql.sql) makes them on
PostgreSQL, as a DBA would before letting agents write; [h2/chinook-mcp-h2.sql](h2/chinook-mcp-h2.sql) makes the
same ones on the tests' H2 copy. The data rows are untouched, apart from the positions numbered below.

| Table | Change | Why |
|---|---|---|
| `artist`, `album`, `track`, `customer`, `playlist` | New column `version` (integer, not null, starts at 1) | Optimistic locking: every write checks and increments it |
| `playlist_track` | New column `added_at` (timestamp, empty for the shipped rows) | `add_playlist_track` records when a track was added |
| `playlist_track` | New column `position` (integer, not null): the shipped rows of each playlist numbered 0, 1, 2 ... in track id order | A playlist plays in order. Upstream has none, so track id order stands in for it |
| `artist`, `album`, `track`, `customer`, `invoice`, `invoice_line`, `playlist` | Key becomes a database-generated identity, starting after the highest shipped key | Creates get their ids from the database |
| (accounts) | `mcp_reader` (password `reader`): connect and `SELECT` only, read-only transactions | What `init`, `edit` and read-only servers use |
| (accounts) | `mcp_store` (password `store`): `SELECT` on all tables; `INSERT` on `artist`, `album`, `track`, `customer`, `invoice`, `invoice_line`, `playlist`, `playlist_track`; `UPDATE` on `artist`, `album`, `track`, `customer`, `playlist` and of `playlist_track.position` alone; `DELETE` on `playlist`, `playlist_track`; the identities' sequences | Exactly the changes the write operations make |

The passwords are the sample's: use your own for anything but a local try-out.

Two other scripts change the schema, each only when you ask for it:

- [db/history-postgresql.sql](db/history-postgresql.sql) turns history on: an `audit` schema owned by the
  database owner, with a `<table>_hist` table for each of the 8 tables agents change (same columns plus
  `row_start` and `row_end`), a first version of every shipped row, the `mcp_change` table, and grants that let
  `mcp_store` add to the trail but not alter it ([Turn on history](#turn-on-history)).
- [db/stock-accounts-postgresql.sql](db/stock-accounts-postgresql.sql), with `setup-postgresql.sh --stock`, leaves
  every table exactly as upstream ships it and only adds the `mcp_reader` and `mcp_support` accounts, for the
  [from-scratch walkthrough](from-scratch/README.md).

## Sources and licences

| What | Where | Licence | How it is used |
|---|---|---|---|
| Chinook database 1.4.5, by Luis Rocha | [lerocha/chinook-database](https://github.com/lerocha/chinook-database), [`Chinook_PostgreSql.sql` at v1.4.5](https://github.com/lerocha/chinook-database/blob/v1.4.5/ChinookDatabase/DataSources/Chinook_PostgreSql.sql) | [MIT](https://github.com/lerocha/chinook-database/blob/v1.4.5/LICENSE.md) | Downloaded at setup and checked by SHA-256; not copied into this repository |
| SQLite Tutorial | [sqlitetutorial.net](https://www.sqlitetutorial.net/), [sample database page and diagram](https://www.sqlitetutorial.net/sqlite-sample-database/) | Not stated | Linked for its lessons and diagram; nothing copied. The diagram above is drawn for this sample. |
| mcp-chinookdb-server, by Andrew Gordon | [andrewwgordon/mcp-chinookdb-server](https://github.com/andrewwgordon/mcp-chinookdb-server) | Not stated | Read as an example: it downloads Chinook when needed and exposes a free-form SQL tool. No code used. |
| PostgreSQL JDBC driver | [pgjdbc](https://jdbc.postgresql.org/) | [BSD-2-Clause](https://jdbc.postgresql.org/license/) | Downloaded by you (`mvn dependency:copy`); not bundled |
| H2 Database | [h2database.com](https://www.h2database.com/) | [MPL 2.0 or EPL 1.0](https://www.h2database.com/html/license.html) | The runtime's bundled driver; runs the tests' copy ([h2](h2)) |

The sample's own files (scripts, definitions, tests) are under this repository's licence, EPL-2.0 OR BSD-3-Clause,
and carry its header, apart from `chinook-generated`, which is `init` output.
Chinook's copyright and licence notice is in [db/NOTICE.md](db/NOTICE.md).
