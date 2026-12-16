# Open questions

Questions that are not settled yet. Settled ones, with their dates and reasons, are in [decisions.md](decisions.md).

Numbers are kept from when each question was raised, so older references still resolve: **Q** numbers come from the
original open-questions list and **S** numbers from the list that used to be section 8 of
[server-definition.md](server-definition.md). A gap in the numbers means that question is now a decision. When a
question is settled, move it to [decisions.md](decisions.md) with its date and reason.

## Open

No answer yet.

### Security model

The security model (per-caller roles, row filters and field visibility, [requirements 5.1 to 5.6](requirements.md)) is
deferred until after the POC. Until then one shared account applies ([Q13a](decisions.md#q13a-multi-caller-database-identity)).

#### Q9. Policy format and location

A single YAML file alongside the model config, or annotations/ORM XML?

#### Q10. Row filters

Use `@AdditionalCriteria` generated onto dynamic descriptors, or apply criteria in the query tool layer?
Descriptor-level is stronger, since it covers relationship traversal ([requirements SR-5](requirements.md)).

### Q12. Audit sink

Log file, database table, or OpenTelemetry? *As built (2026-12-10):* one JSON record per call on stderr, and change
records for writes in a table in the same database ([server-definition 2.10, 5.5](server-definition.md)). A file or
OpenTelemetry sink can be added behind the same `AuditLog` interface.

### Q14. JPQL tool

Include it in a milestone (behind a flag, disabled by default, [requirements FR-14](requirements.md)) or defer it? Not
built.

### Q18. Long-term home

Whether the project later moves under EclipseLink or the Eclipse Foundation. For now it is a standalone incubator
project ([Q18](decisions.md#q18-repo-relationship)).

## Proposed, awaiting confirmation

Each has a proposed answer, and some are already built that way. Each needs a yes, or a different answer, to become a
decision.

### S1. Descriptor format

YAML (proposed, and as built) or JSON.

### S2. Report and prompt formats

YAML and Markdown files (proposed) or embedded in the descriptor.

### S6. Per-use-case JSON shapes

Object graphs over shared bindings by default, separate binding sets opt-in ([server-definition 4.8](server-definition.md)).
*Proposed.* MOXy rendering is not built yet.

### S7. Secret resolver plugins

A `plugins/` folder like `drivers/` ([server-definition 5.3](server-definition.md); roadmap C2). *Proposed.*

### Q8 and S8. Naming

How to derive entity and attribute names from table and column names. *Proposed, and as built in `init`:* `UpperCamel`
entities and `lowerCamel` attributes, no singularization; the design-time skill proposes renames
([server-definition 7.4](server-definition.md)).

### S9. Tool name prefixing

Prefix tool names (e.g. `sales_db.query_entities`) when one client connects to several definitions? *Proposed:* no
prefix; clients already namespace by server.

### S12. Entity kinds and multitenancy

*Proposed (2026-11-25):* three kinds, `external` by default, only `reference` cached; multitenancy per entity with
single table or table per tenant (no VPD); the tenant fixed per process for stdio or read from a token claim for HTTP;
shared entities never refer to tenant entities ([server-definition 2.8, 2.9](server-definition.md)). That shared
entities are read-only in a multitenant definition is decided ([S12](decisions.md#s12-part-shared-entities-in-a-multitenant-definition)). Kinds were built as proposed in K1 and K2, and
multitenancy with one tenant per process in K3 (2026-12-12); the token claim waits for K4.

### S19. Where the skill puts a definition

*Proposed (2026-12-16):* into a git repository the user chooses, at a path they choose, on a new branch with one commit
per accepted step, and pushed or opened as a pull request only when they ask
([server-definition 3.6](server-definition.md#36-generating-into-a-git-repository); roadmap D1 to D5). Open points:
the default path in an existing repository (`mcp/<name>/` is proposed), and whether the CI template is offered by
default or only on request. Whether to squash is settled: the step commits are kept, and each records its decisions
([decision R](decisions.md#r-decisions-are-recorded-in-the-commits), 2026-12-16).

### S20. Definition tests

*Proposed (2026-12-16):* tests as YAML steps in the definition's `tests/` folder, run by `--test`, each in a
transaction that is rolled back ([server-definition 3.7](server-definition.md#37-definition-tests-tests); roadmap T1 to
T6). Open points:

- **Assertion style.** Proposed: structural assertions that the skill picks for each tool (counts as minimums, key
  fields, the shape of items, expected errors). The alternatives are golden files that keep a whole result with its
  volatile fields masked, which are quicker to write and catch more but break whenever the data changes, or both, with
  golden files opt-in per test.
- **Test database.** Proposed: tests run against whatever database the descriptor names, so the user points them at a
  test copy with `${env:...}` settings, and CI gets a PostgreSQL service loaded from the user's own schema and seed
  scripts. The alternatives are Testcontainers started by the runner (needs Docker), or the user's shared development
  database with only rolled-back tests. Nothing reliably tells a production database apart, so the runner cannot
  refuse one; the docs will say not to point tests at production.
- **Write tests on a read-only account.** A rolled-back write still needs an account that may write. Proposed: such
  tests are reported as skipped, with the reason, when the account cannot write.

### S21. Runtime version pin

*Proposed (2026-12-16):* a definition names the runtime release it was tested with (`runtime: 1.2.0` in the
descriptor), separately from its format (`apiVersion`); an older runtime refuses to start, a newer one of the same
major version starts and logs both; CI and `package` use the pinned release from GitHub Releases; upgrading is a
reviewed commit made by the skill's `upgrade` step
([server-definition 3.6.2](server-definition.md#362-which-runtime-a-definition-needs); roadmap D7, D8). Open points:
an exact version or a minimum (proposed: the version tested, read as a minimum within its major version); whether a
missing `runtime` should become an error after 1.0 (proposed: stays a `--validate` hint); and where the pin lives:
the descriptor (proposed, so the fingerprint covers it and the runtime can check it), a separate file such as
`.eclipselink-mcp-version`, or a Maven `pom.xml` whose `mvn package` copies the runtime and drivers from Maven
repositories. The private Chinook definition repository uses the `pom.xml` form today, from the local Maven repository,
since there is no release yet (Doug, 2026-12-16). Since [decision J](decisions.md#j-the-new-user-journey) has users
test and package from their own build (D10), the build file is the natural place to fetch the runtime; the open point
is whether the descriptor also carries the version, so a runtime started without the build can check it.

### S24. Caching in a cluster

*Proposed (2026-12-16), from Doug's ask to look at cache coordination for clustered deployments:* keep "read the
database every call" as the default, and let a user cache a few rarely changed entities by name
([server-definition 5.8](server-definition.md#58-caching-in-a-cluster); roadmap X1 to X8). The finding behind it:
EclipseLink cache coordination only propagates writes committed through the cluster's own instances, so it helps
rarely changed `writable` entities but not `reference` or `external` data, which other systems or releases change.
Open points:

- **Transport.** Proposed: JGroups first (Eclipse's own extension module, no broker, DNS discovery that works in
  Kubernetes and Compose). The alternative is a PostgreSQL `NOTIFY` transport (X6): nothing to deploy or open, but
  PostgreSQL only and code we own. JMS on request; RMI not offered.
  Cloud networking matters here (Doug asked, 2026-12-16): no cloud carries multicast, and on Cloud Run, Azure
  Container Apps and App Runner instances cannot reach each other at all, so JGroups works on Kubernetes, ECS and VMs
  only, while the PostgreSQL transport works wherever the database does
  ([server-definition 5.8.8](server-definition.md#588-kubernetes-and-compose)). That argues for the PostgreSQL
  transport as the portable default and JGroups for Kubernetes.
- **Invalidate, never send changes.** Proposed: always `INVALIDATE_CHANGED_OBJECTS`, because entities are dynamic
  classes generated per instance and the next read reloads from the database anyway.
- **A time to live is required** on every cached `writable` or `external` entity, as the backstop for a lost message
  or a write made outside the cluster. Proposed default offered by the skill: 1 hour.
- **Without coordination.** Proposed: a cached writable entity is allowed with no transport configured (stdio, one
  instance), staleness bounded by its TTL, and the startup line says so. The stricter alternative refuses it on HTTP
  unless a transport is configured.
- **External data.** Proposed: PostgreSQL change notification (X4) with triggers generated as a script for a DBA,
  never applied by the server, so `external` entities can be cached too. Oracle DCN stays on request (O3).
- **What comes first.** Proposed order: X1 and X2 (transport and `invalidate`), then X3 (cached writable), then X4.
