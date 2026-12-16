# EclipseLink MCP: Requirements

Status: draft for discussion.

## 1. Problem

Teams want AI agents to reach data in existing (often legacy) relational databases. Most database MCP servers hand the model a SQL connection. That is easy to build but weak on safety (any query the credentials allow), weak on grounding (tables and columns, little meaning), and hard to scope per caller.

## 2. Goal

EclipseLink MCP is a **factory for MCP servers**, not one server. A single generic runtime is configured per deployment, and each configuration produces one MCP server instance:

| Part of a deployment | Example |
|---|---|
| Database connection and account | JDBC URL, one shared read-only account (5.0) |
| Model | dynamic entities generated from the schema, plus overrides (4.1) |
| Named reports | `report_sales_by_region` (4.5) |
| Tool settings | which tools are exposed, limits (4.3, FR-16) |

One instance per database account also gives one instance per trust boundary: callers who need different access get a different instance.

**Scope (decided 2026-11-23):** each server definition covers **one database and one mapped model** (one persistence unit). Multi-model and multi-database support is future work (4.6), but the runtime is designed so it could later host several definitions: no static or JVM-wide state, and each definition owns its own EntityManagerFactory, pool, cache and tool registry.

**Delivery (decided 2026-11-23):** a **generated, codeless standalone server** only. An executable JAR (later a container image) takes a JDBC connection and a generated server definition and serves MCP, with no code to write. An embeddable library for applications with existing JPA entities is out of scope for now (see 4.6); internal code is still kept modular so it could be extracted later.

Each instance:

1. Builds an object model from an existing schema with EclipseLink, without generating or compiling entity classes.
2. Exposes that model to agents as MCP tools and resources, with JSON payloads and JSON Schema derived from the mappings via MOXy. XML output is deferred (4.6).
3. Enforces role-based access to entities, rows, fields and operations for every request, in the persistence layer. *Deferred until after the initial POC; see 5.*

### Non-goals (first version)

- Arbitrary native SQL execution.
- Schema changes (DDL) of any kind.
- Generic write tools (create, update or delete any entity or attribute). Writes are named operations only, and off by default (4.10).
- A UI for authoring mappings.
- The role-based security model (section 5 beyond 5.0) in the initial POC.

## 3. Users and scenarios

- **Agent developer** points the server at a database, gets a usable set of tools for an assistant in minutes.
- **Data owner / DBA** decides which entities, rows, and fields each role sees, and which operations are allowed, in a declarative policy file.
- **End user via an agent** asks questions ("open orders for my region over $10k") and the agent answers with entity queries scoped to that user.
- **Security / audit** reviews who asked for what and what was returned.

## 4. Functional requirements

### 4.1 Model building

- FR-1: Introspect a JDBC schema (tables, columns, PKs, FKs, unique constraints) and build EclipseLink dynamic entities (`DynamicHelper` / `JPADynamicHelper`).
- FR-2: Infer relationships from foreign keys (1:1, M:1, 1:M, and M:N through join tables).
- FR-3: Allow an override file (e.g. `eclipselink-orm.xml` or a YAML/JSON model config) to rename entities/attributes, hide tables/columns, add or fix relationships, and add descriptions used in tool metadata.
- FR-4: (Deferred.) Loading an existing persistence unit with static entity classes is out of scope; models are always generated dynamic entities.
- FR-5: Rebuild or reload the model without restarting (nice to have).

### 4.2 JSON binding

**JSON only for now (decided 2026-12-10).** MCP clients consume JSON, so tool inputs and outputs are JSON and JSON Schema. XML output is a later milestone (4.6).

- FR-6: Bind the same dynamic model with MOXy (`DynamicJAXBContext`, JSON binding) so entities serialize to JSON consistently across every tool.
- FR-7: Generate JSON Schema per entity (MOXy JSON Schema generation) for tool input/output descriptions.
- FR-8: Control relationship depth and cycles in output (references by id beyond a configured depth).
- FR-9: Support projections (selected attributes only) to keep responses small.

### 4.3 MCP surface (first milestone, read-only)

A server is read-only unless its definition opts in to named write operations (4.10).

| Tool | Purpose |
|---|---|
| `list_entities` | Entities visible to the caller, with short descriptions |
| `describe_entity` | Attributes, types, keys, relationships and JSON Schema, filtered to what the caller may see |
| `find_entity` | Fetch by primary key, with optional projection and relationship depth |
| `query_entities` | Constrained query: entity, filter, sort, projection, paging (see 4.4) |
| `report_<name>` | One tool per named report defined in the model config: a read-only projection across related entities (see 4.5) |

- FR-10: Expose entity descriptions as MCP resources as well as tools (so clients can attach schema context).
- FR-11: All list/query results are paged with a hard maximum page size and a continuation token.
- FR-12: Return structured content (JSON) plus a short text summary.

### 4.4 Query safety

- FR-13: The default query tool accepts a structured filter (attribute, operator, value; AND/OR; navigation through relationships) that the server turns into a JPA Criteria query. No string concatenation into JPQL.
- FR-14: Optional JPQL tool, disabled by default. If enabled, it is parsed with EclipseLink's JPQL parser and checked against the caller's policy (entities, attributes, no bulk update/delete, no native functions) before execution.
- FR-15: Never expose native SQL to agents.
- FR-16: Limits per request: max rows, max relationship depth, query timeout, and max result size in bytes.

### 4.5 Report queries (read-only projections)

Many agent questions need a flat result built from several tables ("customer name, order count and total by region"). Loading full entity graphs for that is wasteful. EclipseLink's `ReportQuery` returns only the selected values in one SQL statement, without building or caching entities.

Decided (2026-11-23): report queries are **named reports only**. MCP callers cannot build ad hoc reports; they pick a published report and supply its parameters.

- FR-17: The data owner defines named reports in the model config. Each has a name, description, root entity, selected attribute paths (navigating relationships, e.g. `customer.name`, `orderLines.product.category`), fixed filter, grouping, aggregates (count, sum, avg, min, max), default sort, and typed parameters (e.g. `region`, `fromDate`).
- FR-18: Each named report is exposed as its own MCP tool (e.g. `report_sales_by_region`), whose input schema is the report's parameters plus paging. Callers can supply parameter values and page through results, nothing else; they cannot change the selection, joins, filter or grouping.
- FR-19: Reports run as EclipseLink `ReportQuery` (or the equivalent JPQL/Criteria multi-select). Joins come from mapped relationships only, with inner or outer join set per path in the definition.
- FR-20: Results are rows of named columns, with a JSON Schema for the row derived from the selected attributes' mapped types.
- FR-21: Report queries never return managed entities and never touch the shared object cache, so they suit large read-only scans within the limits in FR-16.
- FR-22: Report definitions are validated at startup against the model (paths exist, types match, parameters are used), and an invalid report fails startup rather than being silently dropped.
- FR-23 (security): Reports run under the same caller context as every other tool: database permissions in milestone 1 (5.0), and in later milestones the caller's row filters on every entity reached, plus field visibility on every selected or filtered attribute. Reports can also be limited to roles (SR-3).

### 4.6 Later milestones

- Ad hoc report queries are out of scope (see 4.5).
- **Embeddable library:** let an application with existing JPA entities and a persistence unit expose its model and reports over MCP, reusing its mappings, pool and transport (with an "embed in an app" skill). Not planned for now (decided 2026-11-23).
- **Multi-definition hosting:** one runtime process serving several definitions, each with its own persistence unit (EntityManagerFactory, session, pool and cache, possibly different databases and vendors), exposed as separate MCP endpoints or with tools namespaced per definition. Saves JVMs but merges trust boundaries in one process, so it waits for the security model (section 5).
- **Composite definitions:** one model spanning several databases through EclipseLink composite persistence units (SessionBroker), with relationships between member units. Constraints: a single query cannot join across databases, so `query_entities` and named reports run against one member, or results are merged in memory with strict limits; writes across members would need JTA two-phase commit. Read-only use fits first.
- Writes beyond 4.10: generic per-entity write tools, conditions on create, approval through MCP elicitation, and per-role write permission (SR-3).
- Change notifications as MCP resource subscriptions.
- **XML output:** serialize the same MOXy-bound model to XML (and XML Schema) for clients that need it. Deferred because MCP clients use JSON (decided 2026-12-10, see 4.2); the MOXy binding keeps it a small addition.
- **Credential sources:** OS keychain, cloud secret managers (AWS, Azure, GCP, OCI, HashiCorp Vault) and token-based database login, as optional resolver plugins (server-definition 5.3, [roadmap](roadmap.md)).

### 4.7 Design-time skills

The repo ships its own skills for working with the factory, in the open [Agent Skills](https://agentskills.io) format (`SKILL.md`), so any coding agent that supports that format can run them; Claude Code is the one they are written and tested with. They double as living documentation for the config format.

- FR-24: Skills for the factory's main tasks:
  - **Configure a server from a schema:** inspect a database, generate the model config, and refine it (names, hidden tables and columns, relationships, descriptions).
  - **Author named reports:** turn a request such as "sales by region" into a report definition that passes startup validation (FR-22).
  - **Validate and troubleshoot:** explain startup failures, mapping mismatches and invalid reports.
- FR-25: Self-contained (decided 2026-11-23). The skills live in this repo and do not depend on the EclipseLink-JPA-skills repo. Shared material can be factored out later if that proves useful.
- FR-25a: Agent-neutral (decided 2026-12-16, [decision N](decisions.md#n-agent-neutral-by-default)). A skill uses only the format's portable parts (name, description, instructions) and keeps its logic in the runtime's commands (`init`, `edit`, `relationships`, `call`, `--validate`), never in features of one agent.
- FR-26: Timing. Skills are written once the POC config format settles, so they do not churn with it.
- First skill (2026-11-23): `skills/configure-server-from-schema`. It chooses tables precisely, runs `init`, simplifies the model with `edit`, then helps write named queries and reports, checking each step with `call`. It covers the "author named reports" task too.

### 4.8 Design-time workflow

The work splits into **design time** and **run time**. At design time, the skills (4.7) drive an iterative session in which the agent and the user connect to the database, explore the schema, choose the tables of interest and shape the mappings. At run time, the server only loads the result.

- FR-27: Live working context. During the session, EclipseLink dynamic persistence plus default MOXy JSON bindings give a working JPA context over the chosen tables, which can run queries and convert results to JSON before any config is final.
- FR-28: Iterate with feedback. After each change (adding a table, renaming an attribute, fixing a relationship, defining a report), the skill runs a sample query and shows the JSON that agents would receive, so the user sees the effect immediately.
- FR-29: Defaults first, overrides second. The session starts from default mappings and default JSON bindings, and records overrides only where the user wants a different name, shape or relationship. Overrides are kept minimal so the config stays readable.
- FR-30: Save the outcome as files. The session writes reviewable files that are versioned in git and loaded by the runtime, so the same files always produce the same server:
  - `eclipselink-orm.xml` for the dynamic entities and their mappings;
  - MOXy bindings (`eclipselink-oxm.xml`, MOXy's external bindings format) for the JSON shape;
  - the named report definitions (4.5) and named query definitions (4.9);
  - a small deployment config naming the connection, the files above and tool settings.

  The layout, formats, packaging, hosting and MCP surface of these files are specified in [server-definition.md](server-definition.md).
- FR-31: Stay inside the account. The schema scan runs as the shared database account (5.0) and only sees what that account can read.
- FR-32: Re-entrant. The session can reopen existing files to add tables or reports later, rather than starting over.
- FR-38: Deterministic generator. A command (`init`) reads JDBC metadata and writes a starter definition (descriptor, ORM XML with relationships from foreign keys, default JSON), which the skill then refines. The skill never writes mappings freehand.
- FR-39: Precise table selection for large databases. Nothing is scanned by default. Tables are chosen by exact names, include and exclude patterns (glob or regex), schema and catalog, table types, and foreign key expansion from seed tables to a depth limit, with a cap on the table count. The selection is a reusable file as well as command line flags (server-definition 7.2).
- FR-40: Scoped metadata reads. Metadata is read only for selected tables, and table lookups are pushed to the database where possible (server-definition 7.3).
- FR-41: Validated model edits. After generation, the model is changed only through edit operations (rename, remove, unlink, describe), which keep mappings consistent. Each one is validated against the database and rolled back on failure (server-definition 7.5).

### 4.9 Named queries and load graphs

Agents often need an entity with some of its related data: an order with its customer and lines. The relationships are lazy, and each use case needs a different part of the graph. Loading it one lazy load at a time costs a statement per row per relationship.

- FR-33: The data owner defines named entity queries: a root entity, a fixed filter with typed parameters, a sort, and a **graph** of attribute paths. Each is its own MCP tool (`query_<name>`) taking parameters and paging only.
- FR-34: The graph is the load plan. Every relationship in it is batch read, so a page costs one statement for the roots plus one per relationship level, independent of page size. The same applies to `select` paths and `depth` on the generic entity tools.
- FR-35: The graph is also the JSON shape. Several use cases can return different shapes of the same entities without changing the model: one ORM mapping and one persistence unit, many read-only shapes.
- FR-36: To-one relationships outside the graph are returned as references read from the foreign key, never by a lazy load.
- FR-37: Per-use-case MOXy shapes are read-only. Object graphs over the shared bindings are the default; a separate binding set per query is an opt-in for shapes that need renaming or flattening (server-definition 4.8).

### 4.10 Writes: opt-in named write operations

Decided (2026-11-23): **a server is read-only by default.** Writes are enabled one business scenario at a time ("ship an order", "add an order line"), with the data owner, through the design-time skill. There are no generic write tools: an agent can change only what a named operation allows, the same way it can only run the reports and queries the definition publishes.

- FR-42: Read-only by default, writes opt-in per entity and action. The descriptor's `tools.writes` maps each writable entity to the actions it allows (`Customer: [create, update]`, default none). A write operation (`writes/*.yaml`) becomes a tool only when its action is allowed on its entity, and an entity that allows update or delete must be optimistically locked (FR-44). The design-time skill asks which actions each entity allows, recommends leaving delete off, and confirms the lock. A server without writes uses a read-only database account (5.0).
- FR-43: Named write operations. Each file defines one tool: a name chosen for the scenario (`ship_order`), an action (`create`, `update` or `delete`), a root entity, the attributes the caller may set, values the server sets itself, and an optional condition the current row must meet (`status = OPEN`). Callers cannot change anything else.
- FR-44: Optimistic locking is required. Every update and delete checks a version, and every write increments one. An entity is locked by **its own version attribute**, or **through a to-one relationship** to an entity that has one (an order line is locked through its order). An entity with neither can use **changed-attributes locking** (FR-68). A write operation on an entity with no lock at all fails startup, unless it explicitly declares `locking: none`. Creating a new row checks nothing, so an entity that allows only `create` needs no lock. Versions are integers; timestamp and multi-column locking are not supported yet.
- FR-45: Stateless locking. The server keeps no state between calls. Versions travel in the JSON: every item a read tool returns includes its version, the caller sends back the version it read, and every write returns the new version so the agent can make a follow-up change without reading again.
- FR-46: Lock through a parent. A write on a child entity locked through its parent (create, update or delete of an order line) takes the parent's version as input, checks it, and increments it in the same transaction. Two agents changing the same order's lines therefore cannot both succeed with stale data.
- FR-47: Clear outcomes for agents. A stale version is a `CONFLICT` that names the current version and the exact read call to make (a refreshing `find_entity`), and tells the agent to compare the new state with its intended change, tell the user what differs, and retry only if the change still applies, asking the user when unsure. A failed condition is `PRECONDITION_FAILED`, a create with an existing key `ALREADY_EXISTS`, a database constraint `CONSTRAINT_VIOLATION`, and a missing database grant `PERMISSION_DENIED`. Messages never contain SQL.
- FR-48: One transaction per call. Each write tool call is one database transaction, committed or rolled back as a whole.
- FR-49: Fixed types. Write inputs follow the same fixed type contract as reads (server-definition 4.2.1). There are no options to change it.
- FR-50: Design-time preview. `call` runs write tools as a dry run (rolled back) unless told to commit, so the skill can show the user what an agent would get without changing data.
- FR-51: Model support. `init` maps version columns it recognizes, and `edit` can set or clear an entity's version attribute and declare that it is locked through a relationship.
- FR-52: Tool annotations. Write tools are annotated `readOnlyHint: false`, with `destructiveHint: true` for updates and deletes, so MCP clients can ask the user before running them.
- FR-53: Snapshots of related data. A write operation can copy attributes from a related entity when the write is made (`copy`), so the record keeps the value it was made with. An order line copies its product's price and name, and a later price change does not alter existing lines.
- FR-54: Parent and children in one call. A create can include rows of a one-to-many relationship (an order with its lines), in one transaction, with root values summed from the rows (the order total) and dates taken from the server's clock. An order desk can then place a whole order without line-by-line edits.
- FR-68: Changed-attributes locking (*built 2026-12-10*). An entity with no version column and no parent to lock through can be locked by the values of the attributes a write changes (EclipseLink field locking). The agent sends back the values it read as `expected`; a difference, or a concurrent change to the same columns, is `CONFLICT` naming the changed attributes. Attributes that cannot be compared exactly (floating-point, large objects, binary) cannot be written under it. The skill offers it before `locking: none`.

The file format and tool behavior are in server-definition 2.7, 4.3 and 4.9.

### 4.11 Entity kinds and multitenancy

Proposed (2026-11-25, from Doug's direction): the design-time skill classifies every entity by who changes it, and by whether its rows belong to a tenant. Both decide what the runtime may cache.

- FR-55: Three entity kinds. **Reference** entities do not change while the server runs (or only by release); they are read-only to agents and use EclipseLink's shared cache, optionally with a time to live. **External** entities are changed by other applications or back-end systems but never through MCP; they are read-only to agents and read from the database on every call. **Writable** entities are changed by the server's write operations (4.10); they are never in the shared cache (server-definition 5.6).
- FR-56: Safe default. An entity the user has not classified is external, so caching is only ever turned on by an explicit choice. Only writable entities can be listed in `tools.writes`.
- FR-57: Cache integrity. A reference entity refers only to other reference entities, and is never multitenant, so nothing in the shared cache can be stale or belong to one tenant.
- FR-58: Per-entity multitenancy. The skill asks once whether the database is multitenant; if it is not, it asks nothing more about tenancy. If it is, it asks once which mechanism the database uses, and for each entity whether its rows belong to a tenant. Mechanisms: a tenant column in a shared table (EclipseLink `SINGLE_TABLE`) or a table per tenant by schema, prefix or suffix (`TABLE_PER_TENANT`). Oracle VPD is not offered for now. Entities without multitenancy are shared across tenants.
- FR-59: Shared reference data. Tenant entities may refer to shared entities (an order line to a product, a customer to a country). Shared entities may not refer to tenant entities. In a multitenant definition, shared entities are read-only to agents (*decided 2026-11-25*), since a change would reach every tenant.
- FR-60: Invisible tenant. The tenant is never an attribute, JSON field or tool input. Every query (relationship loads and reports included) and every write is scoped to the call's tenant by EclipseLink.
- FR-61: Tenant source. A stdio deployment serves one tenant, set in the descriptor (usually from the environment). An HTTP deployment reads the tenant from a claim in each caller's validated token (5.1, SR-2), and refuses tokens without it.

The formats and rules are in server-definition 2.8 and 2.9.

### 4.12 Change history and evidence

Proposed (2026-12-04, from Doug's direction): every change agents make can be proven later, for audits under SOC 2, ISO 27001, SOX and similar (see the wiki's compliance page). Details in server-definition 2.10.

- FR-62: Concurrency protection for every writable entity. The design-time skill requires an optimistic lock (FR-44) for every entity that allows update or delete, and offers changed-attributes locking (FR-68) when there is no version column or parent, and treats `locking: none` as a last resort the user must accept explicitly, because a lost update is also lost evidence.
- FR-63: Row history (*built 2026-12-10*). A writable entity can keep every version of its rows in a history table (EclipseLink `HistoryPolicy`), written in the same transaction as the change. The skill recommends it for every writable entity, and prints the DDL for the DBA.
- FR-64: Change records. Each successful write call adds one row to a change table: time, request id, caller, tenant, tool, entity, key, versions before and after, attribute names changed, and the definition's fingerprint, in the same transaction. Rows are only inserted, so the table can serve as an outbox for exporting evidence.
- FR-65: Names, not values (*decided 2026-12-10*). Change records hold attribute names; values stay in the row history, protected by the database's grants. Values are added only for attributes explicitly marked for it, and never for confidential ones.
- FR-66: Same database, no XA (*decided 2026-12-04*). History and change records live in the same database as the data, in any schema, and are committed in the same local transaction. Copies elsewhere are made after commit.
- FR-67: Tamper resistance (*built 2026-12-10*). The server's account can insert into history and change tables but not update or delete them, except `row_end`, which closes a history version; validation warns otherwise.

## 5. Security requirements

Access control must not depend on the model behaving. The agent should never receive data the caller is not allowed to see.

**Phasing (decided 2026-11-23):** a security model is required, but it comes after the initial POC. The POC relies on the starting assumption in 5.0 (database permissions on one shared account). Sections 5.1 to 5.6 are the target for the milestone after the POC and will be revisited then.

### 5.0 Starting assumption (milestone 1)

The database account the server connects with has the same permissions as the MCP client it serves. Access is therefore enforced by the database's own grants (and views, row-level security or VPD where the DBA has set them up), and the server can only ever return what that account can read.

Consequences:

- Milestone 1 does not need the role-to-policy layer (SR-4, SR-5, SR-8, SR-9, SR-11) to be secure. Those requirements stay in scope for later milestones, when one server serves callers with different permissions.
- Model building should only see what the account can see: introspection runs as that account, so tables it cannot read do not become entities.
- Tool exposure (SR-3) still applies, so a read-only deployment never offers write tools even if the account could write.
- A deployment with write operations (4.10) connects with an account granted exactly the changes those operations make (for example `UPDATE` on ORDERS, `INSERT` and `DELETE` on ORDER_LINE). The database refuses anything else, and the server reports it as `PERMISSION_DENIED`. Read-only and writing deployments over the same database are separate servers with separate accounts.
- This holds with the internal connection pool (NFR-6) because every pooled connection uses the one account, which matches the single caller in milestone 1.
- Decided (2026-11-23): this carries into the HTTP, multi-user milestone. The server uses **one shared database account**, and **any authenticated MCP user can read whatever that account can access**. Authentication (SR-1) decides who may connect at all; it does not narrow what they can read.
- Deferred: per-caller access (separate database identity per caller via EclipseLink exclusive connections or Oracle proxy authentication, or the in-app policy layer in 5.2 to 5.4). Deployments that need different permission sets run separate server instances with separate accounts until then.

### 5.1 Identity

- SR-1: Use MCP's HTTP transport authorization (OAuth 2.1) to identify the caller. For stdio/local use, identity comes from configuration.
- SR-2: Map token claims (subject, groups, scopes, tenant) to roles and attribute values (e.g. `userId`, `region`, `tenantId`).

### 5.2 Which operations (tool level)

- SR-3: Tools are registered or hidden per role. A read-only role never sees write tools; the JPQL tool is visible only to roles that are granted it.

### 5.3 Which entities and rows

- SR-4: Entities are visible per role (allow-list).
- SR-5: Row filters per entity per role, applied to every query including relationship traversal, using `@AdditionalCriteria`-style expressions bound to per-request EntityManager properties (e.g. `this.region = :region`).
- SR-6: Support EclipseLink multitenancy (`@Multitenant` single-table / table-per-tenant) for tenant isolation, per entity, with shared reference entities alongside (4.11, server-definition 2.9).
- SR-7: Optional push-down to the database (Oracle VPD or equivalent) where available.

### 5.4 Which fields

- SR-8: Field visibility per entity per role, enforced both in what is fetched (JPA fetch groups) and in what is serialized (MOXy object graphs). Hidden fields do not appear in `describe_entity` or JSON Schema either.
- SR-9: Optional masking (e.g. last four digits) for sensitive fields.

### 5.5 Request handling

- SR-10: Each MCP request gets its own EntityManager created with the caller's properties. No shared EntityManager across callers. Shared cache use must respect row filters (isolated or partitioned cache where needed). Only reference entities, which are never multitenant, use the shared cache (4.11).
- SR-11: Policy is declarative (one file, per entity and role), validated at startup, and fails closed on errors.
- SR-12: Audit log for every tool call: caller, roles, tool, arguments, row count, duration, outcome, request id and the definition's fingerprint, as one JSON record per call (server-definition 5.5). Argument values are masked unless their attribute is marked loggable (`edit audit ... values`) or is a key, and never for attributes marked `confidential` (*decided 2026-12-10*: the stricter option). The generated query is not logged, since it carries the same values.
- SR-13: Database credentials are never exposed to the agent; the server connects with a least-privilege database account that, in milestone 1, matches the MCP client's permissions (5.0).

### 5.6 Example policy (illustrative)

```yaml
roles:
  sales_rep:
    tools: [list_entities, describe_entity, find_entity, query_entities]
    entities:
      Customer:
        rows: "this.region = :region"
        fields: { exclude: [creditLimit, taxId] }
      Order:
        rows: "this.customer.region = :region"
  finance:
    tools: [list_entities, describe_entity, find_entity, query_entities, jpql_query]
    entities:
      Customer: { fields: all }
      Order: { fields: all }
claims:
  region: token.claims.region
```

## 6. Non-functional requirements

- NFR-1: Java 21, Maven build, runs as a single executable JAR; container image later.
- NFR-2: Supports stdio and streamable HTTP MCP transports.
- NFR-3: Works with common databases (Derby/H2 for the sample, then PostgreSQL, MySQL, Oracle).
- NFR-4: Startup on a schema of ~200 tables in under 10 seconds (target, to verify).
- NFR-5: Integration tests run against an embedded sample database with fixed seed data, including tests that prove each role cannot see filtered rows or fields.
- NFR-6: Connection pooling. *Built (2026-12-10):* `connection.pool` sets `min`, `max` and `waitSeconds`, with defaults by transport; at most `max` tool calls reach the database at once, and a call that waits longer than `waitSeconds` gets `BUSY` ([server-definition 5.6](server-definition.md)). *Decided (2026-11-23):* use EclipseLink's internal connection pool for milestone 1 (stdio, single caller, H2, read-only), configured through persistence unit properties (`eclipselink.connection-pool.*`). Keep a config switch to use an external `DataSource` instead (e.g. HikariCP, or a container/JNDI pool) for the HTTP, multi-user milestone. Either way, per-caller security comes from EntityManager properties, not separate database connections or credentials per caller (unless VPD push-down needs connection-level context, see SR-7).

## 7. Risks

- Large results: mitigated by paging, projections and hard limits.
- Messy schemas (no FKs, odd naming): mitigated by the override file and descriptions.
- Filter bypass through JPQL or native queries: mitigated by keeping JPQL optional and validated, and never exposing native SQL.
- Cache leakage across callers: needs deliberate cache configuration (see SR-10). Entity kinds (4.11) keep everything but shared, non-tenant reference data out of the shared cache.
- Stale reads of data that back-end systems change: mitigated by the external kind (4.11), the default, which always reads from the database.
- Competition from generic SQL MCP servers: the value has to show in safety and grounding.
