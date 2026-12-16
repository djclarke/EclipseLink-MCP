# Getting started

Everything starts from a clone of this repository: there is no packaged download yet. The clone holds the
runtime's source, the samples, and the Claude skill that generates a server for your own database. You build the
runtime once, then either run a sample or generate your own server, both from the clone.

A second way is planned but not built yet: install only the skills as a Claude Code plugin, which fetches a released
runtime JAR, and generate the server into your own git repository, with no clone or Maven build (roadmap
[P8, P9 and D1](../design/roadmap.md#two-ways-to-use-eclipselink-mcp)).

## What you need

- Java 21 and Maven 3.9.10 or later (on a Mac: `brew install openjdk@21 maven`).
- Git.
- An MCP client: Claude Desktop, Claude Code, or [MCP Inspector](https://github.com/modelcontextprotocol/inspector).
- For your own database, or the PostgreSQL samples: the database's JDBC driver JAR. Only H2's is bundled.

## Clone and build the runtime

```sh
git clone https://github.com/djclarke/eclipselink-mcp.git
cd eclipselink-mcp
mvn package
```

This builds the runtime, `target/eclipselink-mcp-server-0.1.0-SNAPSHOT.jar`, and runs the tests. The other pages
call it `eclipselink-mcp-server.jar`. Use the full path to the JAR you built.

The tests also create the sample database, an H2 file at `target/test-db/sales` with customers, products, orders
and order lines. It has a read-only account, `MCP_READER`, and an account for the write sample, `MCP_ORDER_DESK`. To
build or reset only the database:

```sh
mvn -Psample-db process-test-resources
```

## Two ways on

| You want to | Do this |
|---|---|
| See a server working | Carry on with this page, which runs the small H2 sample. The [Chinook](../samples/chinook/README.md) and [AdventureWorks](../samples/adventureworks/README.md) samples are larger, on PostgreSQL. |
| Generate a server for your own database | Open Claude Code in the clone and ask it to "configure an EclipseLink MCP server for my database". The clone includes the [configure-server-from-schema](../skills/configure-server-from-schema/SKILL.md) skill under `.claude/skills/`, so Claude Code finds it with no install. [Building a server definition](building-a-definition.md) explains the steps, and the [Chinook walkthrough](../samples/chinook/from-scratch/README.md) runs them on stock Chinook in PostgreSQL. |

## A server is a definition plus the runtime

The runtime is the same for every server. What makes a server is its **server definition**: a folder of files you
can review in git, with no code and no passwords.

```
sales-db/
├── eclipselink-mcp.yaml        # descriptor: connection, tools, limits, transport
├── model/eclipselink-orm.xml   # the tables, as EclipseLink dynamic entities
├── queries/*.yaml              # named queries (optional)
├── reports/*.yaml              # named reports (optional)
└── writes/*.yaml               # named write operations (optional, off unless enabled)
```

[Building a server definition](building-a-definition.md) shows how to generate one from your own database.

## Check a definition

`--validate` connects to the database, loads the model, checks every query, report and write operation, prints a
summary, and exits. It exits non-zero on any error, so you can run it in CI.

```sh
export SALES_DB_URL="jdbc:h2:file:$PWD/target/test-db/sales;AUTO_SERVER=TRUE"
export SALES_DB_USER=MCP_READER SALES_DB_PASSWORD=reader

java -jar target/eclipselink-mcp-server-0.1.0-SNAPSHOT.jar --definition samples/sales-db --validate
```

The summary lists each entity with its [kind](entity-kinds.md), the tools that will be served, the pool settings,
and where metrics go. The server checks the same things every time it starts, and refuses to start, with a clear
message, if anything is wrong. Typical causes are a column that no longer exists, a report path that doesn't
resolve, or a write tool on an entity with no optimistic lock.

## Run it

```sh
java -jar target/eclipselink-mcp-server-0.1.0-SNAPSHOT.jar --definition samples/sales-db
```

By default the server speaks MCP over stdio, so an MCP client starts it as a child process. Logs and audit lines
go to stderr, because stdout carries MCP messages. The server stops when the client closes its input (stdin), which
is how MCP clients end a stdio server, so no Java process is left holding the database.

| Option | Effect |
|---|---|
| `--definition <dir>` | The server definition (required) |
| `--validate` | Check and exit |
| `--transport stdio\|http` | Overrides the descriptor's transport ([Remote HTTP with OAuth](remote-http-oauth.md)) |
| `--port <n>` | HTTP port |
| `--drivers <dir\|jar>` | JDBC driver JAR, or a folder of them, when the definition has no `drivers/` folder ([Connections](connections-and-monitoring.md#jdbc-drivers)) |
| `--writes none\|definition` | `none` serves the definition read-only, even if it enables writes. The default is `definition` |
| `--allow-changes true\|false` | The same as `--writes definition` or `none`: what a desktop bundle's *Allow changes* setting passes ([packaging](packaging.md)) |

## Connect Claude

Add the server to the `mcpServers` section of Claude Desktop's or Claude Code's configuration:

```json
{
  "mcpServers": {
    "sales-db": {
      "command": "java",
      "args": ["-jar", "/path/to/eclipselink-mcp-server-0.1.0-SNAPSHOT.jar",
               "--definition", "/path/to/eclipselink-mcp/samples/sales-db"],
      "env": {
        "SALES_DB_URL": "jdbc:h2:file:/path/to/eclipselink-mcp/target/test-db/sales;AUTO_SERVER=TRUE",
        "SALES_DB_USER": "MCP_READER",
        "SALES_DB_PASSWORD": "reader"
      }
    }
  }
}
```

- Use absolute paths. With a relative or wrong JAR path, the client reports "Unable to access jarfile".
- The `env` block leaves the password in plain text in the client's config file. For a real database, set
  `password: ${file:/Users/me/.secrets/sales-db.pw}` in the descriptor instead, and make that file readable by you
  alone. See [Credentials](connections-and-monitoring.md#credentials).
- Clients may start more than one copy of a server. Claude Desktop starts extra copies for Cowork and Claude Code
  sessions. An embedded H2 file can be opened by one process only, so H2 URLs need `;AUTO_SERVER=TRUE`, which
  lets the copies share it. `init` adds it for you. PostgreSQL and other client/server databases need nothing extra.

Then ask Claude something about the data, for example "Which region had the most sales in September?". It will
use `report_sales_by_region`. The server's generated instructions tell the agent which entities, queries and
reports exist and how to use them.

## What the sample serves

`samples/sales-db` is read-only. It serves:

- the read tools `list_entities`, `describe_entity`, `find_entity` and `query_entities` ([Reading data](reading-data.md));
- `query_order_details`, a named query, plus `report_sales_by_region` and `report_open_orders_by_customer`, two
  named reports ([Named queries and reports](queries-and-reports.md));
- resources describing the model, each entity, each report and each query.

To try writes, run `samples/order-desk` the same way, with the order desk account (`MCP_ORDER_DESK`). See
[Writes and optimistic locking](writes-and-locking.md).

## Next steps

- [Build a definition for your own database](building-a-definition.md), or follow the
  [Chinook walkthrough](../samples/chinook/from-scratch/README.md) first.
- Read the [user guide index](README.md) for the rest of the features.
