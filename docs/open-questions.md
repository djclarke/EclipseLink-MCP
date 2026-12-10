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
entities are read-only in a multitenant definition is decided ([S12](decisions.md#s12-part-shared-entities-in-a-multitenant-definition)).

### S13a. Confidential attributes and closing versions in row history

Row history itself is decided and built ([S13](decisions.md#s13-change-history-and-change-records)). Two choices made
while building it, *proposed (2026-12-10)*:

- **Confidential attributes are left out of row history.** An attribute marked `confidential` (`edit audit`) has no
  column in its history table, so its values exist only in the live row: erasure and rotation never need to touch
  history, and nothing that can read history sees them. The cost: as-of reads cannot show them, and history cannot
  show what a confidential value was, only (in the change record) that it changed. A key attribute is always kept.
  The alternative is to keep them, protected only by the history table's grants.
- **The server's account may update `row_end`.** `HistoryPolicy` closes a version by setting `row_end` on its open
  row, so "insert, never update" (FR-67) becomes "insert, and update `row_end` alone": a column grant on PostgreSQL,
  plus a trigger in the Chinook sample that refuses to change a closed row. H2 has no column grants, so the startup
  warning fires there. The alternative, an insert-only history, would not be `HistoryPolicy` and would lose as-of
  reads.
