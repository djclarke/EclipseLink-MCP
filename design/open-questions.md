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

YAML and Markdown files (proposed) or embedded in the descriptor. *Reports and named queries settled 2026-12-18 by
[S24](decisions.md#s24-named-queries-and-reports-are-jpql-in-the-entitys-mapping-file): JPQL in the entity's mapping
file.* Only the prompt format (`prompts/*.md`) is still open here.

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
`.persidom-version`, or a Maven `pom.xml` whose `mvn package` copies the runtime and drivers from Maven
repositories. The private Chinook definition repository uses the `pom.xml` form today, from the local Maven repository,
since there is no release yet (Doug, 2026-12-16). Since [decision J](decisions.md#j-the-new-user-journey) has users
test and package from their own build (D10), the build file is the natural place to fetch the runtime; the open point
is whether the descriptor also carries the version, so a runtime started without the build can check it.

### S22. Listing generated servers in the MCP Registry

*Proposed (2026-12-17):* `package` writes the registry's `server.json` for a generated server (roadmap P13); the user
publishes it. Open points: the namespace a generated server uses by default (proposed: `io.github.<owner>/<name>` from
the definition repository's GitHub owner, with a domain namespace as an option); whether `package` should also
publish (proposed: no, it only writes the file and the CI template (D4) may run `mcp-publisher`, so nothing is listed
without the user's step); and whether the Chinook sample should be listed as a demo entry (proposed: no until a real
user asks, since the public registry is for servers people install).

### S28. Wallet for Docker Compose

*Proposed (2026-12-19):* the wallet that the Compose samples run, and that `${openbao:...}` reads from, is
[OpenBao](https://openbao.org) (roadmap C7, C12; spec 5.3.2). **Eclipse ecosystem first.** The Eclipse Foundation has no secrets server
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

Open points: whether the HTTP sample uses OpenBao by default (proposed: yes, since showing it is the point) or only
under a Compose profile; and the scheme name (proposed: `openbao`, after the product the samples test against, rather
than `vault`).

### S29. Windows Credential Manager without a new library

*Proposed (2026-12-19):* the `keychain` resolver (roadmap C1, spec 5.3.1) needs a way to call Windows'
`CredReadW` and `CredWriteW`; macOS and Linux use tools that ship with the OS and add nothing. Options:

| Option | Licence | Adds to the runtime JAR | Notes |
|---|---|---|---|
| **PowerShell calling `CredReadW` through .NET P/Invoke** (proposed) | Part of Windows | Nothing | Same pattern as macOS and Linux: an OS tool, value on standard output. About a second at startup to compile the small inline type. |
| JNA | Apache-2.0 or LGPL-2.1 (dual; we would use Apache-2.0) | About 2 MB | Already in Eclipse Orbit and used by the Eclipse IDE, so it has passed Eclipse IP review. A real shipped dependency, listed in the root `NOTICE.md`. |
| Java's Foreign Function and Memory API | Part of the JDK | Nothing | Final only from Java 22; the runtime targets Java 21, where it is a preview. Revisit when the baseline moves. |

Proposed: PowerShell now, so the runtime gains no dependency; FFM when the Java baseline allows.

### S27. Security events for a SIEM

*Proposed (2026-12-18):* refused requests become security event lines on the audit stream (roadmap X1 to X8), and a
deployment's own log pipeline or an OpenTelemetry Collector delivers them to its SIEM. The server does not push to
any SIEM itself. Reasons: every SIEM already collects container logs and OpenTelemetry, so this is vendor-neutral with
no new infrastructure; the server stays stateless, with no queue or retry when a SIEM is down; and a pipeline delivers
within seconds, which is near real time for attack detection. This settles the security part of
[Q12](#q12-audit-sink): the same sink as the audit lines. Open points:

- **Subject on a `401`.** A rejected token's claims are not trusted. Proposed: leave them out by default; an option
  adds `unverifiedSubject` and `unverifiedIssuer`, marked as such, because "a forged token claiming to be the admin"
  is useful to an analyst.
- **Format.** Proposed: the current JSON shape by default, OCSF as an option (X4). OCSF by default would suit SIEMs
  better but changes the audit line everyone reads today.
- **Push channel.** Proposed: OTLP logs only (X5); syslog only on request. A direct integration with one vendor
  (Splunk HTTP Event Collector, Sentinel, Elastic) would stay out of the runtime.
- **Sample stack (X6).** Proposed: Grafana Loki with a Grafana alert rule, added to the sample's existing `monitoring`
  profile, plus the Sigma rules as files. The alternatives are Wazuh (a free SIEM, heavier: several containers) or
  OpenSearch with its Security Analytics plugin, which runs Sigma rules directly.
