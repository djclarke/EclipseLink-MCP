*How Persidom MCP helps a team satisfy its auditors and regulators when AI agents get access to production data. Written for customers and security reviewers. Started 3 December 2026. Each claim is marked **Today** (in the current code) or **Planned** (specified and on the [roadmap](https://github.com/djclarke/eclipselink-mcp/blob/main/docs/roadmap.md)). The detailed SOC 2 gap analysis is in the [SOC 2 hands-on map](https://docs.google.com/document/d/1hdTQjGfhyMUVaH-dw9-ZaiCoWuFWNlOJaxZDUUhodYE) (private Google Doc).*

## The one-paragraph answer

Giving an AI agent access to a production database is a new risk that every auditor and regulator will ask about: who can the agent act for, what can it see, what can it change, and how do you know what it did? A generic database MCP server hands the agent a SQL connection, so the honest answer to each of those questions is "whatever the credentials allow". Persidom MCP answers them by design. The agent can only call a fixed, reviewed set of named tools over a mapped model. It is read-only unless you opt in to specific writes. Every write is guarded by optimistic locking. Its capabilities are a set of files in version control. That turns "an AI with database access" from an open-ended exception into a control you can describe, test and evidence, whichever standard you report against.

Note: standards certify or assess your organization's controls, not a product. No MCP server is "SOC 2 compliant" or "HIPAA compliant" on its own. What Persidom MCP does is make the controls around AI data access easier to design, operate and prove.

## Standards this helps with

The same handful of controls appear in almost every security and data standard. Persidom MCP is organized around those controls, so one deployment supports all of these:

| Standard | Who it applies to | Most relevant parts |
|---|---|---|
| **SOC 2** (AICPA Trust Services Criteria) | Service organizations, especially SaaS | CC6 logical access, CC7 monitoring, CC8 change management, PI1 processing integrity, C1 confidentiality |
| **ISO/IEC 27001:2022** | Any organization with an ISMS | Annex A 5.15, 5.18, 8.2, 8.3, 8.5, 8.11, 8.15, 8.16, 8.32 |
| **HIPAA Security Rule** | US healthcare and their business associates | 45 CFR 164.312: access control, audit controls, integrity, authentication |
| **PCI DSS v4.0.1** | Anyone storing or processing card data | Req 6.5 change management, 7 need-to-know access, 8 authentication, 10 logging |
| **SOX IT general controls** | US public companies (financial reporting systems) | Access to and changes of financial data |
| **NIST SP 800-53 Rev. 5 / FedRAMP** | US federal systems and their cloud vendors | AC-3, AC-6, IA-2, AU-2, AU-3, AU-12, CM-3, SI-11 |
| **GDPR** | Anyone processing EU personal data | Art. 5(1)(f), 25 data protection by design, 32 security of processing |
| **EU AI Act** | Providers and deployers of high-risk AI systems | Art. 12 record-keeping, Art. 14 human oversight, Art. 15 robustness and cybersecurity |
| **ISO/IEC 42001:2023** | Organizations with an AI management system | Controls on AI system operation, logging and human oversight |
| **DORA** | EU financial entities | Art. 9 ICT protection and prevention (access, change, logging) |

Clause numbers are pointers for your auditor, not a certification claim. Check them against the edition your organization reports on.

## Controls, and how Persidom MCP supports them

### 1. Least-privilege access

SOC 2 CC6.1, CC6.3 · ISO 27001 A.5.15, A.8.2, A.8.3 · HIPAA 164.312(a)(1) · PCI DSS Req 7 · NIST AC-3, AC-6 · GDPR Art. 25 · SOX ITGC access

- **No SQL, ever.** Agents get named, typed tools over a mapped model (find, query, named reports, named writes). Native SQL is never exposed. *Today.*
- **You choose the tables.** The model is generated from an explicit table selection; nothing else exists for the agent. *Today.*
- **Read-only by default.** Write tools exist only for entities and actions the definition lists, and a deployment can narrow them further (`--writes none`) but never widen them. *Today.*
- **The database stays the boundary.** The server connects with one least-privilege account; the database refuses anything outside its grants, reported to the agent as `PERMISSION_DENIED`. *Today.*
- **Tenant isolation.** EclipseLink multitenancy scopes every query and write to the caller's tenant; the tenant is never an agent input. *Planned.*
- **Field masking and per-role row filters.** *Planned (security model).*

### 2. Authenticated callers

SOC 2 CC6.1, CC6.2 · ISO 27001 A.5.16, A.8.5 · HIPAA 164.312(d) · PCI DSS Req 8 · NIST IA-2 · DORA Art. 9

- **OAuth 2.1 resource server.** Each caller is identified by a validated token; write tools appear only for callers with the write scope (for example `adventureworks:write`); tenants come from the token. Works with your existing identity provider and its MFA. *Planned.*
- **No secrets in files.** Passwords are only references (`${env:...}`, `${file:...}`, later cloud secret managers); a literal password in the definition fails validation. *Today.*

### 3. Audit trail

SOC 2 CC7.2 · ISO 27001 A.8.15, A.8.16 · HIPAA 164.312(b) · PCI DSS Req 10 · NIST AU-2, AU-3, AU-12 · EU AI Act Art. 12 · ISO 42001 · SOX ITGC

- **Audit log of every tool call:** tool, outcome, duration, arguments. *Today, basic.*
- **Evidence-grade audit:** structured JSON with caller, scopes, tenant, row count and definition version; personal data redacted from arguments; before and after versions for every write; failed sign-ins and refused calls. *Planned.*
- **Database-side history.** EclipseLink history support can record every change made through the MCP in a history table, with as-of reads: a second, independent record to reconcile the logs against. *Planned.*

### 4. Change management

SOC 2 CC8.1 · ISO 27001 A.8.9, A.8.32 · PCI DSS Req 6.5 · NIST CM-3 · SOX ITGC change

- **Capabilities are code-reviewed files.** The server definition (model, tools, reports, writes) is plain files in git, with no code, validated in CI with `--validate`. Adding a write operation shows up as a pull request. *Today.*
- **Capability diff and fingerprint:** a summary of what a definition change adds or removes, and a fingerprint in every audit record so you can prove which version was live. *Planned.*

### 5. Integrity of changes and human oversight

SOC 2 PI1 · HIPAA 164.312(c)(1) · ISO 27001 A.8.3 · EU AI Act Art. 14, 15 · ISO 42001 · SOX ITGC

- **Only named changes.** Writes are specific operations (place an order, add a line to an open order, ship it), with conditions such as "only while the order is open". There is no general "update any row". *Today.*
- **No lost updates.** Every write carries the row's version. If someone else changed it first, the agent gets `CONFLICT`, must re-read the latest state, and asks the user before retrying. It never overwrites blindly. This keeps a human in the loop exactly where judgment is needed. *Today.*
- **Clear, safe failures.** Constraint, permission and condition failures each have their own outcome, so the agent can explain what happened instead of guessing. *Today.*

### 6. Confidentiality and data protection

SOC 2 C1 · ISO 27001 A.8.11, A.8.12 · HIPAA 164.312(a)(2)(iv), (e)(1) · PCI DSS Req 3 · NIST SI-11 · GDPR Art. 5(1)(f), 32

- **No SQL or driver messages to the agent.** Database errors are logged on the server and reported to the agent as a sanitized `DATABASE_ERROR`. *Today.*
- **Limits on every call.** Query timeouts, page sizes and result-size caps stop an agent from pulling a whole table. *Today.*
- **Data minimization.** Only selected tables and columns exist in the model, so the agent can't see what you didn't map. *Today.*
- **Confidential attributes** kept out of logs and, later, masked in results. *Planned.*

### 7. Access reviews

SOC 2 CC6.2, CC6.3 · ISO 27001 A.5.18 · PCI DSS Req 7.2.4 · NIST AC-2 · SOX ITGC access

- **Access report:** for each scope, which tools, entities and writes it has, next to the database grants the account actually holds, flagging grants wider than needed. This is the artifact for a quarterly user access review. *Planned.*

### 8. Software supply chain

SOC 2 CC9.2 · ISO 27001 A.5.21 · NIST SR-4, CM-8 · PCI DSS Req 6.3 · DORA

- **Known, open-source stack.** Eclipse Temurin, EclipseLink, Eclipse Jetty, Nimbus JOSE+JWT. Drivers are supplied by you, from a fixed folder. *Today.*
- **SBOM and pinned JARs** in every package. *Planned.*

## Features that make evidence collection easier

Auditors sample: they pick a period and ask for proof that a control worked. These features turn that request into a command instead of a scramble, whatever the standard.

| Evidence the auditor asks for | Feature | Status |
|---|---|---|
| What could the agent do during the period? | The server definition is plain files in git; the history is the change record, and `--validate` output in CI shows each version was checked. | Today |
| Which definition was live on a given day? | Definition fingerprint (a hash) logged at startup and in every audit record. | Planned |
| What changed in what the agent can do, and who approved it? | Capability diff (`edit diff`) on each pull request: "adds write: delete_order". | Planned |
| Who did what, when, with what result? | Structured JSON audit record per call: time, request id, caller, scopes, tenant, tool, entity, outcome, row count, duration. Ships to any SIEM; one `jq` line answers a sample request. | Today in basic text form; JSON planned |
| Was personal data kept out of the logs? | Argument redaction, driven by a `confidential` flag on attributes. | Planned |
| Can every change be reconciled with the database? | Write audit with entity, key, version before and after, and changed attribute names, matched to the row's version column; database-side history for as-of reads. | Planned |
| Were unauthorized attempts refused? | Audit events for refused calls (401, 403, missing scope or tenant) and `PERMISSION_DENIED` from the database. | Planned (with OAuth) |
| Who has access, and is it least privilege? | `access-report`: per scope, the tools, entities and writes it has, next to the database grants the account holds, flagging grants wider than the model. Run it each quarter for the access review. | Planned |
| What third-party software is running? | CycloneDX SBOM in each package; pinned hashes for driver and plugin JARs. | Planned |
| All of the above, for one audit period | `evidence` command: one folder per period with the definition and fingerprint, capability diffs, access report, audit summary and SBOM. | Proposed |

## Worked example: SOC 2

A team on a SOC 2 Type II audit adds an AI order-entry agent over its sales database (the AdventureWorks sample). The auditor asks for the access review, a sample of changes and proof of change control:

1. **Access review (CC6.3).** `access-report` shows the reader and order-entry scopes, the tools each sees, and flags that the database account can read HR tables nothing exposes. The team narrows the grants and reruns it.
2. **Least privilege (CC6.1).** A reader asks the agent to ship an order. The tool isn't offered; a forced call is refused and audited.
3. **Authorized, accurate change (PI1).** The order-entry user places an order, adds a line, ships it. The audit shows the caller and versions before and after.
4. **Concurrent change (PI1).** A second agent gets `CONFLICT`, re-reads, and asks its user before doing anything.
5. **Confidential data (C1).** Correcting a customer's email is audited as "EmailAddress.emailaddress changed", without the address.
6. **The auditor's sample.** "Every change to sales orders on 3 December, who made it." One `jq` query over the audit log, reconciled with the order's revision number.
7. **Change control (CC8.1).** A PR adding `delete_order` shows up in the capability diff, and the live fingerprint changes after release.

The same walkthrough serves a SOX ITGC review of the same database, or an ISO 27001 surveillance audit, with different clause numbers.

## Talking points

- "With a SQL MCP server, your auditor has to trust the model. With Persidom MCP, your auditor reviews a list of tools."
- "Read-only unless you say otherwise, and only the writes you named."
- "An agent can't silently overwrite someone else's change; it has to ask a human."
- "What the agent can do is in git, reviewed like any other change."
- "One set of controls, mapped to SOC 2, ISO 27001, HIPAA, PCI DSS and the EU AI Act."

## What your team still owns

Identity provider and MFA, user provisioning and access reviews, log retention and monitoring, TLS and network controls, encryption at rest, database backups, risk assessments and policies, and vendor review of the AI client and model provider. Persidom MCP plugs into those controls; it doesn't replace them.

## Change log

| Date | Change |
|---|---|
| 2026-12-03 | First version, as "How EclipseLink MCP helps with SOC 2", with the evidence collection section. |
| 2026-12-03 | Made generic: organized by control, with a crosswalk to SOC 2, ISO 27001, HIPAA, PCI DSS, SOX, NIST 800-53, GDPR, EU AI Act, ISO 42001 and DORA. SOC 2 kept as the worked example. |
| 2026-12-17 | Renamed from "How EclipseLink MCP helps with compliance" when the project became Persidom MCP. |
