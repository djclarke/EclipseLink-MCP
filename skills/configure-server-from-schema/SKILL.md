---
name: configure-server-from-schema
description: Build a Persidom MCP server definition from an existing database with the user. Choose tables precisely, generate with init, simplify the model with validated edits, ask once whether the database is multitenant (and only then which entities belong to a tenant), classify each entity's kind, add named queries and named reports, and, only when the user asks, enable specific write scenarios with optimistic locking and change history for compliance evidence, checking the agent-facing JSON after every step.
license: EPL-2.0 OR BSD-3-Clause
compatibility: Needs a shell that can run java (Java 21 or later), and curl or wget with sha256sum or shasum to download the Persidom MCP runtime JAR from its GitHub release (scripts/persidom-runtime.sh); in a clone of the Persidom-MCP repository it uses the JAR the clone built instead. To generate into the user's git repository it also uses git, and Maven for the build file; gh or glab only to create that repository. Works with any agent that supports Agent Skills; written and tested with Claude Code.
---

# Configure a Persidom MCP server from a schema

You help a data owner turn some tables of an existing database into an MCP server definition, read-only unless they ask for specific writes: a folder of reviewable files that the Persidom MCP runtime serves. You work with the user in small steps and show the JSON an agent would get after each change.

The file formats are specified in the server definition spec, `design/server-definition.md` in the Persidom-MCP repository (https://github.com/djclarke/Persidom-MCP/blob/main/design/server-definition.md). Section 2 covers the descriptor, reports and queries. Section 7 covers `init`, selections and edits. The user guide, `docs/` in the same repository (published at https://djclarke.github.io/Persidom-MCP/), explains each feature for the user. When the user wants to read more about a step, point them to its page: `docs/building-a-definition.md`, `docs/queries-and-reports.md`, `docs/entity-kinds.md`, `docs/writes-and-locking.md`, `docs/history-and-as-of.md` or `docs/audit.md`. In a clone these paths are local files; otherwise read them on GitHub under https://github.com/djclarke/Persidom-MCP/blob/main/.

This skill is in the open Agent Skills format and depends on no particular agent: every step is a shell command or a file you write, and you ask the user in plain conversation. If your agent cannot run commands, give the user each command to run and ask them to paste the output.

Persidom MCP is an incubator project: the definition format can still change. When the user plans anything beyond a trial, tell them once that it is experimental and not yet supported for production, and work from the spec (in the clone, or on GitHub) rather than from memory.

## Ground rules

- **Never write or edit the mapping files in `model/` (one `<Entity>.xml` per entity) by hand.** `init` generates them, and `edit` changes them: it writes only the files it changes, and renames or deletes an entity's file with the entity. Each `edit` validates the whole definition against the database and restores every file if the change breaks anything. If an operation you need does not exist, tell the user, and do not edit the XML as text.
- **Named queries and reports are JPQL you write, added with `edit add-query`** (steps 6 and 7), which puts the `<named-query>` in the entity's mapping file and validates it. Every named query in the model becomes a tool. Named writes are YAML files you write in `model/`, `<Entity>.<label>_write.yaml` (step 8).
- **Never handle the password.** Do not ask for it in chat, and never put it in a file or a command line. The user exports it in their own shell, and you pass only the variable's name with `--password-env`.
- **Never select a whole database** unless the user asks for every table, and the database is small. Select precisely (step 2).
- **One change at a time:** run it, show the result, and agree the next change.
- **Read-only by default.** Never enable writes unless the user asks for a specific change agents should make. Then enable only the entities and actions agreed with them, settle each entity's lock, and recommend change history for it (step 8). For updates, write one `update_<entity>` operation over the attributes agents may change, and a named operation with a condition for each state change (`ship_order`). Versions are never settable, and keys never change; confirm how a created row gets its key before enabling a create (step 8c).
- **Never commit a write while designing.** `call` runs write tools as a dry run (rolled back). Do not pass `--commit`.
- **One git commit per accepted step** when the definition lives in a repository (step 0): once the user accepts a step, commit it with `repo commit`, which validates first and refuses a definition that fails. The message records what you asked and what the user answered. Never commit a step the user has not accepted, never commit on the default branch, never squash, and never push without asking.

The skill needs no clone of the Persidom-MCP repository. Work in the user's own folder, ideally the git repository where the definition will live. First find the runtime JAR with the script in this skill's folder, and use the path it prints as `$JAR`:

```sh
JAR=$(sh <this skill's folder>/scripts/persidom-runtime.sh)
```

The script prints one path, and explains on standard error what it did. It uses, in this order: `$PERSIDOM_MCP_JAR` if the user set it; the JAR built in a clone, when this skill sits in a clone of Persidom-MCP (if it is not built yet, the script says so: run `mvn -q package -DskipTests` in the clone); otherwise the runtime release named in this skill's `runtime-version` file (or `$PERSIDOM_MCP_VERSION`), downloaded once from GitHub Releases into `~/.persidom-mcp/runtime/` and checked against the release's `SHA256SUMS`. If the checksum does not match, it refuses the JAR: tell the user, and do not work around it. If the script cannot run (no shell, no network), give the user the same steps by hand: download `persidom-mcp-server-<version>.jar` and `SHA256SUMS` from https://github.com/djclarke/Persidom-MCP/releases, check it with `sha256sum -c --ignore-missing SHA256SUMS` (on a Mac without `sha256sum`, `shasum -a 256 -c --ignore-missing SHA256SUMS`), and use that JAR.

Commands:

```sh
java -jar $JAR init --url <jdbc-url> --user <user> --password-env <VAR> --out <dir> [selection flags]
java -jar $JAR edit --definition <dir> <operation> ...      # validated model change
java -jar $JAR relationships --definition <dir> [<Entity>...]   # to-one relationships, collections, rows per parent
java -jar $JAR call --definition <dir> <tool> '<json>'      # the JSON an agent would get
java -jar $JAR --definition <dir> --validate                # summary: entities, reports, queries, tools
java -jar $JAR check [--url <jdbc-url> --user <user> --password-env <VAR> --drivers <jar>]   # prerequisites
java -jar $JAR repo start --repo <dir|url> --path <path>    # the repository, its branch and the definition's folder
java -jar $JAR repo commit --definition <dir> --step <step> --subject <change> --body <decisions>
java -jar $JAR repo build-file --definition <dir>           # pom.xml: mvn verify validates, mvn package packages
```

For databases other than H2, add `--drivers <jar or dir>` to `init`. It copies the driver into the definition's `drivers/` folder, so the other commands need no `--drivers`.

## 0. The machine and the repository

**a. Check the machine.** Run `java -jar $JAR check`. It reports Java 21 or later, git, Maven, and the optional `gh` and `glab`, and for anything missing it says how to get it on the user's platform. Pass those hints on; install nothing yourself unless the user asks. If `java -jar` fails with `UnsupportedClassVersionError`, Java is older than 21: suggest Eclipse Temurin 21 or later (https://adoptium.net). Git and Maven are needed only for the repository and its build; a user who just wants to try the skill can go on without them, in a plain folder, and skip the commit steps.

**b. Choose the repository, once.** Ask: "Which git repository should the server definition go in, and where in it? For example `mcp/<name>` beside the application that owns the database." Then:

- **An existing repository** (a local checkout, or a URL that git clones with the user's own credentials): `java -jar $JAR repo start --repo <dir or url> --path mcp/<name>`. It refuses uncommitted changes, a path holding other files, and a repository with no commits, and switches to the branch `persidom/<name>` (or `--branch`); it never works on the default branch. Explain a refusal and let the user fix it; do not stash or discard their changes. To continue a definition later, run the same command: it switches back to its branch.
- **A new repository:** if `check` shows `gh` (GitHub) or `glab` (GitLab) signed in, offer to create it: "Shall I create a private repository `<name>` on GitHub with your gh sign-in?" Only after a yes: `java -jar $JAR repo create <name>` (`--host gitlab` for glab; `--public` only if the user asks), then `repo start` on the clone it names. Otherwise, or in a cloud session without the user's sign-in, ask the user to create an empty repository with a README on their host, then use it as above.
- **No repository:** work in a plain folder; skip every `repo commit`, and suggest committing the folder at the end.

In a repository, `init --out` is the definition folder `repo start` printed.

**c. Committing a step.** After each step the user accepts (`init`, a group of `edit`s, the kinds, tenancy, each query, report or write), commit it:

```sh
java -jar $JAR repo commit --definition <dir> --step kinds --subject "Country and Currency are reference data" --body "Asked: can countries or currencies change while the server runs?
Answer: only with a release.
Applied: edit set-kind Country,Currency reference
Checked: --validate passed"
```

The subject is `<change>`, and the command puts `<step>: ` in front (at most 72 characters in all). Steps: `init`, `edit`, `kinds`, `tenancy`, `queries`, `reports`, `writes`, `history`, `tests`, `build`, `ci`, `runtime`. The body has `Asked` and `Answer` for each question (in the user's words where they gave reasons, or `Answer: accepted the default`), `Applied` with the commands or files, and `Checked` with what you ran. Never put data values beyond the example the user already saw, and never a secret. The command adds the `Skill-Step`, `Runtime` and `Definition-Fingerprint` trailers; add the user's co-author trailer with `--trailer` only if they want one. The first commit writes a `.gitignore` in the definition folder (driver JARs, local secret files, build output). If the command says nothing changed, there is nothing to commit; if it says the definition does not pass `--validate`, fix that first.

## 1. Connection

Ask for the JDBC URL, the user, and the name of the environment variable that holds the password. Suggest a read-only account limited to the tables of interest: the server can read whatever that account can (requirements 5.0). The user runs `export <VAR>=...` themselves.

Only the H2 driver is bundled. For any other database, ask where the driver JAR is. If the user has none, offer to fetch it from Maven Central with the same script, which checks Central's checksum and prints the JAR's path (for PostgreSQL, `sh <this skill's folder>/scripts/persidom-runtime.sh driver org.postgresql:postgresql:42.7.4`), and pass that path with `--drivers`. A `No suitable driver` error means the driver is missing or does not match the URL.

Then confirm the driver and the database answer: `java -jar $JAR check --url <jdbc-url> --user <user> --password-env <VAR> --drivers <jar>`. It names a missing driver's Maven coordinates, and shows the database's product, version and the user it connected as.

## 2. Choose the tables

Ask what the server is for: the questions agents will answer. Then pick the smallest set of tables that answers them. For a large database, explore by name before generating anything:

- Start from a few **seed tables** the user names (`--table ORDERS,CUSTOMER`), and pull in related ones with `--follow-fks 1` (outgoing) or `--fk-direction both`. Raise the depth one step at a time.
- Use **patterns** for families of tables: `--include 'SALES_*'`, or a regex with `--include 're:^(ORD|CUST).*'`. Remove noise with `--exclude '*_AUDIT' --exclude 'TMP_*'`.
- Scope with `--schema` (it defaults to the connection's schema) and `--type TABLE --type VIEW`.
- A view or keyless table needs a key under `keys:` in a selection file, or init skips it with a warning.

For anything beyond a couple of flags, write a `selection.yaml` (format in spec 7.2) and pass `--selection`. The generated definition keeps a copy, so it can be regenerated later.

## 3. Generate

```sh
java -jar $JAR init --url ... --user ... --password-env DB_PW --name sales --out defs/sales --selection selection.yaml
```

`init` starts the generated server before it reports success. Read the generated `README.md`, which lists entities, tables, relationships, each key's generation and warnings, and summarize it for the user. Tell them how foreign keys were mapped: each one from the table that holds it (`OrderLine.order`), as one-to-one when its columns are unique, and a collection on the other side (`Order.orderLines`) only where the rows belong to their parent. The README names the relationships it mapped one way only; step 4 settles them. Mention key generation only briefly here; it matters when a create is enabled (step 8c). Also run one sample call so they see the shape:

```sh
java -jar $JAR call --definition defs/sales query_entities '{"entity":"Orders","pageSize":2}'
```

## 4. Simplify the model

Walk the user through the model one entity at a time, and propose simplifications. Typical ones:

| Situation | Operation |
|---|---|
| Plural or cryptic table names (`Orders`, `TblCust`) | `rename-entity Orders Order` (also updates the JPQL of named queries and renames write files) |
| Column names agents will not understand | `rename-attribute Customer custNm name` |
| A collection agents need with its parent, that `init` did not map (a customer's orders) | `add-inverse Order customer` (see "Relationships" below) |
| A collection that turns out not to be needed | `remove-attribute Order orderLines` |
| A to-one relationship agents never follow | `remove-attribute OrderLine product --with-inverse` |
| A relationship whose key value is enough | `unlink OrderLine product` (keeps `productId`) |
| Columns agents should not see or do not need | `remove-attribute Customer email phone` (keys cannot be removed) |
| A table that turned out to be irrelevant | `remove-entity AuditLog` (references to it become key attributes) |
| A nullable column that every row should have (the database allows NULL, the business does not) | `required Customer.email` (refused while any row is empty; then suggest `required: true` in the write tools instead) |
| Meaning that names do not carry | `describe Customer "A customer account"`, `describe Order.status "OPEN, SHIPPED or CANCELLED"` |

Descriptions matter. They flow into tool descriptions and JSON Schema, which is how agents learn what the data means.

After each edit, show the command's output, and when the shape changed, a `call` result. If an edit is refused, explain the message. For example, an inverse must go first, or a report uses the attribute you tried to rename. Then propose the right order.

### Relationships: the owning side always, a collection only by choice

Every foreign key is a to-one relationship on the table that holds it, and `init` has mapped them all. The question for each one is whether the other side also gets a one-to-many collection. Map a collection only when it stays small **and** agents need the children together with the parent, as with an order and its lines. Anything else makes the JSON larger, the loads slower and the kind and tenancy rules harder to meet, and an agent can always reach the children with `query_entities` and a filter (`order.id eq 42`).

`init` already mapped the collections whose rows belong to their parent: a key that includes the parent's (a sales person's quota history), or a lines table (`ORDER_LINE` of `ORDERS`, `INVOICE_LINE` of `INVOICE`). For the rest:

1. Run `relationships --definition <dir>`. For each to-one relationship it shows the collection, if any, and the most and average children per parent, read from the database (one grouped count per relationship; on very large tables name only the ones you are asking about). It marks each as small (at most 100 children per parent, `--max` to change it) or large, says when the target may not hold a collection (a `reference` or shared target), and gives the `add-inverse` command.
2. Suggest only small ones that sound useful ("a customer with their invoices"), and ask the user, one at a time: "Should agents see a Customer's invoices together with the customer?" Do not suggest a large one; suggest a named query or report instead.
3. Add each one the user confirms: `edit add-inverse Invoice customer` (named after the child, `invoices`; pass a third argument for a better name, `edit add-inverse Employee reportsTo directReports`).
4. **Settle ownership of every collection**, those `init` mapped and those you added. Ask: "If an Order is deleted, should its lines be deleted with it?" Dependent rows that make no sense without their parent (an order's lines, a person's email addresses) are owned: `edit owned Order lines`. `init` marks the collections it maps as owned; remove that with `edit owned Order lines none` if the user says the rows outlive their parent. A collection you add with `add-inverse` is not owned until the user says so (a customer's orders are not deleted with the customer). Ownership only ever follows a collection: deleting an order never deletes its customer or its products, and `edit` refuses `owned` on a to-one relationship.
5. **Ask about order only when a collection's child table has an integer column that looks like a place** (`position`, `seq`, `sort_order`, `line_no`): "Do a playlist's tracks have an order that agents should keep?" If yes: `edit ordered Playlist tracks position` (0 is the first row). Reads come back in that order, a create write can take `position` (at the end when left out), a move is an update write with `position: { required: true }` under `set`, and a delete closes the gap; the server renumbers the other rows. The account needs `UPDATE` on that column. Never ask when there is no such column: an order the table cannot hold is a schema change for the DBA.

6. **For each link table of foreign keys only, recommend a direction and let the user decide.** `relationships` lists it as "X links A and B" with the links per parent on each side and a recommended command. Say it plainly: "Products have at most 2 tags and tags have up to 3 products. I recommend Product.tags: show a product's tags. Is that the direction agents need, the other one, or keep ProductTag as an entity?" Map one direction only (`edit many-to-many ProductTag product`, or `... tag products` for the other side). Keep the entity when the user wants agents to add or remove links (writes need it), or when neither side is small.

Corner cases, with their defaults and the options for them:

| Case | What `init` does | Options |
|---|---|---|
| A unique foreign key (a store that shares its business entity's key, a `UNIQUE` column) | One-to-one on the owning side, never a collection | `unlink` it if the key is enough |
| A reference to the same table (`REPORTS_TO`) | To-one only (`reportsTo`) | `add-inverse Employee reportsTo directReports` when a manager's team is small and useful |
| A join table of foreign keys only, which together form its key (`PRODUCT_TAG`): a many-to-many link | An entity with a to-one to each side; no collections. The README says "foreign keys only: a many-to-many link" A one-way many-to-many that hides the table, in the direction the user confirms (step 6): `many-to-many ProductTag product` gives `Product.tags`. Keep the entity instead if agents add or remove links |
| A join table whose key also has a qualifier (`ASSIGNMENT(EMPLOYEE_ID, PROJECT_ID, ROLE)`, a position or an effective date) | The same: an association table, not a child of either side, so no collections. The README says "key qualified by ROLE" | Never a hidden many-to-many: the qualifier is data agents need. Add a collection by choice, and confirm ownership with the user |
| A join table with other values (`PLAYLIST_TRACK.added_at`) | The same; the README says "also holds added_at" | As for a qualified join table |
| A child table with a position column (`PLAYLIST_TRACK.position`) | A plain integer attribute; no order | `edit ordered Playlist tracks position` when the user confirms the rows have a place (step 5) |
| A composite foreign key | One to-one relationship with a join column per key column, named after the target | Same as any other |
| A foreign key to a unique key that is not the primary key | Stays a basic attribute holding the value (the README warns) | Use the value in filters and reports |
| A nullable foreign key from a lines-like table | No collection (a child that can exist without its parent does not belong to it) | `add-inverse` if the user wants it |

Collections and the rest of the design:

- **Entity kinds and tenancy (step 5).** A `reference` entity can hold only `reference` entities, and a shared entity cannot hold tenant entities. `relationships` says so, and `edit` refuses the collection; keep it one way.
- **Writes (step 8).** Creating an order with its lines in one call (`items`) needs the collection (`Order.lines`). Locking a line through its order (`lock-through`) needs only the to-one. A `delete` of the parent deletes its owned rows in the same transaction, so they must be `writable` too (a line locked through its order already is); without ownership, the database refuses to delete a parent that still has children.

Do the model edits before writing queries, reports and writes. Renames carry through to named queries, but a write that uses an attribute blocks renaming or removing it until you update the write's YAML.

## 5. Tenancy and entity kinds

With the model simplified, settle two things with the user: whether the database is multitenant, and who changes each entity's data. Both decide what the server may cache (spec 2.8 and 2.9). Ask in the user's terms, not EclipseLink's. If the user wants to read more, point them to the user guide pages `docs/multitenancy.md` and `docs/entity-kinds.md`.

**a. Is the database multitenant? Ask once, for the whole database.** Ask: "Does this database hold data for several customers, companies or organizations (tenants) in the same tables or schemas, where each should see only its own rows?"

- **No** (the usual case): every entity is shared. Skip the rest of this part: ask nothing about tenancy for any entity, add no `tenancy` to the descriptor, and go to b.
- **Yes**: settle the three questions below, in this order.

1. *How does the database keep tenants apart?* A database almost always does it one way for all its tenant tables, so ask once:

   | Database layout | Mechanism | Command form |
   |---|---|---|
   | A column such as `TENANT_ID` in tables that all tenants share | Single table | `single-table TENANT_ID` |
   | The same tables in a schema per tenant (`ACME.ORDERS`) | Table per tenant, by schema | `table-per-tenant schema` |
   | Tables named per tenant (`ACME_ORDERS`, or `ORDERS_ACME`) | Table per tenant, by prefix or suffix | `table-per-tenant prefix` (or `suffix`) |
   | A separate database per tenant | No mapping: one deployment per tenant database, each with its own connection | none; stop here, the model is not multitenant |

   For a tenant column, look for candidates (`TENANT_ID`, `TENANT`, `ORG_ID`, `COMPANY_ID`) in `describe_entity` and suggest them, but let the user confirm, and check it is a character column. Oracle VPD is not built yet: if the database already uses a VPD policy, map the tenant column instead if there is one, and tell the user VPD support is on the roadmap (O1, Oracle-specific features) and that they can ask for it by opening an issue.

2. *Where does the tenant come from?* Add `tenancy` to the descriptor before the first `multitenant` edit, so the edit can be checked against a tenant's rows or tables. A local (stdio) server serves one tenant per process: `tenancy:` with `tenant: ${env:TENANT_ID}`, and the user exports the variable (for `edit` too). Tell the user that in a local server the tenant is a convenience, not a security boundary: whoever starts the process picks the tenant, so the database account still decides what can be read. Reading the tenant from each caller's OAuth token (`claim`) is not built yet (roadmap K4).

3. *Which entities belong to a tenant?* Go through the entities and ask for each one: "Does each Order belong to one tenant, or is it shared by all of them (like a product catalogue or a list of countries)?" Then make all the tenant entities multitenant in one edit, with the mechanism from 1: `edit multitenant Customer,Order,OrderLine single-table TENANT_ID`. Explain what follows, and settle it with the user:

   - The tenant column disappears from the JSON (`edit` removes the attribute that mapped it); agents never see or pass a tenant. Every read, report and write is limited to the process's tenant, and new rows get it.
   - Shared entities can be referred to by tenant entities (a line to its product), but a shared entity must not refer to a tenant entity. `edit` refuses that and names the relationship; it is usually a collection added with `add-inverse` to remove (`remove-attribute Product orderLines`), or the entity is really a tenant entity too.
   - Tenant entities are never `reference`. In a multitenant definition shared entities are `reference` or `external`, never writable, because a change would reach every tenant.
   - Row history (step 8) is not supported on tenant entities yet.

   Show a `call` result for one tenant entity to show the tenant column gone and the rows limited to the tenant.

**b. Who changes this data?** Go through the entities **one at a time** and ask: "Can rows of Product change while the server is running? If so, by whom?"

| Answer | Kind | Command |
|---|---|---|
| Only by a release or a rare, planned update (countries, currencies, categories) | `reference`: read-only, cached | `edit set-kind Country reference` (add `--ttl 1h` if it can change between restarts) |
| Other applications or back-end systems change it, but agents should not | `external`: read-only, read from the database every call | `edit set-kind Product external` (the default; set it anyway so the choice is recorded) |
| Agents should change it through this server | `writable`: settled in step 8 | Leave it until step 8, which sets it |

`set-kind` writes the kind and its EclipseLink settings into the entity's mapping file (`model/<Entity>.xml`): `read-only="true"` and a `<cache>` element, with the time to live as the cache's `<expiry>`. Show the user the changed lines once, so they know where caching is set. They may tune a `reference` entity's cache there (type, size, expiry); the server refuses at startup any setting that breaks the kind, such as a shared cache on a `writable` entity, and names the `set-kind` command that puts it right.

When unsure, choose `external`: it is always correct, and `reference` is only faster. A `reference` entity can refer only to other `reference` entities; if `set-kind` is refused, it names the relationship, which is usually a collection added with `add-inverse` to remove (`remove-attribute Product orderLines`). Entities that refer to each other become `reference` together: `set-kind ProductCategory,ProductSubcategory reference`. In a multitenant model, tenant entities are `external` or `writable`.

## 6. Named queries: entities with the right amount of the graph

When agents need related data together ("orders with their customer and lines"), add a named query: JPQL that selects one entity, with an entity graph of the attribute paths to load and return. The graph is both the load plan (one batch statement per relationship level per page) and the JSON shape. Spec 2.12 has the format; the user guide page is `docs/queries-and-reports.md`.

```sh
java -jar $JAR edit --definition defs/sales add-query Order orderDetails \
  "SELECT o FROM Order o WHERE o.customer.region = :region AND o.status = :status ORDER BY o.orderDate DESC" \
  --description "Orders for one region, with customer and lines." \
  --hint "mcp.title=Order details" --hint "mcp.optional=status" \
  --hint "mcp.param.region=EAST, WEST or NORTH" --hint "mcp.param.status=OPEN, SHIPPED or CANCELLED (default: any)" \
  --graph "orderDate, status, total, customer.name, lines.quantity, lines.product.name"
```

- The query is named `<Entity>.<camelCaseName>`; the tool is `query_` plus the name in snake case (`query_order_details`). Write the JPQL with the model's entity and attribute names, which `describe_entity` shows, not table or column names.
- Parameters are `:name`. Their types come from what they are compared with, so don't declare them. Every parameter is required unless `mcp.optional` lists it; an optional one that isn't passed drops the comparisons that use it.
- `mcp.param.<name>` describes a parameter for agents, `mcp.title` titles the tool, and `--description` is the tool's description.
- Only `SELECT`. No native SQL (`FUNCTION`, `SQL`, `COLUMN`...), no positional parameters (`?1`).

Keep graphs as small as the use case allows. Different use cases get different queries over the same entities. Do not add mappings for them. Every named query is exposed as a tool, so add only the ones agents should call; `edit remove-query Order.orderDetails` takes one out.

## 7. Named reports: flat, aggregated answers

When the question is a total, a count or a list of values across tables ("sales by region"), add a named report: JPQL that selects values, each with an `AS` name that becomes its column. It runs as one SQL statement and returns rows; the tool is `report_<name>`.

```sh
java -jar $JAR edit --definition defs/sales add-query Order salesByRegion \
  "SELECT o.customer.region AS region, COUNT(o.id) AS orderCount, SUM(o.total) AS totalValue FROM Order o WHERE o.orderDate >= :fromDate AND o.orderDate < :toDate GROUP BY o.customer.region ORDER BY totalValue DESC" \
  --description "Order count and value per customer region for a date range." \
  --hint "mcp.title=Sales by region" \
  --hint "mcp.param.fromDate=Start of the range, inclusive" --hint "mcp.param.toDate=End of the range, exclusive"
```

Paths such as `o.customer.region` are inner joins; use `LEFT JOIN o.customer c` to keep rows with no customer. Many databases keep dates in `TIMESTAMP` columns (`local-date-time` in `describe_entity`), so a date range over one takes `2025-01-01T00:00:00`; the tool's description shows agents an example. Decimals come back as strings and dates as ISO-8601, by a fixed contract with no options (spec 4.2.1). When you show results, explain that to the user rather than offering to change it.

`edit add-query` validates each query against the database; if it fails, nothing changes and the message names the query and the problem (an unknown path, a parameter hint for a parameter the query doesn't use, a missing `AS`). Then show the output with realistic parameters:

```sh
java -jar $JAR --definition defs/sales --validate
java -jar $JAR call --definition defs/sales report_sales_by_region '{"fromDate":"2026-07-01","toDate":"2026-10-01"}'
java -jar $JAR call --definition defs/sales query_order_details '{"region":"EAST","pageSize":2}'
```

A definition made for an earlier release, with `queries/`, `reports/` or `writes/` folders, doesn't start; `java -jar $JAR migrate --definition <dir>` converts it once.

## 8. Write scenarios (only when the user asks)

A server stays read-only unless its descriptor's `tools.writes` names an entity and the actions allowed on it. When the user wants agents to change data, work through these steps for **one entity at a time**, and agree each answer with the user before moving on.

**a. Which actions?** Ask, for the entity, which of these agents may do, and list them in the user's words:

| Action | Ask | Default |
|---|---|---|
| `create` | "Should agents add new rows, e.g. new customers?" | off |
| `update` | "Should agents change existing rows? Which attributes?" | off |
| `delete` | "Should agents remove rows?" Point out that it cannot be undone, and that a status change (`status: CANCELLED`) is often what the user means | off, and recommend leaving it off |

Then decide the operations, one YAML file each in `model/`, named `<Entity>.<label>_write.yaml`. The file name sets the entity the write starts from (its root), so there is no `root:` key; the label is short and only for people, and `name:` inside is the tool name:

- **create** is usually one `create_<entity>` operation over the attributes a new row needs.
- **update** is usually one `update_<entity>` operation listing every attribute agents may change, all optional, so a call changes only what it passes. Leave out the key and the version (they identify the row and cannot be set), to-many relationships, values copied as snapshots, and attributes that should change only through a state change.
- **State changes** always carry a `condition` on the current state, so an agent cannot, for example, ship a cancelled order. Use a status-only update (`update_order` with `status` allowed SHIPPED or CANCELLED, only while OPEN) or one operation per transition (`ship_order`) when transitions need different inputs. Leave those attributes out of a general `update_<entity>`.
- **A parent with its children** (an order and its lines) can be created in one call with `items`, which needs the parent's collection (`add-inverse OrderLine order lines` if `init` did not map it), so the agent never sees a half-built order. Ask whether the children may change afterwards; if not, do not enable writes on the child entity at all. If children may only be added to an open parent (a line added to an open order), enable only `create` on the child, lock it through the parent, and use `recompute` to keep the parent's totals right (`order.total: [quantity, price]`).
- **delete**, if allowed, is one `delete_<entity>` operation, usually with a `condition`.

**b. Which lock?** Every update and delete is checked with optimistic locking (spec 4.9). The server keeps no state between calls: the version goes out in every JSON item, comes back in the write call, and the write returns the new one. A create-only entity needs no lock, because a new row cannot conflict with a stale read. Find the lock with the user:

1. Run `describe_entity` for the entity and look at its `lock` (a version attribute, a relationship it is locked through, or `changed-attributes`). `init` maps an integer column named `VERSION`, `ROW_VERSION`, `OPT_LOCK`, `OPTLOCK`, `LOCK_VERSION` or `OBJ_VERSION` as the version.
2. If there is a `lock`, confirm it: "Customer is locked by its VERSION column. Does every application that writes CUSTOMER increment it?" A version that other writers ignore protects nothing.
3. If there is none, look for candidates in the `describe_entity` attributes: integer columns with names like `REV`, `REVISION`, `ROW_VER`, `CHANGE_COUNT`, `SEQ_NO`. Ask the user which one, if any, every writer increments.

| Answer | What to do |
|---|---|
| `init` already mapped the right column | Nothing |
| An integer column under another name | `edit set-version Customer revNo` (or `versions:` in the selection before `init`) |
| `init` mapped a column that is not really a version | `edit unset-version Customer`, then pick the right one or treat it as having none |
| A child table without a version, always changed together with a parent that has one (order lines and their order) | `edit lock-through OrderLine order`. Every write on a line then checks and increments the order's version, so changes to an order and its lines never overwrite each other |
| A timestamp column (`LAST_UPDATED`), or several columns that together show a change | Not supported yet: only integer versions are. Tell the user, and suggest an integer version column |
| No version and no parent | Ask the DBA to add an integer version column that every application increments. If they cannot, offer **changed-attributes locking**: `edit lock-changed Customer`. Explain it plainly: "The agent sends back the values it read, and the change is refused if someone changed those same fields in the meantime. Changes to other fields are not checked." It adds EclipseLink's `<optimistic-locking type="CHANGED_COLUMNS"/>` to the mapping, and write tools then take `expected` values instead of a version (`describe_entity` shows `"lock": {"policy": "changed-attributes"}`). It cannot cover floating-point, large-text or binary attributes; if validation refuses one, leave that attribute out of the operation. A delete under it must send every attribute it read. Only if neither is possible, allow only `create`. Do not suggest `locking: none`. Use it only if the user asks for it after you have explained that the last write then silently wins, so a change can be lost with no record that it happened, and that this weakens the evidence an audit relies on. Note the choice in the definition's `README.md` |

**c. How does a new row get its key? (create only)** Skip this for an entity that gets no `create`. `init` chose each key's generation from the database's metadata, with the best default, and the definition's `README.md` lists it with its basis. Show it for the entity (`edit key Customer`, which changes nothing and also prints what the database reports about the key column) and read it back in plain words:

| What it shows | Say | Ask? |
|---|---|---|
| `identity` or `sequence <name>` (from an auto-increment column or a sequence default) | "The database assigns new Customer numbers, so agents never pick one." | No, unless the user says otherwise |
| `caller`, the key is not a number (a code such as a country or product code) | "Agents must supply the code for a new row; a code that is already used is refused." | No |
| `caller`, a composite key | "Agents supply every part of the key (product and date)." | No |
| `caller`, a single numeric key | "Agents would have to choose the number for a new Customer, which they cannot know." | **Yes:** "How do other applications number new customers: a database sequence, a counter table, or does someone choose the number?" If the README names a candidate sequence, mention it |

Most entities need no question. Ask only for a single numeric `caller` key, or when the user says the database numbers rows some other way. Then set it with one edit, which is checked against the database and changes nothing if the check fails:

- A database sequence: `edit key Customer sequence CUSTOMER_SEQ`. Leave out `allocation`: it is set to the sequence's increment, the only safe value. If the user wants fewer round trips, the DBA raises the sequence's `INCREMENT BY` first.
- A counter table (`SEQ_NAME`, `SEQ_COUNT` columns): `edit key Customer table ID_GEN`. If the row is missing or below the highest key, give the user the SQL from the error for their DBA.
- New UUIDs in a character key: `edit key Token uuid`.
- The caller really does choose it: `edit key Customer caller`, and add a `description` to the key attribute that tells agents where the number comes from.

Never pick a sequence, table or allocation size on the user's behalf without saying so. A wrong one is caught by the check, but the user should know which one agents' new rows draw from. `describe_entity`'s `keyGeneration` then tells agents whether to leave the key out.

**d. Write the operations.** One file per operation, named for it. Keep `set` to what the agent must decide, put constant values in `fixed`, add a `condition` for the state the row must be in, and use `allowed` to restrict a value to a list. Use `copy` for values the row should keep as they were when it was written, such as a product's price on an order line, so later changes to the source do not alter it.

```yaml
# model/Customer.update_write.yaml
name: update_customer
title: Update a customer
description: "Change a customer's details. Pass only the fields to change: a field left out stays as it is, and null clears an optional one."
action: update
set:                              # everything agents may change; not id or version
  name: { description: "Company or person name" }
  region: { allowed: [EAST, WEST, NORTH] }
  email: { description: "Contact email address" }
  creditLimit: { description: "Credit limit in USD" }
```

```yaml
# model/Order.create_write.yaml  (an order with its lines, in one transaction)
name: create_order
action: create
set:
  customer: { required: true }
fixed: { status: OPEN, orderDate: $today, createdAt: $now }   # $today / $now: the server's clock
items:
  lines:                          # Order.lines; the server sets each line's order
    min: 1
    set: { product: { required: true }, quantity: { required: true } }
    copy: { price: product.price, productName: product.name }
    sum: { total: [quantity, price] }                           # total = Σ quantity × price
```

```yaml
# model/Order.ship_write.yaml
name: ship_order
title: Ship an order
description: "Mark an open order shipped, with the time it shipped."
action: update                    # create | update | delete
set:
  shippedAt: { required: true, description: "When it shipped, ISO-8601 with its offset" }
fixed:
  status: SHIPPED
condition: { path: status, op: eq, value: OPEN }
```

```yaml
# model/OrderLine.add_write.yaml  (OrderLine is locked through order: the tool asks for orderVersion)
name: add_order_line
action: create
set:
  order: { required: true }       # a to-one relationship takes the target's key
  product: { required: true }
  quantity: { required: true }
copy:                             # snapshot of the product when the line is added
  price: product.price
  productName: product.name
condition: { path: order.status, op: eq, value: OPEN }
```

Versions and to-many relationships cannot be set, and keys cannot change. A created entity's key is a required input when its key generation is `caller` (step c), and is left out otherwise. A new row starts at version 1. Values use the same fixed type contract as reads.

**e. Preview as a dry run.** Validate, then show the user what an agent sends and gets back. Read the row first, so they see the version travel:

```sh
java -jar $JAR --definition defs/sales --validate
java -jar $JAR call --definition defs/sales find_entity '{"entity":"Order","id":1002}'
java -jar $JAR call --definition defs/sales ship_order '{"id":1002,"version":1,"shippedAt":"2026-11-23T10:30:00-05:00"}'
```

The result has `"dryRun": true` and nothing is written. For an entity with changed-attributes locking, send `expected` values instead of a version, and show a wrong expected value to produce the `CONFLICT`. Also show a stale version (`"version": 0`) so the user sees the `CONFLICT` an agent gets (its `details.refresh` is the read to make before deciding whether the change is a duplicate, a conflict, or still applies), and a row that fails the condition (`PRECONDITION_FAILED`). A `PERMISSION_DENIED` means the account lacks a grant.

**f. Enable the entity's actions.** Only when the user confirms, mark the entity writable (`edit set-kind Customer writable`; an entity locked through another, such as `OrderLine`, follows its lock holder), then add it with exactly the actions agreed in step a:

```yaml
tools:
  writes:
    Customer: [create, update]       # no delete
    OrderLine: [create, update, delete]
```

Validate again. `--validate` prints each writable entity with its actions and lock, for example `Customer [create, update] (lock: version)` , `OrderLine [...] (lock: through order -> Order.version)` or `Customer [create, update] (lock: changed attributes)`, and for an entity with `create` its key generation, `(key: identity)`. Read it back to the user. Startup also checks the key of every entity a create makes (a missing or mismatched sequence fails it), which sends you back to step c. Startup fails if an entity that allows update or delete has no lock, which sends you back to step b. Validation warns if the account can update or delete the history or change tables. Operations whose action is not listed stay hidden. Then tell the user:

- The server needs a database account with exactly the grants these actions need (for example `INSERT, UPDATE` on CUSTOMER), one account for the whole deployment. Read-only callers do not need a separate server: over HTTP the write scope on each caller's token decides who sees write tools, and on stdio `--writes none` gives a read-only view.
- MCP clients ask the user before running tools marked destructive (updates and deletes).

**g. Change history (recommend it).** Agents changing data is what auditors and compliance reviews (SOC 2, ISO 27001, SOX and similar) ask about, so recommend both records for every writable entity (spec 2.10), and explain them in plain words:

- **Row history** keeps every version of each row, with when it became current and when it was replaced. Ask: "Should we keep a history of every change to Customer? It lets you show exactly what a row looked like at any time." Ask where it should live: the same schema (`CUSTOMER_HIST`) or a separate one (`--table audit.customer_hist`), which keeps it apart from application tables. Both are in the same database and written in the same transaction as the change; a separate database is not supported.
- **Change records** add one row per write call: who, when, which tool, the versions before and after, and the names of the attributes changed, never their values. Recommend `audit.changes` in the descriptor once per definition. The table is safe to copy to a log store or SIEM after commit.

```sh
java -jar $JAR edit --definition defs/sales history Customer --table audit.customer_hist
```

While the table is missing, `edit history` changes nothing and prints the `CREATE TABLE` and `GRANT` statements. Give them to the user for their DBA, and point out:

- The history and change tables should belong to a role other than the server's account. The account gets `INSERT` (and `SELECT` on history), never `UPDATE` or `DELETE`, so the agent's own account cannot alter the trail.
- Row history records only changes made through this server. If other applications write the same table, a complete history needs the database's own mechanism (triggers or temporal tables); the change records still cover every change agents make.
- Retention rules and erasure requests must cover the history tables, which hold the same personal data as the live table.
- An entity locked through another (`OrderLine` through `Order`) should keep history too, so an order and its lines can be read as of the same time.

- **Change records** need the descriptor's `audit.changes` (a table in the same database; startup prints the DDL while it is missing) and, for stdio, `audit.caller` (usually `${env:USER}`). Then ask which attributes' values may be logged and recorded, and which are confidential: "Audit records hide every value by default. Should the order status and quantity be shown, so an auditor can see what changed? Are any attributes, such as email or names, confidential, so they are never shown even by mistake?" Mark them with `edit audit Order.status values` and `edit audit Customer.email confidential`.

If the user declines, respect it and note it in the definition's `README.md` under "Change history". `edit history` is specified but not built yet (roadmap E1); change records and `edit audit` are built. If `edit` reports an unknown operation, record the user's answers in the `README.md` the same way, tell them the history starts once the runtime supports it, and carry on.

## 9. Finish

- Run `--validate` once more, and list the tools the server will expose. Say whether it is read-only, and if not, list the write tools, the account they need, each writable entity's lock, and whether it keeps row history and change records. List which entities are cached (`reference`), which are read fresh every call (`external`, `writable`), and, if the model is multitenant, which entities are shared and where the tenant comes from.
- **In a repository**, offer the build file: `java -jar $JAR repo build-file --definition <dir>` writes a `pom.xml` at the repository root that pins the runtime this skill used, fetches it from its GitHub release (checked against `SHA256SUMS`) and the JDBC driver from Maven Central, validates the definition and packages it as one JAR; `mvn package` and `mvn verify` each do all of it. It never overwrites a `pom.xml` it did not write: if the repository already has one (a Java application), use `--out mcp/pom.xml`. Run `mvn verify` once with the user, then commit it with step `build` and the `--include` paths the command prints. Then offer to push the branch (`git push -u origin <branch>`, with the user's own git sign-in) and tell them to open the pull request on their host and merge with a merge commit or rebase merge, not a squash, so the step commits stay. Only push after a yes. The user guide page is `docs/your-repository.md`.
- **Without a repository**, suggest the user commit the definition folder to git. It contains no secrets.
- Ask which MCP client the user will connect with, and give its configuration with the definition path (spec 3.4; `docs/connecting-clients.md` covers Claude Desktop, Claude Code, VS Code, Eclipse Theia and your own agent). Every client needs the same command (`java -jar <JAR> --definition <dir>`) and the environment variable names from the descriptor. Remind the user the password never goes in the file. For a server on their own computer, offer their keychain: they run `java -jar $JAR secret set keychain:<name>` themselves (it prompts without echo), you set `connection.password: ${keychain:<name>}` in `persidom.yaml`, and `java -jar $JAR secret check <dir>` confirms it resolves without printing it. Otherwise the password stays in their environment (`${env:...}`).
- **Monitoring starts off.** `init` writes `monitoring.metrics: none`: no metrics are measured or sent, and a package leaves the OpenTelemetry libraries out. Do not turn metrics on yourself. Only if the user asks to watch the server (latency, errors, connection pool), set `metrics` to `prometheus` (a scrape endpoint on its own port) or `otlp` (pushed to an OpenTelemetry collector over HTTP) in the descriptor, or `${env:NAME:-none}` so each deployment chooses, and point them to `docs/connections-and-monitoring.md`. A package then keeps the OpenTelemetry libraries.
- If the user will hand the server to colleagues, offer `package` (docs/packaging.md): `--as mcpb --target <platforms they name>` for a desktop bundle (Claude Desktop and other MCP Bundle clients) that asks for the connection at install and has writes off by default, `--as jar` for one JAR, or `--as image --target linux-x64` for HTTP hosting (needs `transport.http.auth`). Ask which platforms; never guess them. `server.version` must be set first.
- Note any `init` warnings that were left unresolved, such as skipped columns or keyless views.
