*A running list of capabilities that are new in EclipseLink 6.0 (master) and Jakarta Persistence 4.0, which Persidom MCP could use or which could set it apart. Bug fixes, and standard APIs for things EclipseLink or the MCP could already do, are left out. Started 1 December 2026. Baseline for "new": EclipseLink 5.0.x and Jakarta Persistence 3.2. Persidom MCP builds on EclipseLink 5.0.2 today.*

## Summary

Six capabilities are new and useful to the MCP. **EntityAgent** is a stateless, persistence-context-free API whose detached reads and explicit version-checked writes match how the server handles each tool call. **TypedQuery.getResultCount()** returns the total for any query, so each page can carry an exact count. **Excluded-from-versioning** attributes stop low-risk fields from causing CONFLICT results on agent writes. **Upsert** adds insert-or-update by assigned key. **JPQL to Criteria conversion** lets the server inspect and extend JPQL queries before running them. **Cache mode per relationship** in an entity graph lets one read take reference data from the cache and writable data from the database. Two smaller items follow: a persistence-unit default for to-one fetching, and index type and method (in the API, not yet in EclipseLink).

These are standard Jakarta Persistence features, so Hibernate will get them too. Their value is that they make the EclipseLink-only features in the [Differentiation Roadmap](https://docs.google.com/document/d/1C5heShQGq43RTqjc_EW1xvVGALlSRH5hQOnJcfVY05Q) (private Google Doc) (multitenancy, history and as-of reads, additional criteria, field locking) simpler and safer to build. None of them is Oracle-specific, and all work on PostgreSQL and H2.

Two cautions. Jakarta Persistence 4.0 is still at milestone 8 and EclipseLink implements the draft API, so names can change before release. Persidom MCP models its entities as dynamic entities from ORM XML, so a feature counts only if it has an ORM XML element or a programmatic API; annotation-only features are listed under "Not useful for the MCP".

## How to add a feature

Add only capabilities that are new, not bug fixes or standard versions of existing EclipseLink features. Edit this page: add a row to the table in "Features at a glance", then an entry under the matching area heading with these fields, and a line in the change log at the end:

- **What it is:** the API, annotation or ORM XML element, in one or two sentences.
- **Source:** the Jakarta Persistence API version or spec issue, and the EclipseLink commit or pull request.
- **MCP use:** which tools, writes, query, tenancy, caching, history or schema work it helps, and how.
- **Differentiation:** High, Medium or Low, and why.
- **Roadmap overlap:** the Differentiation Roadmap or repository roadmap item it relates to, if any.
- **Status:** available on EclipseLink master, API only, or proposed; plus open questions.

## Features at a glance

| Feature                                  | MCP area                           | Value               | Roadmap overlap                                   | EclipseLink master    |
|----------------------------------------------|----------------------------------------|-------------------------|-------------------------------------------------------|---------------------------|
| EntityAgent (stateless operations)           | All tools, writes, caching             | High                    | Optimistic locking and safe writes; H1 stateless HTTP | Implemented               |
| Query result count                           | query_entities, named queries, reports | High                    | None                                                  | Implemented               |
| Excluded-from-versioning attributes          | Writes                                 | Medium                  | Optimistic locking and safe writes                    | Implemented               |
| Upsert                                       | Writes                                 | Low to Medium           | Writes design                                         | Implemented               |
| JPQL to Criteria conversion                  | Query safety, filters, tenancy         | Medium (to investigate) | Model-level row filters                               | Implemented               |
| Cache mode per relationship in entity graphs | Loading related data, caching          | Medium                  | Caching; entity kinds                                 | Implemented               |
| Default to-one fetch type                    | Response size                          | Low                     | Fetch groups                                          | Implemented               |
| Index type and method                        | Schema introspection                   | Low                     | None                                                  | API only                  |

## Stateless operations and writes

### EntityAgent

**What it is.** A new Jakarta Persistence interface for entity operations without a persistence context. Reads (get, find, queries, stored procedures) return detached instances, never the same instance twice, and changes to them are never written automatically. Writes are explicit: insert, update, delete and upsert, each running in its own transaction unless the caller started one. Unfetched lazy relationships can be loaded later with fetch() on any open agent. Cache retrieve modes USE, BYPASS and REFRESH apply per agent or per operation. Created with EntityManagerFactory.createEntityAgent() or runInTransaction(EntityAgent.class, ...).

**Source.** Jakarta Persistence 4.0 API (EntityAgent, EntityHandler, PersistenceAgent; present in 4.0.0-M7 and M8). EclipseLink: [4b1dc7c368](https://github.com/djclarke/eclipselink/commit/4b1dc7c368) "Implement Jakarta Persistence 4.0-M7 EntityAgent" (26 October 2026) and [3d303d7192](https://github.com/djclarke/eclipselink/commit/3d303d7192) fixes; behaviour notes in docs/entity-agent.md on master.

**MCP use.** Each MCP tool call is already a short, stateless unit of work: the server creates an EntityManager per call and, on a CONFLICT, refreshes the row with refreshIdentityMapResult(). EntityAgent states that model directly. Reads cannot grow a persistence context on large result pages. update() on a detached instance carrying the version from the JSON input is the optimistic-locking write the writes design already describes (version carried in JSON, stateless server). Cache BYPASS or REFRESH on a single read gives the forced re-read after a CONFLICT without EclipseLink-specific query calls. fetch() fits an "expand this relationship" step. For hosted HTTP (H1, H3), agents are cheap to create per request and hold no state between requests.

**Differentiation.** High as an implementation base; Medium as a visible feature. No other database MCP server is built on a standard ORM API with these semantics, and the server can document its write rules as "standard Jakarta Persistence EntityAgent semantics".

**Roadmap overlap.** Optimistic locking and safe writes (Tier 1); the forced-refresh-on-CONFLICT rule; repository roadmap H1 and H3.

**Status and questions.** Implemented on master against the draft API. To check: EntityAgent with dynamic entities defined only in ORM XML; whether multitenant and additional-criteria properties can be set per agent (createEntityAgent(Map) suggests yes); that lock-through-parent for order lines (update an order line and bump the order's version) can be expressed with explicit agent writes inside one transaction. Agent writes do not cascade to related entities, which suits the named-write design.

### Excluded-from-versioning attributes

**What it is.** @ExcludedFromVersioning, and \<excluded-from-versioning\> in the 4.0 ORM XML schema, marks an attribute whose change does not increment the entity's version. The application accepts lost updates on that attribute.

**Source.** Jakarta Persistence 4.0 API and orm_4_0.xsd. EclipseLink honours it through the mapping property jakarta.persistence.excluded-from-versioning in DatabaseQueryMechanism (master).

**MCP use.** update\_\<entity\> tools write all mutable fields and require the version. Fields such as a free-text note, a "last contacted" date or a tag do not need to fail with CONFLICT when someone else changed them. Marking them excluded means fewer CONFLICT round trips (re-read, ask the user) for low-risk fields, while status, quantities and prices stay protected. An edit operation in the skill could ask, per writable entity, which fields tolerate last-writer-wins.

**Differentiation.** Medium. It makes the version-checked writes easier to use without weakening them.

**Roadmap overlap.** Optimistic locking and safe writes; field locking for legacy tables.

**Status.** Implemented. To check: interaction with EclipseLink field locking (changed-columns policy) on tables without a version column.

### Upsert

**What it is.** EntityAgent.upsert() inserts or updates an entity by its assigned identifier, with PreUpsert and PostUpsert callbacks.

**Source.** Jakarta Persistence 4.0 API. EclipseLink: part of the EntityAgent work ([4b1dc7c368](https://github.com/djclarke/eclipselink/commit/4b1dc7c368)).

**MCP use.** An upsert named write could load reference or staging data with assigned keys, without the agent first checking whether the row exists.

**Differentiation.** Low to Medium. Caveat from the EclipseLink notes: upsert reads before writing, is not one atomic statement, and needs an assigned identifier; concurrent upserts can fail with an optimistic-lock error. Keep it out of agent-facing writes on contended entities.

**Roadmap overlap.** Writes design (named writes only).

## Queries

### Query result count

**What it is.** TypedQuery.getResultCount() returns how many results the query would return, ignoring first result and max results.

**Source.** Jakarta Persistence 4.0 API. EclipseLink implements it in EJBQueryImpl by wrapping the query's SQL in a count over a derived table, with ordering and locking removed.

**MCP use.** query_entities, named queries and reports can return "total" with each page, so an agent knows whether to page further or narrow the filter, without the server building its own count query. It also supports a guardrail: refuse or warn when a result set would exceed a configured size.

**Differentiation.** High for agent usability. Most SQL servers return a page with no total, and agents guess.

**Status.** Implemented. To check: cost on large PostgreSQL tables; make "total" opt-in per call if it is slow.

### JPQL to Criteria conversion

**What it is.** CriteriaBuilder.createQuery(String jpql), createCriteriaUpdate(String) and createCriteriaDelete(String) parse JPQL into a Criteria object that can then be inspected and changed.

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [1c9a4536fd](https://github.com/djclarke/eclipselink/commit/1c9a4536fd) "Correct result types for Criteria queries created from JPQL".

**MCP use.** Named reports and named queries are written in JPQL. Converting them to Criteria at startup would let the server check which entities and paths they touch against the definition, and add predicates (row filters, a tenant condition, a limit) programmatically. If the server ever accepts agent-written JPQL, this is the place to validate it.

**Differentiation.** Medium, to investigate. Additional criteria and multitenancy already add conditions inside EclipseLink, so this is mainly for validation and for filters that cannot be expressed as additional criteria.

**Roadmap overlap.** Model-level row filters.

## Loading related data

### Cache mode per relationship in entity graphs

**What it is.** An entity graph attribute node can carry its own CacheRetrieveMode and CacheStoreMode through AttributeNode.addOption(FetchOption), and @Fetch can set them per attribute and per named graph. Batch size and fetch type options standardize what EclipseLink batch hints already did, so they are not counted here.

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [feeba1d3f5](https://github.com/djclarke/eclipselink/commit/feeba1d3f5), [f30ff33cfd](https://github.com/djclarke/eclipselink/commit/f30ff33cfd), [75e451c713](https://github.com/djclarke/eclipselink/commit/75e451c713).

**MCP use.** Within one named query graph, reference relationships (product, territory) can read from the shared cache while writable relationships (order lines) bypass it. That matches the entity kinds without separate queries.

**Differentiation.** Medium, when combined with entity kinds.

**Roadmap overlap.** Caching and cache coordination; entity kinds (K1). To check: how EclipseLink applies these modes to a relationship of an entity read from the cache.

### Default to-one fetch type

**What it is.** PersistenceConfiguration.defaultToOneFetchType() and the matching persistence-unit default make many-to-one and one-to-one relationships lazy unless a mapping says otherwise.

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [8ed42c7198](https://github.com/djclarke/eclipselink/commit/8ed42c7198).

**MCP use.** One setting keeps generated models from loading every referenced row, so responses stay small unless a graph asks for more. Low effort for init.

**Differentiation.** Low.

## Schema

### Index type and method

**What it is.** @Index gains type and using (for example a PostgreSQL GIN or BRIN index), also in orm_4_0.xsd.

**Source.** Jakarta Persistence 4.0 API. Not yet implemented in EclipseLink's IndexMetadata on master.

**MCP use.** describe_entity could tell the agent which fields are indexed, and how, so it prefers cheap filters. init could record indexes it reads from the schema.

**Differentiation.** Low. A candidate for an EclipseLink contribution.

## Not useful for the MCP

- **@JakartaQuery, @NativeQuery and @QueryOptions on methods, static metamodel query references, and Jakarta Data repository discovery.** Annotation-driven and aimed at application code with entity classes. More relevant to the EclipseLink-JPA-skills repository than to the server.
- **@PersistenceAgent injection, package and module descriptors, @Discoverable.** Container and class-scanning features; the server builds its model from ORM XML.
- **QueryFlushMode.** The server does not mix pending changes with queries.
- **Lock timeout handling for ORA-00054** ([b8f42bddca](https://github.com/djclarke/eclipselink/commit/b8f42bddca)). Oracle-specific; excluded under the current rule.

## Sources

- Jakarta Persistence API 4.0.0-M8 sources on Maven Central, compared class by class and by @since 4.0 tags with 3.2.0. EclipseLink 6.0.0-M1 was built against 4.0.0-M7; master builds against 4.0.0-SNAPSHOT.
- EclipseLink master history from [2436d6edd0](https://github.com/djclarke/eclipselink/commit/2436d6edd0) "Start with 6.0" (23 August 2026) to [8cacd93b0b](https://github.com/djclarke/eclipselink/commit/8cacd93b0b) (30 November 2026), orm_4_0.xsd compared with orm_3_2.xsd, and docs/entity-agent.md.
- Persidom MCP repository: design/roadmap.md and the current runtime (ModelRuntime, ToolService, NamedWrite).

## Change log

| Date        | Change                                                                                                                                                                                                                                                                                                                                       |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 December 2026 | First version: Jakarta Persistence 4.0.0-M8 and EclipseLink master to 8cacd93b0b.                                                                                                                                                                                                                                                                |
| 1 December 2026 | Trimmed to new capabilities only. Removed bug fixes and standard APIs for things EclipseLink already did: query timeouts, programmatic listeners, typed Criteria expressions, JPQL additions, validation groups, schema validate and populate, named registries, result set mappings, bulk statements, lifecycle events and fetch batch options. |
