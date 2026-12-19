# Building a server definition

A server definition is generated from your database, then shaped with you until agents get the data they need in
a form they understand. This page covers the three commands that do that, `init`, `edit` and `call`, and the design-time
skill that drives them with you. The precise rules are in [server definition section 7](../design/server-definition.md#7-generating-a-starter-definition-init).

The loop is:

1. **Select** the tables the server is for, and generate a starter definition with `init`.
2. **Simplify** the model with `edit`: rename, remove what agents don't need, add descriptions.
3. **Classify** each entity's [kind](entity-kinds.md): what may be cached, and what agents may change. If the database is [multitenant](multitenancy.md), say first how it keeps tenants apart and which entities belong to a tenant.
4. **Add** named queries and reports for the questions agents will answer ([Named queries and reports](queries-and-reports.md)).
5. **Optionally enable writes** for specific scenarios ([Writes and optimistic locking](writes-and-locking.md)), with row
   history and change records ([Row history](history-and-as-of.md), [Audit](audit.md)).
6. **Check** the JSON an agent would get with `call` after every step.

`samples/sales-db-generated` and `samples/sales-db` show both ends of this loop for the sample database.

## Use the skill

![You talk to your coding agent (here Claude Code); the skill drives the Persidom MCP runtime against your database; the result is a server definition that the same runtime serves to agents](media/skill-flow.png)

[Watch the conversation](https://github.com/user-attachments/assets/6c63fc26-521a-4503-87ec-b8636354c66b) (video, 3:49): what you say, what the skill asks and runs, and an agent using the result.

The skill [`skills/configure-server-from-schema`](../skills/configure-server-from-schema/SKILL.md) walks you
through the whole loop in conversation. It asks what the server is for, picks tables, runs `init`, proposes
simplifications one at a time, asks who changes each table, writes queries and reports, and only enables writes you
ask for. It shows you the agent's JSON after each change.

You don't need a clone of this repository. Install the skill (below), open your coding agent in your own folder,
ideally the git repository where the definition will live, and ask it to "configure a Persidom MCP server for my
database". In a repository it works on its own branch and commits each step you accept, with the decision behind it
([Your own repository](your-repository.md)). The skill fetches the runtime JAR for you: its script, `scripts/persidom-runtime.sh`, downloads the
runtime release the skill was shipped with from [GitHub Releases](https://github.com/djclarke/Persidom-MCP/releases)
once, into `~/.persidom-mcp/runtime/`, and checks it against the release's `SHA256SUMS`. It fetches a JDBC driver from
Maven Central the same way, checked against Central's checksum. You need Java 21 or later, `curl` or `wget`, and
`sha256sum` or `shasum` (macOS and Linux have them; on Windows, use WSL or Git Bash). In a clone, the skill uses the
JAR the clone built instead.

### Install the skill

The skill reaches you through two channels that carry the same `SKILL.md` files:

- **Skills download, for any agent that supports Agent Skills.** Each
  [release](https://github.com/djclarke/Persidom-MCP/releases) has `persidom-mcp-skills-<version>.zip`, one folder
  per skill. Check it against the release's `SHA256SUMS`, then unzip it into your agent's skills folder from the
  table below, either in your project or in your home folder:

  ```sh
  v={{ release }}      # the release you want, from the Releases page
  curl -LO https://github.com/djclarke/Persidom-MCP/releases/download/v$v/persidom-mcp-skills-$v.zip
  curl -LO https://github.com/djclarke/Persidom-MCP/releases/download/v$v/SHA256SUMS
  sha256sum -c --ignore-missing SHA256SUMS      # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
  mkdir -p .agents/skills && unzip persidom-mcp-skills-$v.zip -d .agents/skills
  ```

  The skill from a release downloads the runtime JAR of that same release. Releases after `0.1.0-alpha.2` carry
  this download; the `0.1.0-alpha.2` skills zip still expects a clone, or a runtime JAR you name.
  Releases are pre-releases for now, so check the [Releases](https://github.com/djclarke/Persidom-MCP/releases) page
  for the newest version rather than relying on `latest`.

- **Claude Code plugin.** This repository is also a Claude Code plugin marketplace. In Claude Code:

  ```text
  /plugin marketplace add djclarke/Persidom-MCP
  /plugin install persidom-mcp@persidom
  ```

  From a shell, the same is `claude plugin marketplace add djclarke/Persidom-MCP` and
  `claude plugin install persidom-mcp@persidom`: the plugin `persidom-mcp` from the marketplace `persidom`. The skill
  is then `/persidom-mcp:configure-server-from-schema`, and Claude Code also starts it when you ask for a server for
  your database. The plugin is versioned with the releases: the marketplace pins it to the latest published release's
  tag and version, so you get that release's skill, which downloads the runtime of the same release.
  `/plugin update persidom-mcp@persidom` (or `claude plugin update`) moves you to a newer release once it is
  published. Until the first release after `0.1.0-alpha.2`, which is the first to carry the plugin, the marketplace
  serves the plugin from `main`.

The skill picks the runtime JAR in this order: `PERSIDOM_MCP_JAR`, if you set it to a JAR you built or downloaded
yourself; the release in `PERSIDOM_MCP_VERSION`, if you set it; the JAR built in a clone, when the skill is in one;
otherwise the release in the skill's `runtime-version` file. `PERSIDOM_MCP_HOME` moves the download cache
(default `~/.persidom-mcp`). Run `sh scripts/persidom-runtime.sh --help` in the skill's folder for
the details.

The skill is a plain `SKILL.md` in the open [Agent Skills](https://agentskills.io) format: a name, a description and
instructions. It uses no features of one particular agent. Everything it does is a shell command (`init`, `edit`,
`relationships`, `call`, `--validate`) or a file it writes, so any coding agent that supports Agent Skills and can run
commands can follow it. Where each agent looks for skills (the skills download goes in one of these folders):

| Agent | In a clone of this repository | Skills download, in a project or for all projects |
|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | Found with no install, through `.claude/skills/` | Unzip into `.claude/skills/` or `~/.claude/skills/`, or install the plugin (above) |
| [OpenAI Codex](https://learn.chatgpt.com/docs/build-skills) | Found with no install, through `.agents/skills/` | Unzip into `.agents/skills/` or `~/.agents/skills/` |
| [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills) (GitHub Copilot) | The local agent reads `.claude/skills/` and `.agents/skills/` too; other Copilot sessions read `.github/skills/` | Unzip into `.agents/skills/` or `~/.copilot/skills/` |
| [Eclipse Theia IDE](https://theia-ide.org) (Agent Skills are alpha in Theia AI) | Add `skills/` to Theia's skill directories in its AI settings | Unzip into `~/.theia/skills/` |

Claude Code is the one we use and test with, and the [walkthrough video](https://github.com/user-attachments/assets/6c63fc26-521a-4503-87ec-b8636354c66b)
shows it. The other agents read the same file, but the skill has not been run end to end in them yet
([roadmap N3](../design/roadmap.md#agent-neutral)). Agents differ in how much they ask before running a command,
so expect to approve each `init`, `edit` and `call` the first time. Without an agent, run the commands below
yourself, starting with [`init`](#generate-a-starter-definition-init).

The [Chinook walkthrough](../samples/chinook/from-scratch/README.md) is the whole loop on a real database: stock
Chinook in PostgreSQL, from an empty folder to an agent answering questions, as a script you can rehearse and demo.

The skill follows a few rules you can rely on:

- It never asks for your password. You export it in your own shell, and the skill passes only the variable's name.
- It never edits the model XML as text. Every model change goes through `edit`, which is validated.
- It never selects a whole database unless you ask for every table.
- It is read-only by default, and it only previews write tools (a dry run). It never commits a change while designing.

The commands below are what the skill runs, so you can also use them by hand.

## Generate a starter definition: `init`

```sh
export DB_PW=...        # the password, in your own shell
java -jar persidom-mcp-server.jar init \
  --url "jdbc:postgresql://localhost:5432/sales" --user mcp_reader --password-env DB_PW \
  --drivers ~/jdbc/postgresql \
  --table orders --follow-fks 1 --fk-direction both \
  --name sales --out defs/sales
```

`init` reads only the metadata of the tables you select, writes a definition, and then starts it against the same
database. With `--drivers` (a driver JAR, or a folder of them), it copies the driver into the definition's
`drivers/` folder, so `edit`, `call` and the server find it from then on. It reports success only for a definition that runs. The connection is opened read-only, and the password
comes from the variable `--password-env` names, never from an argument.

### Choosing tables

Nothing is scanned unless you select it. You can select tables in these ways:

| To select | Flag | Example |
|---|---|---|
| Named tables | `--table` | `--table ORDERS,CUSTOMER` |
| A family of tables | `--include` (glob, or regex with `re:`) | `--include 'SALES_*'`, `--include 're:^(ORD\|CUST).*'` |
| Not these | `--exclude` | `--exclude '*_AUDIT' --exclude 'TMP_*'` |
| Their neighbours | `--follow-fks <depth>`, `--fk-direction outgoing\|both` | `--follow-fks 1 --fk-direction both` |
| A schema | `--schema` | `--schema sales` (default: the connection's schema) |
| Views as well | `--type` | `--type TABLE --type VIEW` |
| Every table | `--include '*'` | Only for small databases |

`--max-tables` (default 200) fails rather than generating a huge model.

For more than a couple of flags, put the selection in a `selection.yaml` and pass `--selection`. The format is in
[spec 7.2](../design/server-definition.md#72-choosing-tables). It can also name a key for a view or keyless table (`keys:`),
which `init` otherwise skips with a warning, and a version column with a nonstandard name (`versions:`). The
generated definition keeps a copy, so you can regenerate it later.

### What you get

```
defs/sales/
├── persidom.yaml     # connection as ${env:...} references, default tools and limits
├── model/            # one EclipseLink ORM XML file per entity: Customer.xml, Orders.xml, ...
├── selection.yaml           # the selection used
└── README.md                # tables, relationships, environment variables and warnings
```

- One entity per table, each in its own mapping file, `model/<Entity>.xml`. `ORDER_LINE` becomes `OrderLine` in
  `model/OrderLine.xml`, and columns become `lowerCamel` attributes. Names are not singularized, so `ORDERS` becomes
  `Orders` until you rename it. See [The model folder](#the-model-folder).
- Foreign keys between selected tables become relationships, as described in [Relationships](#relationships) below.
  A foreign key to an unselected table stays a plain attribute (`productId`).
- Integer columns named `VERSION`, `ROW_VERSION`, `OPT_LOCK`, `OPTLOCK`, `LOCK_VERSION` or `OBJ_VERSION` become
  optimistic lock versions.
- Each key gets the best default for how a create gets it, shown in the `init` output and the README with what it
  was based on. See [Keys on create](#keys-on-create).
- Table and column comments become descriptions that agents see.
- Columns of types the server can't represent (`uuid`, `xml` and similar) are skipped with a warning in the README.

### The model folder

A `NOT NULL` column is mapped with `nullable="false"`, so `describe_entity` tells agents the value is always there:
the attribute shows `"nullable": false` and is listed under `required` in the entity's JSON Schema. Write tools
use it too: a create requires it, and an update can't clear it (see [writes](writes-and-locking.md)).
You can go further than the database: `edit required Customer.email` makes a nullable column required in the same
way, once every row has a value for it (see [`edit`](#refine-it-edit)).
`init` writes the files in the same layout `edit` does, so the first edit of a file changes only the lines it means to.

The mappings are standard EclipseLink ORM XML, one file per entity, so a change to an entity shows up in a review as
a change to its own file:

```
model/
├── Customer.xml     # <entity-mappings> with its <package> and one <entity class="Customer">
├── OrderLine.xml
├── Orders.xml
└── Product.xml
```

The descriptor points at the folder (`model: { mappings: model }`), and the server reads every `.xml` file in it, in
name order. Nothing lists the files, so a file you add is read, and a file you delete is gone from the model.
Relationships between entities in different files work as usual, through `target-entity`.

Each file repeats the `<package>` line, the only setting the entities share. If you need metadata that several
entities share, such as a sequence generator or a converter, put it in a file of its own in the folder, such as
`model/persistence-unit.xml`, and it is read with the rest.

A definition from an earlier release, with every entity in one file (`mappings: model/eclipselink-orm.xml`), still
works, and `edit` keeps it in one file. To split it, run `init` again with `--selection selection.yaml --force` and
repeat your edits, or move each `<entity>` into its own file by hand.

### Relationships

Every foreign key becomes a relationship on the table that holds it, named after its column without the `_ID`
suffix (`CUSTOMER_ID` becomes `customer`). It is **one-to-one** when the foreign key's columns are unique (a `UNIQUE`
constraint, or a table that shares its parent's key), and **many-to-one** otherwise.

The other direction, a one-to-many collection such as an order's lines, is mapped only where it is small and worth
showing with the parent. Collections make every result larger, so `init` adds one only where the rows belong to their
parent:

- the child's key includes the parent's key, with something more (a sales person's quota history, keyed by person
  and date), or
- the child is the parent's lines table: `ORDER_LINE` of `ORDERS`, `INVOICE_LINE` of `INVOICE`, `SALESORDERDETAIL`
  of `SALESORDERHEADER` (names ending in line, item, detail or entry).

In both cases the foreign key must be required. Everything else is mapped one way only, and the README lists those
relationships. For the sample sales database, that gives `Order.orderLines`, but not `Customer.orders` or
`Product.orderLines`. Agents can still reach a customer's orders with `query_entities` and a filter on `customer.id`.

To see whether another collection is worth adding, `relationships` counts the children each parent has in the
database:

```sh
java -jar persidom-mcp-server.jar relationships --definition defs/sales
```

```text
Orders.customer -> Customer (many-to-one)
    collection: none
    per Customer: max 2, average 1.5 (4 of them have any, 6 rows) -> small
    to add it: edit add-inverse Orders customer
```

A collection is called small when no parent has more than 100 children (`--max <n>` changes that). Add one with
`edit add-inverse <Entity> <relationship> [<name>]` when it is small and agents need the children with the
parent. Name entities or relationships after the options (`relationships --definition defs/sales Orders.customer`) to
count only those, and use `--no-counts` to skip the database.

Cases `init` handles with a default, and what you can change:

| Case | Default | To change it |
|---|---|---|
| A reference to the same table (`REPORTS_TO`) | `reportsTo`, one way | `add-inverse Employee reportsTo directReports` |
| A join table: its key includes two or more foreign keys (`PLAYLIST_TRACK`), perhaps with a qualifier (`ASSIGNMENT(EMPLOYEE_ID, PROJECT_ID, ROLE)`) | An entity with a relationship to each side, and no collections. The README calls it a many-to-many link when it holds only foreign keys, and otherwise names its qualifier or other values | A link of foreign keys only (`PRODUCT_TAG`) can become a one-way many-to-many: `many-to-many ProductTag product` gives `Product.tags` and hides the table (see below). Otherwise `add-inverse PlaylistTrack playlist tracks` for the side agents start from. A qualified one stays an entity, since agents need the qualifier |
| A foreign key of several columns | One relationship with a join column per column, named after the target | As for any other |
| A foreign key to a unique key other than the primary key | A plain attribute holding the value, with a warning | Filter on the value |
| A unique foreign key | One-to-one, never a collection | `unlink` if the key is enough |

#### Ownership: what a delete takes with it

A collection `init` maps is **owned**: its rows belong to the parent, so deleting an order deletes its lines in the
same transaction (EclipseLink's `private-owned`). A delete never follows a to-one relationship, so deleting an order
never touches its customer or the products on its lines. A collection added with `add-inverse` isn't owned until you
say so, because a customer's orders shouldn't disappear with the customer:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales owned Order lines        # deleted with the order
java -jar persidom-mcp-server.jar edit --definition defs/sales owned Order lines none   # they outlive it
```

`describe_entity` marks an owned collection `"owned": true`, and a delete tool's description says what it deletes
with the row. The owned rows must be `writable` for a delete to run (see
[Writes and optimistic locking](writes-and-locking.md)). Startup refuses a cascade on a to-one relationship.

#### Many-to-many: hiding a link table

A link table that holds two foreign keys and nothing else (`PRODUCT_TAG(PRODUCT_ID, TAG_ID)`) can disappear behind
a `many-to-many`, mapped one way. Most links are navigated from one side (a product's tags, rarely a tag's
products), so you choose the side that holds the collection. `relationships` recommends one: the side with fewer
links per parent, as long as it stays small, and on a tie the side the table's name starts with:

```text
ProductTag links Product and Tag (PRODUCT_TAG, foreign keys only): a many-to-many can hide it, mapped one way
    Product.tags: per Product max 2, average 2.0 -> small
    Tag.products: per Tag max 3, average 2.0 -> small
    recommended: edit many-to-many ProductTag product   (Product.tags). Confirm the direction agents navigate. ...
```

```sh
java -jar persidom-mcp-server.jar edit --definition defs/shop many-to-many ProductTag product        # Product.tags
java -jar persidom-mcp-server.jar edit --definition defs/shop many-to-many ProductTag tag products   # or Tag.products
```

The link entity, and any collection of it, is removed. Reads and filters go through the table (`tags.label`).
Keep the entity instead when agents add or remove links, since writes need it, or when the table holds anything
else: a qualifier in its key (`ROLE`) or a value (`ADDED_AT`). `edit` refuses those. To undo, run `init` for the
table again.

#### Order: collections whose rows have a place

Some children have a place in their parent: the tracks of a playlist, the steps of a recipe. When the child table
has an integer column for it, 0 for the first row, `ordered` names it:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/music ordered Playlist tracks position
java -jar persidom-mcp-server.jar edit --definition defs/music ordered Playlist tracks none   # no order
```

Reads then return the collection in that order, with each row's position. A write that adds a row can take a
`position` (left out, the row goes at the end), an update write with `position` under `set` moves a row, and a
delete closes the gap. The server renumbers the other rows in the same transaction, as ordinary updates, so locking,
[row history](history-and-as-of.md) and change records see each row that moved. The database account needs `UPDATE` on
the position column. `init` never guesses an order: a column called `position` or `sort_order` might mean something
else, so you or the skill confirm it.

A collection must also fit the [entity kinds](entity-kinds.md) and [tenancy](multitenancy.md): a `reference`
entity can't hold rows that aren't `reference`, and a shared entity can't hold tenant rows. `relationships` says
when that rules a collection out, and `edit` refuses it.

## Refine it: `edit`

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales rename-entity Orders Order
```

Every edit is **validated and atomic**. The change is written, then the whole definition is started against the
database, queries, reports and write operations included. If anything fails, every file is restored and the error
is printed, so a definition is never left broken. An edit writes only the mapping files it changes, so a review shows
exactly which entities it touched. Renames carry through to the JPQL of [named queries and
reports](queries-and-reports.md), but not to write files, so you can't rename or remove an attribute a write uses
until you update the write: simplify the model before writing writes.

| Operation | What it does |
|---|---|
| `rename-entity <Entity> <New>` | Renames an entity, its file (`model/<New>.xml`) and its write files, and updates relationships and the JPQL and names of named queries |
| `rename-attribute <Entity> <attr> <new>` | Renames an attribute, and the paths in named queries and entity graphs that reach it |
| `add-query <Entity> <name> <JPQL> [--description <text>] [--hint <name>=<value>]... [--graph <path>,...]` | Adds a JPQL [named query or report](queries-and-reports.md#adding-one) to the entity's file |
| `remove-query <name>` | Removes a named query, and its entity graph |
| `remove-attribute <Entity> <attr>... [--with-inverse]` | Hides attributes from agents. Keys can't be removed |
| `add-inverse <Entity> <relationship> [<name>]` | Adds the one-to-many collection of a many-to-one on its target (`add-inverse Orders customer` gives `Customer.orders`) |
| `owned <Entity> <collection> [none]` | Makes a collection's rows belong to the entity, so they're deleted with it (or, with `none`, not) |
| `many-to-many <LinkEntity> <from> [<name>]` | Hides a link table of foreign keys only behind a one-way many-to-many on the entity `from` refers to (`ProductTag product` gives `Product.tags`) |
| `ordered <Entity> <collection> <position>\|none` | Keeps a collection's rows in the order of their integer `position` attribute, 0 for the first, renumbered by writes (or, with `none`, in no order) |
| `unlink <Entity> <relationship>` | Turns a to-one relationship back into its key column (`product` becomes `productId`) |
| `remove-entity <Entity>` | Drops an entity and deletes its file. References to it become key attributes |
| `describe <Entity>[.<attr>] <text>` | Sets the description agents see. Empty text removes it |
| `set-kind <Entity>[,...] reference\|external\|writable [--ttl <d>]` | Sets the [entity kind](entity-kinds.md) |
| `multitenant <Entity>[,...] single-table <COLUMN>\|table-per-tenant schema\|prefix\|suffix\|none` | Makes entities belong to a tenant, or shared again ([multitenancy](multitenancy.md)) |
| `set-version <Entity> <attr>` / `unset-version <Entity>` | Makes an integer attribute the optimistic lock version, or stops |
| `lock-through <Entity> <relationship>` | Locks a child through its parent's version, such as an order line through its order |
| `lock-changed <Entity> [none]` | Locks a table with no version by the values each write changes |
| `history <Entity> [<schema.table>\|none]` | Keeps [row history](history-and-as-of.md) in a history table |
| `required <Entity>.<attr> [none]` | Makes a nullable column required for agents: `describe_entity` lists it as always there, creates must give it, and updates can't clear it. Refused while any row is missing the value. With `none`, optional again, unless the column is `NOT NULL` in the database |
| `audit <Entity>.<attr> values\|confidential\|none` | What [audit lines and change records](audit.md) may show |
| `key <Entity> [identity\|sequence <name> [allocation <n>]\|table <TABLE> [allocation <n>]\|uuid\|caller]` | How a create gets the key, checked against the database ([keys on create](#keys-on-create)). With no strategy, shows it |

The locking operations are explained in [Writes and optimistic locking](writes-and-locking.md#choosing-a-lock).

Typical simplifications:

- Rename plural or cryptic names: `rename-entity Orders Order`, `rename-attribute Customer custNm name`.
- Add a collection agents need with its parent, after `relationships` shows it is small: `add-inverse Orders customer`.
  Remove one that isn't needed: `remove-attribute Order orderLines`.
- Hide columns agents don't need: `remove-attribute Customer internalNotes`.
- Describe what names don't say: `describe Order.status "OPEN, SHIPPED or CANCELLED"`. Descriptions flow into tool
  descriptions and JSON Schema, which is how agents learn what the data means.

## Keys on create

A create needs a key for its new row. Either the database or EclipseLink makes it, and the create tool leaves it
out, or the caller supplies it. `init` picks the best default for each key from what the database reports, and the
README lists each entity's choice with its basis:

| What `init` finds | Key generation | A create |
|---|---|---|
| One numeric key the driver reports as auto-increment (an identity column, a PostgreSQL `serial`) | `identity` | leaves the key out |
| One numeric key whose default draws from a sequence the driver doesn't flag (`NEXT VALUE FOR ORDER_SEQ`) | `sequence ORDER_SEQ`, with the sequence's increment as the allocation size | leaves the key out |
| Any other single numeric key | `caller` (the README names a sequence that may be meant for it) | supplies the key |
| A key that is not a number, such as a country code, a name or a date | `caller` | supplies the key |
| A composite key, such as product and date | `caller` | supplies every part |

Keys that are not numbers, and composite keys, need no sequencing: the caller supplies them, and a create with a key
that already exists fails with `ALREADY_EXISTS`. Most definitions need no change here. Check the choice for each
entity agents will create, and change it with `edit key` when the database works another way:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales key Batch                      # show it
java -jar persidom-mcp-server.jar edit --definition defs/sales key Batch sequence BATCH_SEQ   # allocation = its increment
java -jar persidom-mcp-server.jar edit --definition defs/sales key Note table ID_GEN allocation 10
java -jar persidom-mcp-server.jar edit --definition defs/sales key Token uuid
java -jar persidom-mcp-server.jar edit --definition defs/sales key Price caller
```

| Strategy | EclipseLink mapping | Checked against the database |
|---|---|---|
| `identity` | `<generated-value strategy="IDENTITY"/>` | the column is auto-increment or has a default |
| `sequence <name> [allocation <n>]` | `SEQUENCE` with a `<sequence-generator>` | the sequence exists, and its `INCREMENT BY` equals the allocation size. Leave `allocation` out to use the increment |
| `table <TABLE> [allocation <n>]` | `TABLE` with a `<table-generator>`: columns `SEQ_NAME` and `SEQ_COUNT`, one row named after the entity's table | the row exists and is at or above the highest key. If not, the error gives the DBA the `CREATE TABLE` or `INSERT` |
| `uuid` | `<generated-value strategy="UUID"/>` | the key is a character column of at least 36 characters |
| `caller` | no generated value | nothing |

The allocation size is how many keys EclipseLink takes per database round trip. For a sequence it must equal the
sequence's `INCREMENT BY`: if it is larger, two servers hand out the same keys; if smaller, keys are skipped. A
composite key, or one that is not a number, accepts only `caller` (and `uuid` for a character key).

`describe_entity` shows agents the result as `keyGeneration`, for example
`{"strategy": "sequence", "sequence": "BATCH_SEQ", "allocationSize": 50, "onCreate": "leave the key out: ..."}`.
`--validate` adds `(key: sequence)` to each entity that allows `create`. When the server starts, every entity a
create write makes is checked the same way, so a sequence a DBA changed later stops the server with a clear error
before any call can insert a duplicate key. A caller-supplied key on a column the database fills in is a warning.

## See what agents get: `call`

`call` runs one tool of a definition and prints the JSON result, with no MCP client:

```sh
java -jar persidom-mcp-server.jar call --definition defs/sales find_entity '{"entity":"Order","id":1001}'
java -jar persidom-mcp-server.jar call --definition defs/sales query_order_details '{"region":"EAST","pageSize":2}'
```

For a write tool, `call` is a **dry run**. It runs the operation in a transaction, flushes it so the database checks
constraints and versions, prints the result with `"dryRun": true`, and rolls back. That works before writes are
enabled, so you can preview an operation first. `--commit` really applies it, and needs `tools.writes` to allow the
operation.

## The descriptor

`persidom.yaml` is the one file you edit by hand besides named queries and write files. `init` writes a
working one. The settings you are most likely to change:

```yaml
server:
  name: sales                       # also the default write scope over HTTP (sales:write)
  title: Sales database
  instructions: |                   # added to the instructions agents get
    Sales and order data for North America. Amounts are in USD.
connection:
  url: ${env:SALES_DB_URL}
  user: ${env:SALES_DB_USER}
  password: ${env:SALES_DB_PASSWORD}
limits:
  defaultPageSize: 50
  maxPageSize: 500
  maxDepth: 2                       # how deep find_entity nests related entities
  queryTimeoutSeconds: 30
```

- Passwords are references only, never literal values. See [Credentials](connections-and-monitoring.md#credentials).
- Relative paths resolve against the definition folder.
- Unknown keys fail validation, so a typo is caught at startup.
- `init` writes `monitoring: { metrics: none }`, so a new definition has no monitoring until you turn metrics on.
  See [running with no monitoring](connections-and-monitoring.md#running-with-no-monitoring).
- `tools`, `transport`, `logging`, `audit` and `monitoring` are covered on the pages for those features. The full
  descriptor is in [spec 2.1](../design/server-definition.md#21-deployment-descriptor-persidomyaml).
