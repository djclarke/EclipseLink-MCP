# Getting started

You can run the runtime from a release download ([From a release](#from-a-release); the newest is the pre-release
`{{ release }}`), but the rest of this page starts from a clone of this repository. The clone holds the
runtime's source, the samples, and the design-time skill that generates a server for your own database. You build the
runtime once, then either run a sample or generate your own server, both from the clone.

A second way needs no clone and no Maven build: install only the skills, as a plain skills download for any agent
that supports [Agent Skills](https://agentskills.io) or as a Claude Code plugin, and the skill downloads the released
runtime JAR for you ([Install the skill](building-a-definition.md#install-the-skill)), and generates the server into
your own git repository, one commit per step, with a Maven build that tests and packages it
([Your own repository](your-repository.md)).

## What you need

- Java 21 and Maven 3.9.10 or later (on a Mac: `brew install openjdk@21 maven`).
- Git.
- An MCP client. Any client that can start a stdio server works, for example Claude Desktop, Claude Code, VS Code,
  the [Eclipse Theia IDE](https://theia-ide.org), or [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
  ([Connecting agents and clients](connecting-clients.md)).
- To generate a server for your own database: a coding agent that supports Agent Skills, such as Claude Code, or
  nothing at all if you run the commands yourself ([Building a server definition](building-a-definition.md)).
- For your own database, or the PostgreSQL samples: the database's JDBC driver JAR. Only H2's is bundled.

## Clone and build the runtime

```sh
git clone https://github.com/djclarke/Persidom-MCP.git
cd Persidom-MCP
mvn package
```

This builds the runtime, `target/persidom-mcp-server-0.2.0-SNAPSHOT.jar`, and runs the tests. The other pages
call it `persidom-mcp-server.jar`. Use the full path to the JAR you built.

The tests also create the sample database, an H2 file at `target/test-db/sales` with customers, products, orders
and order lines. It has a read-only account, `MCP_READER`, and an account for the write sample, `MCP_ORDER_DESK`. To
build or reset only the database:

```sh
mvn -Psample-db process-test-resources
```

The runtime is built on EclipseLink 5.0 (Jakarta Persistence 3.2). To try it on EclipseLink 6.0 (Jakarta
Persistence 4.0), which is still in milestones, build with a profile. `eclipselink-6` uses the newest milestone, and
`eclipselink-snapshot` uses a nightly build of EclipseLink's master branch:

```sh
mvn -Peclipselink-6 package
mvn -Peclipselink-snapshot package
```

Builds on 6.0 are for trying it out. Releases are built on 5.0 until EclipseLink 6.0 is released.

### From a release

> **Pre-release.** `{{ release }}` is a pre-release of an incubator project. Pre-releases can still change commands
> and formats, and there is no support.

A release of Persidom MCP is a [GitHub Release](https://github.com/djclarke/Persidom-MCP/releases) with the
runtime JAR, the design-time skills as a zip, the licenses and notices, and a `SHA256SUMS` file. With a release you
need Java 21 or later, but no clone and no Maven:

```sh
curl -LO https://github.com/djclarke/Persidom-MCP/releases/download/v{{ release }}/persidom-mcp-server-{{ release }}.jar
curl -LO https://github.com/djclarke/Persidom-MCP/releases/download/v{{ release }}/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS        # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
java -jar persidom-mcp-server-{{ release }}.jar --help
```

The JAR is the same runtime the other pages call `persidom-mcp-server.jar`. The skills zip
(`persidom-mcp-skills-<version>.zip`) holds one folder per skill, in Agent Skills format, to unzip into your
agent's skills folder (for example `.agents/skills/` or `.claude/skills/`), as
[Install the skill](building-a-definition.md#install-the-skill) shows; there is also a Claude Code plugin. A skill
from a release after `0.1.0-alpha.2` downloads and checks the runtime JAR of its own release, so you don't need to
download the JAR yourself. The runtime is not in any Maven repository: to run it from a Maven build,
install the downloaded JAR into your local repository with `mvn install:install-file`
([how](../RELEASING.md#using-a-release-from-maven)).

## Two ways on

| You want to | Do this |
|---|---|
| See a server working | Carry on with this page, which runs the small H2 sample. The [Chinook](../samples/chinook/README.md) and [AdventureWorks](../samples/adventureworks/README.md) samples are larger, on PostgreSQL. |
| Generate a server for your own database | [Install the skill](building-a-definition.md#install-the-skill) (a skills download or the Claude Code plugin, no clone needed), open your coding agent in your own folder, and ask it to "configure a Persidom MCP server for my database". Or open your agent in the clone: the clone links the [configure-server-from-schema](../skills/configure-server-from-schema/SKILL.md) skill from `.claude/skills/` and `.agents/skills/`, so Claude Code and OpenAI Codex find it with no install; [other agents](building-a-definition.md#use-the-skill) take it from their own skills folder. [Building a server definition](building-a-definition.md) explains the steps, and the [Chinook walkthrough](../samples/chinook/from-scratch/README.md) runs them on stock Chinook in PostgreSQL. |

## A server is a definition plus the runtime

The runtime is the same for every server. What makes a server is its **server definition**: a folder of files you
can review in git, with no code and no passwords.

```
sales-db/
├── persidom.yaml        # descriptor: connection, tools, limits, transport
└── model/
    ├── <Entity>.xml            # each table as an EclipseLink dynamic entity, with its JPQL named queries and reports
    └── <Entity>.<label>_write.yaml   # named write operations (optional, off unless enabled)
```

The definition and the runtime are versioned separately. The descriptor's `apiVersion: persidom/v1` names the
definition's format, and the runtime refuses a format it does not know. A definition does not yet name the runtime
release it was tested with, so it runs on whichever runtime JAR starts it: run it with the build you tested, or
[package](packaging.md) it, which bundles that runtime and records its checksum. In your own repository, the
[build file](your-repository.md#4-test-and-package-with-maven) pins the release and checks its checksum. Pinning
the release in the definition itself is proposed on the
[roadmap](../design/roadmap.md#definition-repositories-spec-server-definition-36)
(D7, D8).

[Building a server definition](building-a-definition.md) shows how to generate one from your own database.

## Check a definition

`--validate` connects to the database, loads the model, checks every query, report and write operation, prints a
summary, and exits. It exits non-zero on any error, so you can run it in CI.

```sh
export SALES_DB_URL="jdbc:h2:file:$PWD/target/test-db/sales;AUTO_SERVER=TRUE"
export SALES_DB_USER=MCP_READER SALES_DB_PASSWORD=reader

java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar --definition samples/sales-db --validate
```

The summary lists each entity with its [kind](entity-kinds.md), the tools that will be served, the pool settings,
and where metrics go. The server checks the same things every time it starts, and refuses to start, with a clear
message, if anything is wrong. Typical causes are a column that no longer exists, a report path that doesn't
resolve, or a write tool on an entity with no optimistic lock.

## Run it

```sh
java -jar target/persidom-mcp-server-0.2.0-SNAPSHOT.jar --definition samples/sales-db
```

By default the server speaks MCP over stdio, so an MCP client starts it as a child process. Logs and audit lines
go to stderr, because stdout carries MCP messages. The server stops when the client closes its input (stdin), which
is how MCP clients end a stdio server, so no Java process is left holding the database.

| Option | Effect |
|---|---|
| `--definition <dir>` | The server definition (required) |
| `--validate` | Check and exit |
| `--test [<test>...]` | Run the definition's tests and exit; `--test-report <dir>` writes JUnit XML, and `--writes none` runs only the read tests ([Testing a definition](testing-a-definition.md)) |
| `--transport stdio\|http` | Overrides the descriptor's transport ([Remote HTTP with OAuth](remote-http-oauth.md)) |
| `--port <n>` | HTTP port |
| `--drivers <dir\|jar>` | JDBC driver JAR, or a folder of them, when the definition has no `drivers/` folder ([Connections](connections-and-monitoring.md#jdbc-drivers)) |
| `--writes none\|definition` | `none` serves the definition read-only, even if it enables writes. The default is `definition` |
| `--allow-changes true\|false` | The same as `--writes definition` or `none`: what a desktop bundle's *Allow changes* setting passes ([packaging](packaging.md)) |

## Connect an MCP client

An MCP client starts the server with `java`, the JAR and the definition, and passes the connection settings as
environment variables. In Claude Desktop and Claude Code, that is an entry in the `mcpServers` section of their
configuration:

```json
{
  "mcpServers": {
    "sales-db": {
      "command": "java",
      "args": ["-jar", "/path/to/persidom-mcp-server-0.2.0-SNAPSHOT.jar",
               "--definition", "/path/to/Persidom-MCP/samples/sales-db"],
      "env": {
        "SALES_DB_URL": "jdbc:h2:file:/path/to/Persidom-MCP/target/test-db/sales;AUTO_SERVER=TRUE",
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
- Other clients take the same command, arguments and environment in their own settings. VS Code, Eclipse Theia
  and your own agent are covered in [Connecting agents and clients](connecting-clients.md).
- Clients may start more than one copy of a server. Claude Desktop, for example, starts extra copies for Cowork and Claude Code
  sessions. An embedded H2 file can be opened by one process only, so H2 URLs need `;AUTO_SERVER=TRUE`, which
  lets the copies share it. `init` adds it for you. PostgreSQL and other client/server databases need nothing extra.

Then ask the agent something about the data, for example "Which region had the most sales in September?". It will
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
