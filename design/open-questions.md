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

### S26. Load test tool

*Proposed (2026-12-18):* the tool for the load harness (roadmap W1 to W7). The harness is a test-only module that
never ships, so nothing it uses is redistributed. The options:

- **Jetty Load Generator** ([jetty-project/jetty-load-generator](https://github.com/jetty-project/jetty-load-generator),
  4.1.16, December 2026; EPL-2.0 or Apache 2.0), from the Eclipse Jetty team and built on Jetty's `HttpClient`, the
  same Jetty the runtime already uses. It sends requests at a fixed rate whatever the server's speed, which suits
  throughput, CI smoke runs and hostile traffic (W4, W6), and records response times in HdrHistogram. It has no HTML
  report (Grafana and the server's own metrics, M8, already show a run) and models a request as a web page with its
  resources, not an agent whose next call depends on the last answer, so the agent profiles (W2) would be a small
  layer of our own: each agent a loop on Jetty `HttpClient` that gets its token, follows a `SCENARIOS.md` sequence and
  records into the same histograms. It lives under the `jetty-project` organization on GitHub, not in the Eclipse
  Foundation's own project list. The only Eclipse Foundation load testing project, the Test and Performance Tools
  Platform (TPTP), was archived years ago. Eclipse Memory Analyzer and Eclipse Jifa (heap dumps, GC logs) fit the
  soak test (W5) whichever tool drives the load.
- **Gatling** (3.17, December 2026): a Java DSL that runs from Maven, an asynchronous engine that simulates thousands
  of users from one machine, and HTML reports with percentiles. Its engine is Apache 2.0, but the HTML report module
  (`gatling-charts-highcharts`) is under its own license: free of charge, no modification or reuse, because it bundles
  Highcharts. Fine to use, but not open source in the OSI sense. Gatling Enterprise is a separate paid product.
- **Apache JMeter with [JMeter Java DSL](https://abstracta.github.io/jmeter-java-dsl/)** (2.3, October 2026): tests
  written as Java in JUnit instead of JMeter's XML plans, run from Maven, with JMeter's HTML report. Both are Apache
  2.0, so every piece is open source. JMeter's own releases are slow (5.6.3, January 2024), and the DSL comes from a
  company (Abstracta), not the Apache project.
- **Grafana k6** (JavaScript scripts, AGPL-3.0) or **a small harness of our own** on the MCP Java SDK client (we
  would build the reporting ourselves).

Open points: which tool (Doug asked on 2026-12-18 whether Gatling is free for open source projects; asked again
whether anything in the Eclipse ecosystem fits; proposed now: Jetty Load Generator with a small agent layer on Jetty
`HttpClient`, which is Eclipse-first, fully open source and adds no new stack; JMeter Java DSL is the fallback if the
agent layer grows into a framework of its own); whether each virtual user gets its own
Keycloak user (closer to real callers, more realm setup) or virtual users share a few tokens (proposed: a few users
per profile, tokens refreshed before they expire).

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
