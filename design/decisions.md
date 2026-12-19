# Decisions

Settled design decisions, with the date and the reason. Questions that are still open, or only proposed, are in
[open-questions.md](open-questions.md).

Each entry keeps the number it had when it was raised, so older references still resolve: **Q** numbers come from the
original open-questions list (so "open question 13" is [Q13](#q13-connection-pooling)), and **S** numbers come from
the list of open decisions that used to be section 8 of [server-definition.md](server-definition.md). When a question
is settled, move it here with its date and reason.

## Stack

### Q1. MCP library

*Decided 2026-11-23.* The official MCP Java SDK ([modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk))
core module, without Spring, in the runtime.

Why: it is the reference implementation, tracks the spec (stdio, streamable HTTP, OAuth) and is plain Java. Spring AI
MCP (e.g. a Spring Boot starter) and the Quarkus MCP server extension are possible later adapters, not the base.
LangChain4j is mainly client-side and is not used.

### Q2. Java and build

*Decided 2026-11-23.* Java 21 and Maven.

### Q3. EclipseLink version

*Decided 2026-11-23.* The latest 5.0.x release (5.0.2 in the POC), not 6.0.0-SNAPSHOT.

*Added 2026-12-18 ([#139](https://github.com/djclarke/Persidom-MCP/issues/139)).* 5.0.x stays the default until
EclipseLink 6.0 is released, but the runtime also builds and tests on 6.0 (Jakarta Persistence 4.0): Maven profiles
`eclipselink-6` (newest milestone, 6.0.0-M1) and `eclipselink-snapshot` (master), and an advisory CI job on the
milestone. The only change 6.0 needed was to stop implementing `PersistenceUnitInfo` ourselves (JPA 4 changes the
interface) and use EclipseLink's `SEPersistenceUnitInfo`, which suits both. Roadmap
[E1 to E4](roadmap.md#eclipselink-versions).

### Q4. Transport for milestone 1

*Decided 2026-11-23.* stdio first; streamable HTTP and OAuth in a later milestone. That milestone is now built (see S11).

### Q4a. Module layout

*As built for the POC.* One Maven module, with model building, JSON, query and tools in separate packages so a split
stays easy.

### S3. JDBC drivers shipped with the runtime

*Decided 2026-11-23.* H2 only; other drivers come from a drivers directory
([server-definition 3.3](server-definition.md)).

Why: keeps the runtime small and avoids redistributing drivers with their own licences.

### S4. Packaging (`package` command)

*Decided 2026-11-25.* Packaging follows the POC. `package` builds a bundled JAR, a desktop bundle (`.mcpb`) or a
container image, for the data owner. The default Java runtime is the unmodified Eclipse Temurin JRE 21 per named
target, overridable with `--jdk` or `--runtime`. No GraalVM. The definition's writes are a ceiling that install-time
settings can only narrow, and are off by default in a bundle ([server-definition 3.5](server-definition.md)).

## Model

### Q5. Sample database

*Decided 2026-11-23.* A small Orders/Customers/Products/OrderLine schema on H2, created by the Maven test harness
(`mvn test` builds it at `target/test-db/sales`, with a read-only `MCP_READER` account). Later samples (Chinook,
AdventureWorks) use PostgreSQL, keeping to free database servers.

### Q6. Model source

*Decided 2026-11-23.* Generated dynamic entities only (codeless). Persistence units with static entities, and an
embeddable library, are deferred.

### Q7. Override format

*Decided 2026-11-23.* `eclipselink-orm.xml` for mappings, plus MOXy external bindings (`eclipselink-oxm.xml`) holding
JSON overrides only. No separate YAML/JSON model config. The design-time skill changes the ORM file only through
`edit` operations, which are validated against the database ([server-definition 2.2, 7.5](server-definition.md)).

Why: the design-time session works with EclipseLink's own formats, so what the skill saves is exactly what the runtime
loads, with nothing to translate.

### M. One mapping file per entity

*Decided 2026-12-17 (Doug: "stay with xml but in the model folder we have an xml file per entity type").* The model
stays EclipseLink ORM XML (Q7), but as one file per entity: `model/<Entity>.xml`, each a complete `<entity-mappings>`
with its own `<package>`. `model.mappings` names the folder, and every `*.xml` file in it is a mapping file, read in
name order, so the descriptor lists nothing. There is no common file: `<package>` is the only shared setting, and
shared metadata such as sequence generators or converters can go in a file of its own in the folder when it is
needed. `init` and the samples write the folder; `edit` writes only the files it changes, renames the file of a
renamed entity and deletes the file of a removed one. A `model.mappings` that names one file still loads, for
definitions written before this.

Why: a definition lives in git, and the skill commits each step (decision R). With one file per entity, a step's diff
and a reviewer's attention land on the entities it changed, and two people changing different entities do not
conflict. EclipseLink reads several mapping files in one persistence unit natively, so the runtime needs no custom
metadata source. Listing the files in the descriptor was left out because it is one more thing to keep in step.

### E. Entity kinds write their EclipseLink settings into the mapping file

*Decided 2026-12-18 (Doug: "the skills should still speak of kind and enforce rules but the configs generated should
be complete and customizable").* An entity's kind stays the `mcp.kind` property, and skills, docs and `edit` keep
speaking of kinds and enforcing their rules. The EclipseLink settings that make a kind work are written into the
entity's mapping file next to it: `read-only="true"` on `reference` and `external` entities, and `<cache>` with
`isolation="SHARED" type="FULL"` (and `<expiry>` from `--ttl`) for `reference`, `isolation="ISOLATED"` for the
others. `init` writes every entity as `external` this way, `edit set-kind` rewrites the settings, and `persidom
migrate` adds them to older files with text edits that keep each file's layout.

At startup the runtime no longer applies them: it checks them. The kind fixes only whether the entity is read-only,
whether its cache is shared, and that only a `reference` entity expires; a mapping that breaks that is refused with
the `set-kind` command that fixes it. Everything else in `<cache>` (type, size, expiry, time of day) is the user's to
tune. A mapping that states none of the settings, from before this or written by hand, still gets its kind's settings
applied, with a warning that names `persidom migrate`, so existing definitions keep running. `set-kind` also carries
entities locked through an entity with it into and out of `writable`, so a lock-through line's file never contradicts
its order's. The persistence unit sets no shared-cache default (shared cache mode `UNSPECIFIED`), since EclipseLink
would let it override every entity's own `<cache>`.

Why: with the move to plain EclipseLink files (M, S24), a file that hid its caching and read-only behaviour in a
customizer could not be read or tuned as EclipseLink configuration. Checking rather than applying keeps the kind's
guarantees (no stale rows for `external` and `writable`, no writes to read-only entities) without taking the rest of
the cache configuration away from the user. Gap-filling instead of refusing keeps definitions from 0.1.0-alpha.4 and
earlier running until they are migrated.

### S16. Relationship mapping defaults and ownership

*Decided 2026-12-12 (Doug).* Schema mapping stays simple: the best possible defaults, with explicit options for the
corner cases. Every foreign key is mapped on its owning side, as one-to-one when its columns are unique and
many-to-one otherwise. The inverse one-to-many is mapped only when its size stays reasonable and it has business
value, such as an order's lines, which are shown with the order; bidirectional mappings are not the default. Rows that
depend on their parent are owned: deleting an order deletes its lines, and never its customer or products. Cascades
follow owned collections only, never a to-one. Details: [server-definition 2.11](server-definition.md#211-relationships-ownership-and-order).

Why: collections enlarge results and loads, and make the entity kind and tenancy rules harder to meet; agents can
always reach children with a filtered query. A delete that followed a to-one would remove rows that other rows share.

### S17. Ordered collections renumber as ordinary updates

*Decided 2026-12-13 (Doug chose a real playlist order for the read-write Chinook sample).* A collection whose rows
have a place keeps it in an integer column of the rows, 0 for the first, named by `mcp.position` on the
`one-to-many` (`edit ordered`). Writes that add, move or remove a row renumber the others in the same transaction,
as ordinary updates. The Chinook sample adds `playlist_track.position`, numbered by track id for the shipped
playlists, and every change the sample makes to upstream Chinook is listed in its README, which a test keeps
complete. Details: [server-definition 2.11](server-definition.md#211-relationships-ownership-and-order).

Why not EclipseLink's `<order-column>`: EclipseLink 5.0 fails to process it on a VIRTUAL entity (a
`NullPointerException` in `OrderColumnMetadata.process`, which asks the attribute's Java class whether it is a
list), and it renumbers rows with its own `UPDATE` statements, which row history does not record. Ordinary updates
are locked, kept in history and recorded like any other change.

### S24. Named queries and reports are JPQL in the entity's mapping file

*Decided 2026-12-18 (Doug); built 2026-12-18 ([#129](https://github.com/djclarke/Persidom-MCP/issues/129), roadmap
J1 to J4 and J6).* A named query or named report is a standard `<named-query>` in its root entity's mapping file
(`model/<Entity>.xml`), written in JPQL. A query that selects an entity becomes `query_<name>`, with its JSON shape
and load plan from the `<named-entity-graph>` of the same name (or one an `mcp.graph` hint names; EclipseLink 5.0.2
refuses a graph name in the standard `jakarta.persistence.loadgraph` hint at login, found while building it). A query with
a scalar or aggregate select becomes `report_<name>`, with its `AS` result variables as column names. What only MCP
needs (a title, parameter descriptions, optional parameters, a tool-name override) goes in `mcp.*` hints on the
query, like the `mcp.*` properties on entities. **Every named query in the model is exposed as a tool**: putting a query in a mapping file is the conscious decision to publish it, and `--validate` lists each one with its tool name for review. There is no opt-out for now (roadmap J5). The `queries/` and `reports/` folders and their YAML grammar go away.
Named write operations stay YAML, since a JPQL update or delete bypasses locking, the cache and row history, but
move into `model/` beside their entity ([S25](#s25-named-writes-live-beside-their-entity-in-model)). Details: [server-definition 2.12](server-definition.md#212-named-queries-and-reports-in-jpql).

Why: writing a query already needs the mapped model, so the query belongs with its entity rather than in a separate
folder, and JPQL is the standard, documented query language for that model. A project-specific YAML grammar is one
more thing for users to learn and for us to maintain, and it can never express all of JPQL (subqueries, functions,
`CASE`). The YAML format was never weighed against `<named-query>`: reports were specified as YAML on 2026-11-23 and
named queries followed. The concern behind requirement FR-13 (no JPQL built from caller input) does not apply, because
the query text is written by the data owner at design time and callers only pass parameter values.

### S25. Named writes live beside their entity in `model/`

*Decided 2026-12-18 (Doug); not built yet ([#129](https://github.com/djclarke/Persidom-MCP/issues/129), roadmap J6).*
A named write operation stays a YAML file, one per write, but it moves from `writes/` into `model/`, named for its
root entity plus a short label, with a `_write.yaml` suffix: `model/Customer.contact_write.yaml` next to
`model/Customer.xml`. The root entity comes from the file name (before the first dot), so the file needs no `root`
(if it states one, it must match). The tool name is the file's required `name` (`update_customer_contact`): MCP tool
names are global and agents see them without the entity, so the tool name stays descriptive while the file name stays
short. The format is otherwise unchanged ([server-definition
2.7](server-definition.md#27-named-write-operations-writesyaml)), including `condition` in the structured filter
grammar, which `query_entities` keeps for caller input. `edit rename-entity` renames the entity's write files too.
The `writes/` folder goes away, so `model/` holds everything that belongs to an entity.

Why: separate folders for things that belong to one entity are awkward, and writing any of them needs the entity's
mapping. A write's contract (`set`, `fixed`, `copy`, `items`, `sum`, `recompute`, `condition`, `locking`) has no
equivalent in JPA or ORM XML, so it stays in its own readable format, and the suffix makes clear which files are
writes rather than mappings.

## Security and data access

### S18. Many-to-many for link tables is one way, and the user picks the side

*Decided 2026-12-14 (Doug).* A link table of foreign keys only can be hidden behind a `many-to-many`. Most are
navigated in one direction, so the mapping is unidirectional, and the direction is identified with the user:
`relationships` recommends the side from row counts (the small side with fewer links per parent), and the skill
asks the user to confirm it before `edit many-to-many`. Details: [server-definition 2.11](server-definition.md#211-relationships-ownership-and-order).

Why: a two-way mapping doubles what agents see and what the kind and tenancy rules must allow, for a direction
rarely used; the data suggests a direction but only the user knows which side agents start from.

### C10. A secret file others can read stops the server

*Decided 2026-12-19 (Doug).* On a POSIX file system, a `${file:...}` secret that its group or other users can read
is refused: the server, `--validate` and the other commands that read the definition stop, naming the file and its
permissions (never its content). There is no opt-out setting; container deployments set the mount's mode instead
(Kubernetes `defaultMode: 0400`, Docker swarm `mode: 0400`). The check is skipped where there are no POSIX
permissions (Windows). Details: [secret file permissions](../docs/connections-and-monitoring.md#secret-file-permissions).

Why: a warning is easy to miss in startup logs, and for a credential the safe default is to refuse, as `ssh` does
for a private key. An opt-out was considered and rejected: the stock container defaults (`0644`, `0444`) can all be
fixed by setting the mode or, for a non-root pod on Kubernetes (where `fsGroup` adds group read), by passing the
secret as an environment variable or copying it in an init container.

### Q11. Caching

*Decided 2026-11-25.* Only `reference` entities (read-only, shared across tenants, never multitenant) use the shared
cache. `external` entities (changed by back-end systems) are read from the database on every call, and writable
entities are never shared-cached ([requirements 4.11](requirements.md), [server-definition 2.8, 5.6](server-definition.md)).

Why: data changed outside the server must not be served stale, and several server instances can write concurrently.

How caching works with per-caller row filters is part of the security model, which is still open
([Q9, Q10](open-questions.md#security-model)).

### Q13. Connection pooling

*Decided 2026-11-23.* EclipseLink's internal pool for milestone 1, with a config switch to an external `DataSource`
(e.g. HikariCP) for the HTTP/multi-user milestone (see NFR-6).

*Extended 2026-12-10* (Doug asked for pool settings for shared HTTP deployments): pool sizes and the wait for a free
connection are set in `connection.pool` (`min`, `max`, `waitSeconds`), with defaults by transport (stdio 1/4/30s, HTTP
2/10/10s). The runtime admits at most `max` tool calls to the database at once and answers `BUSY` when none comes
free in time, because EclipseLink's internal pool waits without limit. The external `DataSource` stays later work
(roadmap M4). Until this change the configured `min` and `max` were not applied (the property names lacked the
`eclipselink.connection-pool.` prefix), so every deployment ran EclipseLink's default pool of 32 connections
([server-definition 5.6](server-definition.md)).

Why: an HTTP deployment shares one pool across all callers, and an agent needs a clear, prompt error it can act on,
not a call that hangs. The database's connection limit, not the number of clients, sizes the pool.

*Changed 2026-12-19* (the first load test, roadmap M5): over HTTP, `min` now defaults to `max`, so the HTTP defaults
are 10/10/10s and a server keeps every connection open. With `min` 2 the AdventureWorks sample stopped scaling at about
135 calls per second, with calls taking 28 seconds and the server's health check timing out: EclipseLink's pool opens
each connection above `min` while it holds the pool's lock, and closes it after the call, so under load every call
waits in line to connect. With `min` 10 the same server answered 490 calls per second at a p95 of 11 ms. The
connections a server may hold are already reserved by `max` when the database is sized, so keeping them open costs
only idle sessions. stdio keeps `min` 1, because one agent rarely runs calls in parallel. A configured `min` still
wins.

### S15. Performance monitoring

*Decided 2026-12-10 (Doug chose OpenTelemetry); built 2026-12-10.* Metrics through the OpenTelemetry Java API and SDK,
off by default: a Prometheus endpoint on its own port, or OTLP over HTTP to a collector. Tool call duration and errors
per tool, pool use, wait time and `BUSY` refusals, and database time per entity from an EclipseLink `SessionProfiler`,
with slow queries logged without SQL ([server-definition 5.5.1](server-definition.md)).

Why: MicroProfile 7.0 replaced MicroProfile Metrics with MicroProfile Telemetry, which is OpenTelemetry, and
MicroProfile needs a CDI runtime this server does not have; OpenTelemetry is the Eclipse-aligned route that works on
plain Jetty. Micrometer was the alternative.

### S26. Load test tool

*Decided 2026-12-18 (Doug).* The load harness (roadmap W1 to W7) uses the Eclipse Jetty team's
[Jetty Load Generator](https://github.com/jetty-project/jetty-load-generator) (EPL-2.0 or Apache 2.0), with a small
agent layer of our own: each simulated agent is a loop on Jetty's `HttpClient` that gets its token, follows a tool
sequence from the sample's `SCENARIOS.md` (the next call depending on the last answer, such as the re-read after a
`CONFLICT`), and records response times into the same HdrHistogram recorders. Runs are watched in the sample's Grafana
dashboard and the server's own metrics (M2, M8); the harness has no HTML report of its own. It is a test-only module
that never ships. Load tests run on demand, not in CI, for now (Doug, 2026-12-18). Eclipse Memory Analyzer and Eclipse Jifa read heap dumps and GC logs from the soak test (W5).

Why: it is Eclipse-first and fully open source, and it is built on the same Jetty the runtime already uses, so it adds
no new stack. It sends requests at a fixed rate whatever the server's speed, which suits throughput and
hostile-traffic runs. The alternatives: Gatling (engine Apache 2.0, but its HTML report module has its own license
that forbids modification or reuse, so it is not open source); Apache JMeter through JMeter Java DSL (all Apache 2.0,
but a second stack, and JMeter's releases are slow); Grafana k6 (AGPL-3.0, JavaScript). The Eclipse Foundation's own
load testing project, TPTP, was archived years ago. Virtual users share a few Keycloak users per workload profile, with tokens refreshed
before they expire, rather than one Keycloak user each (Doug, 2026-12-18: shared is fine for load testing).

### Q13a. Multi-caller database identity

*Decided for now, 2026-11-23.* One shared database account; any authenticated user can read whatever that account can
access ([requirements 5.0](requirements.md)). Per-caller identity or policy is deferred to the security model.

### Q19. Database-specific features

*Decided 2026-12-12.* The first releases use only features that work on every supported database, and samples use
free databases such as PostgreSQL. Oracle-specific features that EclipseLink supports (VPD multitenancy, Flashback,
change notification, PL/SQL types, proxy authentication, RAC failover) are not excluded: Persidom MCP can support them, they are
listed on the [roadmap](roadmap.md#oracle-specific-features-spec-server-definition-29) as "on request", and the user
guide says where each would fit and asks users to request what they need. A mapping that uses one is refused with a
message, never half-supported.

### S11. HTTP and OAuth

*Decided 2026-11-25; built 2026-12-10.* Stateless streamable HTTP on Eclipse Jetty. An OAuth 2.1 resource server with
JWT validation by Nimbus JOSE+JWT and audience = `publicUrl`. One shared account, and any authenticated caller reads;
writes need a write scope (or a configured claim) per caller. Writable entities are never shared-cached. A Keycloak
sample gives a minimal OAuth setup ([server-definition 5.4, 5.6](server-definition.md)).

Why: stateless HTTP lets several instances share a load balancer. Nimbus is used because there is no Eclipse JWT
library.

### S12 (part). Shared entities in a multitenant definition

*Decided 2026-11-25.* Shared (non-tenant) entities are read-only in a multitenant definition. The rest of the entity
kinds and multitenancy design is proposed ([S12](open-questions.md#s12-entity-kinds-and-multitenancy)).

*Decided 2026-12-12.* The design-time skill asks once, up front, whether the database is multitenant. If it is not,
no entity gets a tenancy question. If it is, the skill asks once how the database keeps tenants apart, since a
database almost always uses one mechanism for all its tenant tables while some entities are shared by every tenant,
and then asks per entity only whether it belongs to a tenant. Mixing mechanisms in one model still works, with a
warning. Built in K3 ([multitenancy](../docs/multitenancy.md)).

### S28. Wallet: OpenBao, reached through Vault's API

*Decided 2026-12-19 (Doug), roadmap C7 and C12 ([#163](https://github.com/djclarke/Persidom-MCP/issues/163)), spec 5.3.2.* The wallet that the Compose samples run, and that `${openbao:...}` reads from, is
[OpenBao](https://openbao.org). The same resolver reads HashiCorp Vault, since the API is the same. Azure Key Vault, AWS, GCP and OCI
have their own APIs, so each is its own resolver scheme behind the same `SecretResolver` interface (C3 to C6): a definition
changes only the scheme in its references. **Eclipse ecosystem first.** The Eclipse Foundation has no secrets server
project. Eclipse projects that need one plug into an outside server through a vault interface: the Eclipse
Dataspace Components and Eclipse Tractus-X connectors ship HashiCorp Vault and Azure Key Vault variants. So the
Eclipse-aligned choice is a server with Vault's HTTP API, which is what those projects already speak, under an OSI
licence.

**What it adds, and its licence.** OpenBao is not a library dependency: the runtime JAR gains no code from it,
only HTTP calls made with the JDK's own client. It is a container image that the AdventureWorks HTTP sample pulls,
so it is listed in `samples/NOTICE.md` and the sample's *Sources and licences* table, not in the root `NOTICE.md`.
MPL-2.0 is a file-level copyleft that applies only to OpenBao's own files if someone modifies and redistributes
them; running it as a separate container puts no terms on Persidom's code.

| Option | Licence | Containers | Notes |
|---|---|---|---|

| Option | Licence | Containers | Notes |
|---|---|---|---|
| **OpenBao** (proposed) | MPL-2.0 (OSI) | 1 | Linux Foundation (OpenSSF) fork of Vault; 2.6 released August 2026. Vault's HTTP API, so one resolver serves both. Database secrets engine for later short-lived logins (C13). |
| HashiCorp Vault | BSL 1.1 since 2023 (not OSI) | 1 | The best known. Rejected as the sample's wallet for its licence, as Gatling's report module was; still readable through the same resolver. |
| Infisical | MIT core, enterprise directory under its own licence | 3 (with PostgreSQL and Redis) | Friendly UI; own API, so a second resolver. |
| CyberArk Conjur OSS | LGPL-3.0 | 2 (with PostgreSQL) | Heavier; own API. |

Still open: whether the HTTP sample uses OpenBao by default (proposed: yes, since showing it is the point) or only
under a Compose profile; and the scheme name (proposed: `openbao`, after the product the samples test against, rather
than `vault`).

### S29. Windows Credential Manager without JNA

*Decided 2026-12-19 (Doug: no JNA for now), roadmap C1 ([#162](https://github.com/djclarke/Persidom-MCP/issues/162)).* The `keychain` resolver (roadmap C1, spec 5.3.1) needs a way to call Windows'
`CredReadW` and `CredWriteW`; macOS and Linux use tools that ship with the OS and add nothing. Options:

| Option | Licence | Adds to the runtime JAR | Notes |
|---|---|---|---|
| **PowerShell calling `CredReadW` through .NET P/Invoke** (proposed) | Part of Windows | Nothing | Same pattern as macOS and Linux: an OS tool, value on standard output. About a second at startup to compile the small inline type. |
| JNA | Apache-2.0 or LGPL-2.1 (dual; we would use Apache-2.0) | About 2 MB | Already in Eclipse Orbit and used by the Eclipse IDE, so it has passed Eclipse IP review. A real shipped dependency, listed in the root `NOTICE.md`. |
| Java's Foreign Function and Memory API | Part of the JDK | Nothing | Final only from Java 22; the runtime targets Java 21, where it is a preview. Revisit when the baseline moves. |

Decision: PowerShell now, so the runtime gains no dependency; FFM when the Java baseline allows. JNA only if PowerShell proves unworkable, and then after a new licence discussion.

## Scope

### Q15. Report queries in milestone 1

*Decided 2026-11-23.* Named reports only; no ad hoc reports from MCP callers ([requirements 4.5](requirements.md)).

### Q16. XML output

*Decided 2026-12-10.* JSON only for now. Bindings and tool output focus on JSON; XML output is deferred
([requirements 4.2](requirements.md)).

Why: MCP clients work with JSON, and nothing built or planned needs XML yet.

### Q17 and S10. Writes

*Decided 2026-11-23.* Read-only by default. Writes are opt-in named write operations in `writes/`, enabled per entity
and action in `tools.writes`, with required optimistic locking ([requirements 4.10](requirements.md),
[server-definition 2.7, 4.9](server-definition.md)). There are no generic write tools. Approval relies on MCP clients
confirming tools annotated as destructive; server-side elicitation is later work.

On a lock conflict the tool tells the agent to re-read with a refresh that bypasses the cache, then decide with the
user whether the change is a duplicate, still applies, or conflicts; never a blind retry.

### S14. Locking for tables without a version column

*Decided 2026-12-10.* Prefer EclipseLink changed-attributes (field) locking over `locking: none`. The preference order
the design-time skill follows is: a version column, then locking through a parent, then changed-attributes locking,
and `locking: none` only as a last resort. Write tools on such entities take the `expected` values the agent read
([server-definition 4.9](server-definition.md)). Built 2026-12-10 (roadmap L1): the lock is EclipseLink's own
`<optimistic-locking type="CHANGED_COLUMNS"/>` in the mappings, not a project property, and a delete under it reads
the row `FOR UPDATE`, since EclipseLink's changed-fields policy adds no old values to a `DELETE`.

Why: last write wins is not acceptable for agent writes when a safer option exists.

### S13. Change history and change records

*Decided 2026-12-04.* Change history and change records are written in the same database (a separate schema is fine)
and the same local transaction as the change, never through XA or distributed JTA. A separate store is fed after commit
from the change table. Generation skills require optimistic locking on every writable entity and recommend history
tables for compliance evidence ([server-definition 2.10](server-definition.md)).

*Decided 2026-12-10; built (PR #33).* Change records hold attribute names, with old and new values only for attributes
marked `values` and never for `confidential` ones. Audit lines mask every argument value unless its attribute may be
logged (the stricter of the two options).

Why: one local transaction keeps the change and its record consistent without XA, and names-only records keep
sensitive values out of the audit trail.

*Decided 2026-12-10; built.* Row history is kept by EclipseLink's `HistoryPolicy`, turned on per entity with the
descriptor property `mcp.history` (`edit history`), which names the history table (any schema of the same database).
The runtime applies the policy before login, since history is not expressible in ORM XML. Each history row holds
the mapped columns plus `row_start` and `row_end`, written in the same transaction as the change; the times are the
database's clock, read on the write's connection, so several stateless instances agree on the order of changes. An
entity locked through another needs history on the lock holder too. Startup fails while a history table or column is
missing and prints the DDL and grants for the DBA, including a first version of every existing row. The Chinook
sample keeps history for every entity agents change. How versions are closed is
[S13a](#s13a-closing-versions-in-row-history).

Why: `HistoryPolicy` is EclipseLink's own, so the same tables later serve as-of reads (`AsOfClause`) on the same
connection, and values stay in the database under its grants, which keeps change records to attribute names.

### S13a. Closing versions in row history

*Decided 2026-12-11 (Doug).* `HistoryPolicy` closes a version by setting `row_end` on its open row, so the server's
account may insert into history tables and update `row_end` alone: a column grant (`GRANT UPDATE (row_end)`) on
PostgreSQL, plus a trigger, as in the Chinook sample, that refuses to change a row whose `row_end` is already set.
FR-67's "insert, never update" reads "insert, and update `row_end` alone". H2 has no column grants, so the startup
warning fires there.

Why: an insert-only history would not be `HistoryPolicy` and would lose as-of reads; the column grant and trigger
keep closed versions unchangeable.

### S13b. Row history keeps every attribute

*Decided 2026-12-11 (Doug).* Row history keeps every mapped attribute, including those marked `confidential`
(`edit audit`). Whoever reads history (auditors, `entity_history`, `asOf` reads) applies the data protection policies
that govern that data. `confidential` still keeps values out of logs and change records.

Why: history is evidence of what a row was. Leaving attributes out made as-of reads incomplete and moved a data
protection decision into the server that belongs to the readers of the history.

### G. Key generation defaults

*Decided 2026-12-12 (Doug: "make the best possible defaults while allowing for the corner cases").* `init` picks
each key's generation from the database's metadata and reports it with its basis: an auto-increment column is
`identity`; a column whose default draws from a sequence is `sequence` with the sequence's increment as the
allocation size; every other key is `caller` input. Keys that are not numbers, and composite keys, are always caller
input and need no sequencing (Doug, 2026-12-12). `edit key` handles the corner cases (sequences with no column
default, sequence tables, UUIDs), and an allocation size left out defaults to the sequence's increment rather than
1, since it is the only value that matches. The skill confirms the key only for entities that get a create write,
and asks about it only when the choice is not clear.

Why: most keys are identity columns or natural keys, so most users should not have to answer questions about rare
cases; a wrong choice is checked against the database by `edit key` and again at startup, before any create.

### D. The user creates the target repository

*Decided 2026-12-16 (Doug).* When the design-time skill generates a definition into a git repository (roadmap D1,
[server-definition 3.6](server-definition.md#36-generating-into-a-git-repository)), the user creates that repository
themselves, on any host, and the skill uses it: a local checkout or one it clones. The skill never creates a repository.

Why: it keeps plain `git` the only dependency and works the same in local and cloud sessions; creating repositories
with `gh` or `glab` stays on the roadmap as D6, on request.

*Amended 2026-12-16 by [decision J](#j-the-new-user-journey):* the user creates the repository, or the skill creates
it with `gh` (or `glab`) when that CLI is installed and signed in, after asking. D6 moves to *Next*.

### U. Two ways to use Persidom MCP

*Decided 2026-12-16 (Doug).* Two ways are supported: clone the repository (as today), or install the skills only and
run them to generate the MCP server into a target git repository, with no clone. The second path is the released
runtime JAR (roadmap P8), the skills as a Claude Code plugin (P9), and generating into the target repository (D1, D2,
[decision D](#d-the-user-creates-the-target-repository)); all are scheduled *Next*.

Why: most users want a server for their own database in their own repository, not a copy of this project's source;
contributors and people trying the samples still clone.

*Amended 2026-12-16 by [decision N](#n-agent-neutral-by-default):* the skills ship both as a plain skills download for
any agent and as a Claude Code plugin (P9).

### N. Agent-neutral by default

*Decided 2026-12-16 (Doug).* Persidom MCP is agent-neutral by default, with Claude as the worked example:

- The docs lead with "any MCP client". Claude Desktop and Claude Code instructions stay, next to Eclipse Theia,
  VS Code and agents built with an MCP library such as LangChain4j, where those are accurate; untried routes say so.
- The design-time skills stay in the open [Agent Skills](https://agentskills.io) format (`SKILL.md`), use only its
  portable fields, and keep their logic in the runtime's commands (`init`, `edit`, `relationships`, `call`,
  `--validate`), never in features of one agent.
- The Claude Code plugin (roadmap P9) is one distribution channel, next to a plain skills download.

Why: for general Eclipse use, people work in many agents and IDEs. The server already speaks only standard MCP, so
only the docs, the skill's discovery and the distribution were tied to Claude. Following the project's rule to
default to Eclipse technologies, Eclipse Theia comes first among the other agents.

### J. The new-user journey

*Decided 2026-12-16 (Doug).* A user who wants a new MCP server for their database, without cloning this project:

1. **Install the skills** from the Persidom MCP release artifacts (P9, with the runtime JAR from P8).
2. **Set up what runs locally**: Java 21 or later, git, Maven, the database's JDBC driver and access to the database. The
   skill checks each one and says how to get what is missing (D9).
3. **Choose the repository**: the user creates it, or the skill creates it with `gh` (or `glab`) when that CLI is
   available and signed in, after asking (D1, D6; amends [decision D](#d-the-user-creates-the-target-repository)).
4. **Walk through creating the server and its test cases** with the skill, one commit per accepted step, each
   recording its decisions (D2, T3, [decision R](#r-decisions-are-recorded-in-the-commits)).
5. **Test and package the server from within their own code base**: the repository's own build runs the definition's
   checks and tests and packages it, with the pinned runtime (D10, T4, D7).

Why: it is the install-the-skills-only path of [decision U](#u-two-ways-to-use-persidom-mcp), made concrete from
the user's side; every step happens in the user's repository and tools, and nothing needs this project's source.

### R. Decisions are recorded in the commits

*Decided 2026-12-16 (Doug: "I like tracking decisions in commits").* When the skill generates into a target
repository ([server-definition 3.6.1](server-definition.md#361-commit-messages-record-the-decisions), roadmap D2),
each step's commit message records the question the skill asked, the user's answer, what was applied and what was
checked, with `Skill-Step`, `Runtime` and `Definition-Fingerprint` trailers. The skill keeps its step commits and
never squashes them, and its pull request asks for a merge commit or rebase merge. This settles the third open point
of [S19](open-questions.md#s19-where-the-skill-puts-a-definition).

Why: the answers are design decisions about what agents may see and change. Kept next to the change they caused, they
travel with the definition, survive the conversation that produced them, and give reviewers and auditors the reason
for each tool and write without a separate log.

## Releases

### B. Releases start as GitHub drafts

*Decided 2026-12-16 (Doug: work through the release process "without publishing EclipseLink-MCP releases to the
public").* Releases are GitHub Releases on this repository, built by a manually run workflow
([RELEASING.md](../RELEASING.md)):

- The workflow builds and tests at the release version and attaches the runtime JAR, the skills zip
  (Agent Skills format), `LICENSE.md`, `NOTICE.md` and `SHA256SUMS` to a **draft** release. A draft is visible only to
  people with write access and creates no tag, so nothing is public and no docs version is published until a committer
  publishes it. Rehearsals download the draft with an authenticated `gh release download`.
- Versions are `MAJOR.MINOR.PATCH` with an optional `-alpha.N`, `-beta.N` or `-rc.N`; the first is `0.1.0-alpha.1`,
  tagged `v0.1.0-alpha.1` and marked pre-release.
- `main` keeps its `-SNAPSHOT` version: the release build sets the version only in its own checkout, so there is no
  release commit, and the tag lands on an ordinary `main` commit.
- No Maven Central or GitHub Packages for now; Maven builds install the downloaded JAR into their local repository.

Why: it rehearses the real process, on the real repository, with nothing to move later; a private releases
repository would need a token for every download and a move at the first public release.

### K. Skills ship without a clone

*Decided 2026-12-18 with roadmap P9 ([#77](https://github.com/djclarke/Persidom-MCP/issues/77)), within
[decision N](#n-agent-neutral-by-default).* The design-time skills reach users through two channels that package the
same `skills/` folders: the skills zip on each release, for any agent that supports Agent Skills, and a Claude Code
plugin. The repository root is both the plugin (`.claude-plugin/plugin.json`, with the default `skills/` folder) and
its marketplace, named `persidom` (`.claude-plugin/marketplace.json`), so the install is `persidom-mcp@persidom`, and
the marketplace has room for more plugins later.

- The runtime JAR is found by a script in the skill (`scripts/persidom-runtime.sh`), not by the agent: a JAR the user
  names, then a clone's build, then a release, downloaded once into `~/.persidom-mcp/` and checked against the
  release's `SHA256SUMS`. JDBC drivers come from Maven Central the same way, checked against Central's SHA-1.
- The release is named in the skill's `runtime-version` file. The release build writes its own version there in the
  skills zip, so a skill from a release always uses that release's runtime. On `main` the file names the last
  published release.
- The plugin is versioned per release (Doug, 2026-12-18, [#125](https://github.com/djclarke/Persidom-MCP/issues/125)):
  the marketplace entry on `main` names the latest published release as a `github` source pinned to its tag
  `v<version>`, with that `version`, so an install gets a release build and each release shows as an update. The
  manifest itself carries no `version`, because `main` keeps a `-SNAPSHOT` version and the tag is an ordinary `main`
  commit. The tag exists only once a draft is published, so the pin is made after publishing:
  `etc/release/pin-release.sh <version>`, run by the `pin-release` workflow when a release is published, updates the
  entry and `runtime-version` and opens a PR. Until the first release that contains the plugin, the entry serves it
  from `main` (a relative source).
- The marketplace was named `persidom-mcp` in [#124](https://github.com/djclarke/Persidom-MCP/pull/124) and renamed
  `persidom` before any release carried it (Doug, 2026-12-18): `persidom-mcp@persidom-mcp` repeated the name.

Why: the logic stays in a script that works by hand and in any agent, the skill stays the single source, and a
checksum guards every download. Pinning to release tags gives plugin users the same tested builds as the zip.

### S22. Docs draft version name

*Decided 2026-12-16 (Doug).* The docs site's live draft from `main` is `0.1-draft`, not `1.0-draft`, matching the
release numbers that start at `0.1.0-alpha.1`. After the final `0.1.0`, the draft moves to `0.2-draft`.

Why: the draft's name labels the docs readers see between releases, so it should name the version they lead to.

### S23. No monitoring by default

*Decided 2026-12-16 (Doug).* A definition starts with `monitoring.metrics: none`: `init` and the
`configure-server-from-schema` skill write it, and the user turns metrics on through configuration (`prometheus`,
`otlp`, or an `${env:...}` reference). `none` is the no-monitoring mode: nothing is measured or sent, no OpenTelemetry
class is loaded, and `package` leaves the OpenTelemetry and Prometheus libraries out of the packaged server JAR. There
is no separate packaging flag; the definition decides. Audit lines, `/health` and pool admission stay, because they are
compliance and operations, not monitoring.

Why: most local and desktop servers never export metrics, so they should not carry the libraries, the overhead or
their CVEs; one setting in the reviewed definition keeps the server and its package in step.

## Project

### Q18. Repo relationship

*Decided for now, 2026-12-10.* A standalone, independent project, labelled as an incubator (experimental, no releases
or support), not an official Eclipse Foundation or EclipseLink project. Whether it later moves under EclipseLink or the
Eclipse Foundation is still open ([Q18](open-questions.md#q18-long-term-home)).

### P. Name: Persidom MCP

*Decided 2026-12-17 (Doug).* The project is **Persidom MCP**, with the sub-header "Dynamic, codeless MCP for any
relational database, built on EclipseLink™". The repository is `djclarke/Persidom-MCP`. In code and build:

| What | Name |
|---|---|
| Maven coordinates | `io.github.djclarke:persidom-mcp-server` |
| Java package | `io.github.djclarke.persidom` |
| Runtime JAR, release assets | `persidom-mcp-server-<version>.jar`, `persidom-mcp-skills-<version>.zip` |
| Descriptor file, `apiVersion` | `persidom.yaml`, `persidom/v1` |
| Command name in docs | `persidom` (`persidom init`, `persidom edit`, ...) |
| Resource URIs | `persidom://model`, `persidom://entity/<name>`, ... |
| Cache folder, environment variables | `~/.persidom`, `PERSIDOM_RUNTIMES`, `PERSIDOM_ADOPTIUM_API` |
| Own metrics, loggers | `persidom.connection.peak_used`, `persidom.tool.kind`; `persidom.audit`, `persidom.slow` |

Names that measure or describe EclipseLink itself keep it (`eclipselink.query.duration`, `eclipselink.entity`), and so
do the `mcp.*` ORM properties. The old names have no deprecated aliases: only a draft release (`0.1.0-alpha.1`) used
them.

Why: Eclipse trademark policy (section 4.6) does not allow an Eclipse project name in a third-party product name, so
"EclipseLink MCP" could not stay; "built on EclipseLink™" in a sub-header, with a trademark notice, is the allowed form.
