# Chinook from scratch: generate a server with the skill

This walkthrough generates an [Persidom MCP](../../../README.md) server for a database it has never seen: stock
[Chinook](https://github.com/lerocha/chinook-database), exactly as upstream ships it, in PostgreSQL. Claude Code
and the [configure-server-from-schema](../../../skills/configure-server-from-schema/SKILL.md) skill do the work
with you, from an empty folder to Claude answering questions about the store. It is written as a demo script: what
to say, what Claude runs, and what to point out. Allow about 20 minutes, or 30 with the optional write step.

Claude Code is the agent this script was written and rehearsed with. The skill is a plain
[Agent Skills](https://agentskills.io) `SKILL.md` that only runs shell commands, so another coding agent that supports
Agent Skills can run the same acts ([where each agent finds the skill](../../../docs/building-a-definition.md#use-the-skill));
its wording will differ, and that has not been rehearsed yet. The finished server works with any MCP client.

The [music store](../README.md) in the folder above is the finished, hand-tuned result on a Chinook that a DBA has
prepared for writes. This walkthrough starts earlier, from the unmodified database, which is where a real data
owner starts. Persidom MCP is an incubator project, independent and not an official Eclipse Foundation or
EclipseLink project, so commands and formats can still change.

![You talk to your coding agent (here Claude Code); the skill drives the Persidom MCP runtime against your database; the result is a server definition that the same runtime serves to agents](../../../docs/media/skill-flow.png)

The same conversation, at a high level (3:49):

https://github.com/user-attachments/assets/6c63fc26-521a-4503-87ec-b8636354c66b

| File | What it is |
|---|---|
| [../db/setup-postgresql.sh](../db/setup-postgresql.sh) `--stock` | Loads Chinook 1.4.5 unchanged, plus two accounts from [../db/stock-accounts-postgresql.sql](../db/stock-accounts-postgresql.sql) |
| [rehearse.sh](rehearse.sh) | Runs every command of the demo in order, without Claude, to check your machine and see each output |
| [files](files) | The write operation the skill writes with you in act 8, for the rehearsal (the act 6 queries are `edit add-query` commands in `rehearse.sh`) |

## Before the demo

Do this once, an hour before, in one terminal (bash or zsh), from the root of a clone of this repository.

**1. Java 21, Maven, PostgreSQL and `psql`.** On a Mac: `brew install openjdk@21 maven postgresql@16`, then
`brew services start postgresql@16` and put `$(brew --prefix postgresql@16)/bin` on your `PATH`. Or run PostgreSQL
in Docker (`docker run -d --name chinook-db -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:17`, then
`export PGUSER=postgres PGPASSWORD=postgres`) and install `psql` with `brew install libpq`.

**2. Build the runtime and fetch the PostgreSQL driver**, which the runtime does not bundle:

```sh
mvn -q package -DskipTests
mvn -q dependency:copy -Dartifact=org.postgresql:postgresql:42.7.4 -DoutputDirectory=target/chinook/drivers
```

**3. Load stock Chinook**, about five seconds. It replaces any `chinook` database on the server, including the music
store's; run `setup-postgresql.sh` without `--stock` afterwards to get that back.

```sh
PGHOST=localhost sh samples/chinook/db/setup-postgresql.sh --stock
```

The database is Chinook as published: 11 tables, no optimistic lock versions, no generated keys. The script adds
only two accounts, as a DBA would for a data owner:

| Account | Password | May |
|---|---|---|
| `mcp_reader` | `reader` | Read every table, in read-only transactions. The skill designs with it, and the server runs as it. |
| `mcp_support` | `support` | Read every table, and update only a customer's `email`, `phone` and `company` (column grants). Only for act 8. |

**4. Rehearse.** This runs every command the skill will run, prints each output, and leaves the result in
`target/chinook/from-scratch/support-desk`:

```sh
sh samples/chinook/from-scratch/rehearse.sh --with-writes
```

It ends with `== Done`. Then delete the rehearsal so the demo starts empty: `rm -rf target/chinook/from-scratch`.

**5. Open Claude Code in the clone**, with the reader's password in the environment. The clone's `.claude/skills/`
links the skill, so there is nothing to install:

```sh
export CHINOOK_DB_PASSWORD=reader
claude
```

## The demo

Each act lists what you say, what the skill runs, and what to point out. Claude's wording varies from run to run;
the commands and their output do not. If Claude skips ahead, ask it to go one step at a time, which is what the
skill asks of it anyway.

### Act 1. Connect

**Say:** "Use the configure-server-from-schema skill to build a Persidom MCP server for the Chinook music store
in PostgreSQL. It's at `jdbc:postgresql://localhost:5432/chinook`, the account is `mcp_reader`, the password is in
`CHINOOK_DB_PASSWORD`, and the driver is in `target/chinook/drivers`. Put the definition in
`target/chinook/from-scratch/support-desk`."

**Point out:**

- Claude never sees the password. It passes the variable's name, `--password-env CHINOOK_DB_PASSWORD`, and the
  definition stores `${env:CHINOOK_DB_PASSWORD}`.
- The account is read-only. The server can read whatever the account can, so the account is the first line of
  defence, and the server's model is the second.
- Only the H2 driver ships in the runtime. The PostgreSQL driver comes from `--drivers`, once.

### Act 2. Choose the tables

The skill asks what the server is for. **Say:** "A support desk assistant: who our customers are, what they bought,
and what sells."

It proposes seed tables rather than the whole database. Agree to start from the sales lines and follow their
foreign keys three steps out. That pulls in invoices, customers, their support agents, tracks, albums, artists,
genres and media types, and leaves out the playlists, which a support desk doesn't need.

**Point out:** large databases are never scanned wholesale. A selection names tables or patterns, and `init` reads
only their metadata.

### Act 3. Generate

The skill runs:

```sh
java -jar target/persidom-mcp-server-0.1.0-SNAPSHOT.jar init \
  --url jdbc:postgresql://localhost:5432/chinook --user mcp_reader --password-env CHINOOK_DB_PASSWORD \
  --drivers target/chinook/drivers --name chinook --table invoice_line --follow-fks 3 \
  --out target/chinook/from-scratch/support-desk
```

```
Wrote .../target/chinook/from-scratch/support-desk
  entities: Album, Artist, Customer, Employee, Genre, Invoice, InvoiceLine, MediaType, Track
  relationships: 18
  tools: 4
  drivers: postgresql-42.7.4.jar copied to drivers/, so later commands need no --drivers
```

Then it summarizes the generated `README.md` and runs one call so you see what an agent gets:

```sh
java -jar target/persidom-mcp-server-0.1.0-SNAPSHOT.jar call --definition target/chinook/from-scratch/support-desk \
  query_entities '{"entity":"Invoice","pageSize":1}'
```

```json
{ "entity" : "Invoice",
  "items" : [ { "invoiceId" : 1, "billingAddress" : "Theodor-Heuss-Straße 34", "billingCity" : "Stuttgart",
                "billingCountry" : "Germany", "invoiceDate" : "2021-01-01T00:00:00", "total" : "1.98",
                "customer" : { "customerId" : 2 } } ],
  "nextCursor" : "bzox" }
```

**Point out:**

- `init` started the server against the database before it reported success, so the definition works from the first
  minute. It is a folder of reviewable files: a descriptor, the EclipseLink mapping, and a README. There is no code.
- Names are already agent-friendly: `invoice_line` became `InvoiceLine`, `support_rep_id` became `supportRep`, and
  `reports_to` became `reportsTo`.
- Amounts come back as strings (`"1.98"`) and timestamps as ISO-8601, by a fixed contract, so no digits are lost.
- The README notes that `init` found no optimistic lock versions, so the server is read-only.

### Act 4. Simplify the model

The skill walks through the entities and proposes changes one at a time. Accept these, or let Claude propose its
own:

| Change | Command |
|---|---|
| An invoice's lines are `lines` | `rename-attribute Invoice invoiceLines lines` |
| A support agent's customers (at most 21) and a manager's team (at most 3) are small and worth showing with the employee. `init` mapped them one way only, and leaves out a genre's 1,297 tracks and a track's every sale | `relationships --definition <dir> Customer Employee`, then `add-inverse Customer supportRep`, `add-inverse Employee reportsTo directReports` |
| Fax numbers and birth dates are not a support desk's business | `remove-attribute Customer fax`, `remove-attribute Employee fax birthDate` |
| Meaning the names don't carry | `describe Customer.supportRep "The employee who supports this customer"`, `describe Track.milliseconds "Length of the track in milliseconds"`, and a few more |

**Point out:** every `edit` validates the whole definition against the database and restores every file if the
change breaks anything. Claude never edits the mapping XML as text. Descriptions flow into the tool descriptions and
JSON Schema, which is how agents learn what the data means.

### Act 5. Entity kinds and tenancy

For each entity the skill asks who changes its rows. **Say:** genres and media types only change with a release;
everything else is changed by the store's own applications, and agents only read it.

```sh
edit set-kind Genre,MediaType reference
edit set-kind Artist,Album,Track,Customer,Employee,Invoice,InvoiceLine external
```

If Claude offers to cache employees as `reference` too, say yes once to see the refusal:

```
Edit not applied: Employee is a reference entity, so it is cached, but it refers to entities that are not:
customers (Customer, external). ...
```

A cached entity must not lead to data that changes. Keep employees `external`.

When the skill asks whether the database serves several tenants, **say no**: Chinook is one store.

**Point out:** `reference` entities sit in a shared cache, `external` ones are read from the database on every call,
and when in doubt `external` is always correct.

### Act 6. Named queries and reports

**Say:** "Support needs a customer's purchases with the tracks and albums, and managers want sales by genre and by
country for a period."

The skill adds three JPQL named queries to the entities' mapping files with `edit add-query`, each validated
against the database as it goes in: `Invoice.customerPurchases` (the tool `query_customer_purchases`),
`InvoiceLine.salesByGenre` (`report_sales_by_genre`) and `Invoice.salesByCountry` (`report_sales_by_country`).
The commands are in step 4 of [rehearse.sh](rehearse.sh). The first one:

```sh
edit add-query Invoice customerPurchases \
  "SELECT i FROM Invoice i WHERE i.customer.lastName = :lastName ORDER BY i.invoiceDate DESC" \
  --hint "mcp.title=A customer's purchases" \
  --graph "invoiceDate, total, customer.firstName, customer.lastName, lines.quantity, lines.track.name, lines.track.album.title"
```

A query that selects an entity becomes a `query_` tool; one that selects values (`SELECT l.track.genre.name AS
genre, SUM(l.quantity) AS copiesSold ...`) becomes a `report_` tool whose columns are the `AS` names. Then it calls
them:

```sh
call report_sales_by_genre '{"fromDate":"2025-01-01T00:00:00","toDate":"2026-01-01T00:00:00","pageSize":3}'
```

```json
"rows" : [ { "genre" : "Rock", "copiesSold" : 176, "revenue" : "174.24" },
           { "genre" : "Latin", "copiesSold" : 80, "revenue" : "79.20" },
           { "genre" : "Alternative & Punk", "copiesSold" : 56, "revenue" : "55.44" } ]
```

**Point out:**

- Parameter types come from the JPQL: Chinook keeps dates in `timestamp` columns, so `:fromDate` is a timestamp
  (`2025-01-01T00:00:00`) because it is compared with `invoiceDate`.
- A query's entity graph (`--graph`, saved as a `<named-entity-graph>` beside the query) is both the JSON shape and
  the load plan: `--validate` shows `query_customer_purchases (Invoice.customerPurchases; batch: customer, lines, lines.track,
  lines.track.album)`, one statement per level for a whole page, never one per row.
- A report is one SQL statement that returns rows. Agents never write SQL, and the server never runs any it didn't
  generate from the model.

### Act 7. Connect Claude and ask

The skill runs `--validate` and lists the server: nine entities, read-only, seven tools. Add the server to Claude
Code, from the clone, in a second terminal:

```sh
JAR=$(ls target/persidom-mcp-server-*.jar | grep -v original)
claude mcp add chinook-support -e CHINOOK_DB_PASSWORD=reader -- java -jar "$PWD/$JAR" \
  --definition "$PWD/target/chinook/from-scratch/support-desk"
```

For Claude Desktop, give full paths, as in the music store's [Run it](../README.md#run-it), with
`target/chinook/from-scratch/support-desk` as the definition and no `--drivers`: the definition carries its driver.

Start a new Claude session and ask:

- "Which genres sold best in 2025?" (`report_sales_by_genre`)
- "What did Roberto Almeida buy most recently?" (`query_customer_purchases`: four tracks from *A-Sides* and two from
  *Rotten Apples*, on 5 October 2025)
- "Who looks after the customers in Germany, and who is their manager?" (`query_entities` and `find_entity` through
  `supportRep` and `reportsTo`)
- "Which country brought in the most money in 2024?" (`report_sales_by_country`)

**Point out:** each call is one JSON line on the server's stderr, the audit log, with the caller, tool, outcome and
time.

### Act 8 (optional). Let agents fix a customer's contact details

**Say:** "Support agents should be able to correct a customer's email, phone or company."

Stock Chinook has no version column, so the skill finds no lock. It explains the choice: ask the DBA for an integer
version column, or use **changed-attributes locking**, where the agent sends back the values it read and the change
is refused if someone changed those fields since. Choose changed attributes:

```sh
edit lock-changed Customer
edit set-kind Customer writable
```

The skill writes [model/Customer.contact_write.yaml](files/Customer.contact_write.yaml), next to `Customer.xml`, and adds
`tools.writes: { Customer: [update] }` to the descriptor. `--validate` now shows
`Customer [update] (lock: changed attributes)`. The previews are dry runs, rolled back:

```sh
call update_customer_contact '{"id":2,"expected":{"email":"leonekohler@surfeu.de"},"email":"leone.kohler@example.de"}'
# PERMISSION_DENIED: the server's database account is read-only
```

That is the point to make: the server design allows the write, but the account doesn't. Writes need an account with
exactly these grants, `mcp_support`. The descriptor reads the user from `CHINOOK_DB_USER`:

```sh
export CHINOOK_DB_USER=mcp_support CHINOOK_DB_PASSWORD=support
call update_customer_contact '{"id":2,"expected":{"email":"leonekohler@surfeu.de"},"email":"leone.kohler@example.de"}'
# "dryRun" : true, with the new email
call update_customer_contact '{"id":2,"expected":{"email":"old@example.de"},"email":"leone.kohler@example.de"}'
# CONFLICT, with the find_entity call to make before deciding, with the user, whether the change still applies
```

To let Claude make the change for real, re-add the server with those two variables. Claude asks before every write,
because write tools are marked destructive.

The skill then recommends change history. Decline it for this demo: stock Chinook has no audit schema, and the
music store's [Turn on history](../README.md#turn-on-history) shows that step on its own.

### Wrap up

`--validate` is the summary to end on. The definition is a folder you can commit to git: it holds no password, and
the driver in `drivers/` is a convenience (this repository's `.gitignore` leaves JARs out).

## Reset

```sh
rm -rf target/chinook/from-scratch
claude mcp remove chinook-support
PGHOST=localhost sh samples/chinook/db/setup-postgresql.sh --stock    # only if act 8 committed a change
```

## Sources and licences

| Material | Licence | How it is used |
|---|---|---|
| [Chinook database](https://github.com/lerocha/chinook-database) 1.4.5 by Luis Rocha | MIT | Downloaded by `setup-postgresql.sh`, checked by SHA-256, never committed ([../db/NOTICE.md](../db/NOTICE.md)) |
| [PostgreSQL JDBC driver](https://jdbc.postgresql.org/) | BSD-2-Clause | Fetched from Maven Central by you; `init` copies it into the definition |
