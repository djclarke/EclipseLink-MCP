# Persidom MCP user guide

*Dynamic, codeless MCP for any relational database, built on EclipseLink™.*

These pages explain how to build, run and use a [Persidom MCP](../README.md) server. They cover only what is
built today. Persidom MCP is an incubator project, independent and not an official Eclipse Foundation or
EclipseLink project, so formats and tool names can still change between commits.

The name comes from **persistent domain**, after the Jakarta Persistence definition of an entity as "a lightweight
persistent domain object". Agents work with your mapped domain entities rather than raw tables, so the server can
enforce the model's rules itself: [caching by entity kind](entity-kinds.md), [multitenancy](multitenancy.md),
[optimistic locking](writes-and-locking.md), [ownership](building-a-definition.md#ownership-what-a-delete-takes-with-it)
and [change history](history-and-as-of.md).

The pages are written for the people who set up a server (data owners, DBAs, developers) and for anyone who wants
to know what an agent can and cannot do with it. The precise rules for implementers are in
[server-definition.md](../design/server-definition.md), and each page links to the sections it summarizes.

## Start here

| Page | What it covers |
|---|---|
| [Getting started](getting-started.md) | Clone and build, then run a sample or generate your own server; connect an MCP client, and check a definition with `--validate` |
| [Building a server definition](building-a-definition.md) | Generate a definition from a database with `init`, refine it with `edit`, choose how creates get keys, preview tools with `call`, and the design-time skill that drives the loop |
| [Testing a definition](testing-a-definition.md) | Tests in `tests/*.yaml` that call tools and check the JSON agents get, run with `--test` (each rolled back), with JUnit XML for CI |
| [Your own repository](your-repository.md) | Check what your machine needs (`check`), generate into your own git repository on its own branch with one commit per accepted step (`repo start`, `repo commit`, `repo create`), and test and package with Maven (`repo build-file`) |

## Using a server

| Page | What it covers |
|---|---|
| [Reading data](reading-data.md) | The read tools (`list_entities`, `describe_entity`, `find_entity`, `query_entities`), filters, paging, `refresh`, resources, and the number and date formats |
| [Named queries and reports](queries-and-reports.md) | Use-case tools with a fixed shape: `query_<name>` for nested entities, `report_<name>` for aggregates |
| [Entity kinds](entity-kinds.md) | Reference, external and writable entities: what the server caches and what agents may change |
| [Multitenancy](multitenancy.md) | Data that belongs to tenants: a tenant column or a table per tenant, shared entities, and where the tenant comes from |
| [Writes and optimistic locking](writes-and-locking.md) | Opt-in named write tools, the lock choices, and what to do on a `CONFLICT` |
| [Row history and as-of reads](history-and-as-of.md) | Keeping every version of a row, `entity_history`, and reading data as it was at a time |
| [Audit log and change records](audit.md) | The JSON audit line per call, masking with `edit audit`, and change records in the database |

## Running a server for others

| Page | What it covers |
|---|---|
| [Packaging a server for others](packaging.md) | `package`: a bundled JAR, a desktop bundle (`.mcpb`) with its own Java runtime, or a container image; install-time settings and what a package holds |
| [Connecting agents and clients](connecting-clients.md) | stdio or streamable HTTP; which package fits Claude Desktop, Claude Code, a Claude custom connector, VS Code, Eclipse Theia or your own agent; and what works today |
| [Remote HTTP with OAuth](remote-http-oauth.md) | Streamable HTTP on Jetty, JWT access tokens, read and write access by token, and the Keycloak sample |
| [Connections, pool and monitoring](connections-and-monitoring.md) | JDBC drivers, credentials, the connection pool and `BUSY`, health checks, and OpenTelemetry metrics |
| [Load testing](load-testing.md) | Many agents against a server: call times as load rises, `BUSY`, and heap and GC per call |

## Not built yet

These are specified or proposed but not available. Don't rely on them yet:

- **Prompts and completions:** `prompts/*.md` and the built-in `explore_data` prompt ([spec 4.5](../design/server-definition.md#45-prompts)).
- **The tenant from each caller's token** (`tenancy.claim`, roadmap K4); [multitenancy](multitenancy.md) with one tenant per process is built.
- **Packaging extras:** a runtime linked with a JDK's `jlink` (`--jdk`), a subset of writes (`--writes Order:update`)
  The `package` command itself is built ([packaging](packaging.md)), and the runtime JAR is released
  ([From a release](getting-started.md#from-a-release)).
- **MOXy JSON bindings:** JSON follows the mappings' default shape, and `model.bindings` is rejected.
- **Oracle-specific features** such as VPD multitenancy, Flashback as-of reads, change notification and RAC failover. EclipseLink
  supports them and Persidom MCP can, but they are not built yet. See the
  [roadmap](../design/roadmap.md#oracle-specific-features-spec-server-definition-29), and [open an issue](https://github.com/djclarke/Persidom-MCP/issues) to ask for one.
- **Per-caller security** (row filters, field visibility): any caller can read what the server's database account can read.

What is still being decided is in [open-questions.md](../design/open-questions.md), and what has been decided, with dates and
reasons, is in [decisions.md](../design/decisions.md). Planned work is in the [roadmap](../design/roadmap.md). These
specs and plans live in the repository's [design folder](../design/README.md), not in this guide.

EclipseLink™ is a trademark of the Eclipse Foundation, Inc. Persidom MCP is not endorsed by or affiliated with the
Eclipse Foundation. See [NOTICE.md](../NOTICE.md).
