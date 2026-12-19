# Roadmap: tracked future work

Items agreed for later milestones, so they are not lost. Each one links to the spec section that describes it. When an item is scheduled (milestone *Next*), open a GitHub issue for it, link the issue in its row, and put the issue in a release milestone ([0.1.0](https://github.com/djclarke/Persidom-MCP/milestone/1), [0.2.0](https://github.com/djclarke/Persidom-MCP/milestone/2)). *Later* and *On request* items stay here, with no issue, until they are scheduled. Pull requests that implement an item reference its issue (see [CONTRIBUTING.md](../CONTRIBUTING.md#roadmap-items-and-issues)).

**Status** (second column):

| | Meaning |
|:-:|---|
| ✅ | Done. The item text is struck through; its ID and links stay readable. |
| 🚧 | Partly done. The notes say what is left. |
| 🔜 | Next: scheduled, with a GitHub issue. |
| ⏳ | Not started: planned for a later milestone, waiting on another item, or on request. |

**Up next**, by release milestone:

- [0.1.0](https://github.com/djclarke/Persidom-MCP/milestone/1), the install-the-skills-only path ([below](#two-ways-to-use-persidom-mcp)):
  ~~[P8](#packaging-spec-server-definition-35) ([#74](https://github.com/djclarke/Persidom-MCP/issues/74))~~ (done: [0.1.0-alpha.2](https://github.com/djclarke/Persidom-MCP/releases/tag/v0.1.0-alpha.2)),
  [P9](#packaging-spec-server-definition-35) ([#77](https://github.com/djclarke/Persidom-MCP/issues/77), done),
  ~~[D1 and D2](#definition-repositories-spec-server-definition-36) ([#94](https://github.com/djclarke/Persidom-MCP/issues/94)),
  [D6](#definition-repositories-spec-server-definition-36) ([#102](https://github.com/djclarke/Persidom-MCP/issues/102)),
  [D9](#definition-repositories-spec-server-definition-36) ([#103](https://github.com/djclarke/Persidom-MCP/issues/103)) and
  [D10](#definition-repositories-spec-server-definition-36) ([#104](https://github.com/djclarke/Persidom-MCP/issues/104))~~ (done:
  `check` and `repo`, [Your own repository](../docs/your-repository.md)). Every 0.1.0 item is done.
- [0.2.0](https://github.com/djclarke/Persidom-MCP/milestone/2):
  ~~[T1 and T2](#definition-tests-spec-server-definition-37) ([#98](https://github.com/djclarke/Persidom-MCP/issues/98))~~
  (done: `--test`, [Testing a definition](../docs/testing-a-definition.md)),
  ~~[C10](#credentials-spec-server-definition-53) ([#73](https://github.com/djclarke/Persidom-MCP/issues/73))~~ (done),
  ~~[L2](#locking-spec-server-definition-49) ([#75](https://github.com/djclarke/Persidom-MCP/issues/75))~~ (done),
  [M5](#connection-pool-and-monitoring-spec-server-definition-551-56) ([#76](https://github.com/djclarke/Persidom-MCP/issues/76)),
  ~~[E1](#eclipselink-versions) ([#139](https://github.com/djclarke/Persidom-MCP/issues/139))~~ (done),
  the rest of [S7](#samples-see-samplesreadmemd) ([#68](https://github.com/djclarke/Persidom-MCP/issues/68)),
  ~~[S8](#samples-see-samplesreadmemd) ([#119](https://github.com/djclarke/Persidom-MCP/issues/119))~~ (done),
  and the credential stores: ~~[C1 and C11](#credentials-spec-server-definition-53) ([#162](https://github.com/djclarke/Persidom-MCP/issues/162), OS keychain)~~ (done) and
  ~~[C7 and C12](#credentials-spec-server-definition-53) ([#163](https://github.com/djclarke/Persidom-MCP/issues/163), OpenBao wallet in Compose)~~ (done).

## Two ways to use Persidom MCP

Doug (2026-12-16, [decision U](decisions.md#u-two-ways-to-use-persidom-mcp)): both are supported.

1. **Clone the repository** (built today): build the runtime with Maven, run the samples, and run the skill from the
   clone, where Claude Code finds it through `.claude/skills/` and OpenAI Codex through `.agents/skills/`
   ([Getting started](../docs/getting-started.md)).
2. **Install the skills only** (partly built): install the skills from a plain skills download for any agent that supports
   Agent Skills, or as a Claude Code plugin (P9, done), with the released runtime JAR (P8), and run them to generate the MCP server definition into your own target git repository (D1, D2),
   with no clone and no Maven build. P8 and P9 are built: the skill works from any folder and downloads the runtime
   itself ([Install the skill](../docs/building-a-definition.md#install-the-skill)). D1 and D2, *Next*, complete the path.

Generating into a target repository (D1) works from a clone too, so the two paths produce the same result.

The second path, step by step ([decision J](decisions.md#j-the-new-user-journey), 2026-12-16):

| Step | The user | Roadmap |
|---|---|---|
| 1 | Installs the skills from the release artifacts | P8, P9 |
| 2 | Sets up what runs locally (Java 21 or later, git, Maven, JDBC driver, database access); the skill checks it | D9 |
| 3 | Creates the target repository, or lets the skill create it with `gh` or `glab` | D1, D6 |
| 4 | Walks through creating the server and its test cases, one commit per decision | D2, T3 |
| 5 | Tests and packages the server from within their own code base, on the pinned runtime | D10, T4, D7 |

The private [chinook-mcp-sample](https://github.com/djclarke/chinook-mcp-sample) repository is the first worked
example of steps 3 to 5 (no tests yet), generated with the runtime from the local Maven repository.

## Agent-neutral

Doug (2026-12-16, [decision N](decisions.md#n-agent-neutral-by-default)): Persidom MCP is agent-neutral by default,
with Claude as the worked example. The runtime already is (standard MCP over stdio and streamable HTTP, plain YAML and
XML definitions, a command line that works by hand, and a retrieval sample on LangChain4j with a local model). These
items keep the docs and the skill that way, and check them in other agents, Eclipse ones first.

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| N1 | ✅ | ~~Docs lead with "any MCP client", with Claude Desktop and Claude Code as worked examples next to Eclipse Theia, VS Code and your own agent~~ | Docs | **Done** (2026-12-16). Root README, [getting started](../docs/getting-started.md), [building a definition](../docs/building-a-definition.md) (where each agent finds the skill), [connecting clients](../docs/connecting-clients.md) (new VS Code section), sample READMEs. |
| N2 | ✅ | ~~The skill uses only the portable Agent Skills fields (`name`, `description`, `license`, `compatibility`) and keeps its logic in the runtime's commands; the clone links it from `.agents/skills/` as well as `.claude/skills/`~~ | Docs | **Done** (2026-12-16). `.agents/skills/` is read by OpenAI Codex and by VS Code's local agent. The skill says it needs a shell and Java, and how to proceed when the agent cannot run commands. |
| N3 | ⏳ | Try end to end and document: the skill in the Eclipse Theia IDE (Agent Skills are alpha in Theia AI), VS Code (GitHub Copilot) and OpenAI Codex; the server from VS Code over stdio and streamable HTTP | Later | Theia first. Record what each agent needs (skill folder, command approvals) in [building a definition](../docs/building-a-definition.md#use-the-skill), and any change to the skill's wording that one agent needs. Theia over streamable HTTP is in S7. |
| N4 | ⏳ | Keep the skill portable: validate it in CI with the Agent Skills reference validator (`skills-ref validate`), and move detailed reference material out of `SKILL.md` into `references/` files | Later | The [specification](https://agentskills.io/specification) recommends a `SKILL.md` under 500 lines and about 5,000 tokens; ours is under 500 lines but about 10,000 tokens, which costs more context in agents with smaller windows. |

## Credentials (spec: [server-definition 5.3](server-definition.md#53-secrets-and-credentials))

Done in the POC: `${env:...}` and `${file:...}` references, the `SecretResolver` plugin interface (`ServiceLoader`), rejecting literal passwords, and masking the password in the descriptor's `toString`.

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| C1 | ✅ | ~~`keychain` resolver: macOS Keychain, Windows Credential Manager, Linux Secret Service, `${keychain:NAME}` ([5.3.1](server-definition.md#531-os-keychain-keychain)) ([#162](https://github.com/djclarke/Persidom-MCP/issues/162))~~ | Next | **Done**: macOS and Linux call the OS's own tool (`security`, `secret-tool`); Windows calls `CredReadW` from PowerShell; no new library ([decision S29](decisions.md#s29-windows-credential-manager-without-jna)). Guide: [Your computer's keychain](../docs/connections-and-monitoring.md#your-computers-keychain). |
| C2 | ⏳ | `plugins/` folder and `--plugins <dir>` for resolver JARs, through a child classloader | Cloud packaging | Same pattern as `drivers/` (3.3). |
| C3 | ⏳ | `aws-sm` resolver: AWS Secrets Manager | Cloud packaging | Optional JAR. Authenticates with the workload's IAM role. |
| C4 | ⏳ | `azure-kv` resolver: Azure Key Vault | Cloud packaging | Managed identity. Own API, so its own scheme ([decision S28](decisions.md#s28-wallet-openbao-reached-through-vaults-api)); the licence of any Azure library is discussed before it is added. |
| C5 | ⏳ | `gcp-sm` resolver: GCP Secret Manager | Cloud packaging | Workload identity. |
| C6 | ⏳ | `oci-vault` resolver: OCI Vault | Cloud packaging | Instance or resource principal. |
| C7 | ✅ | ~~`openbao` resolver: OpenBao, and HashiCorp Vault through the same HTTP API, `${openbao:MOUNT/PATH#FIELD}` ([5.3.2](server-definition.md#532-openbao-openbao)) ([#163](https://github.com/djclarke/Persidom-MCP/issues/163))~~ | Next | **Done**: in the core JAR, plain HTTPS with the JDK's client, no vendor SDK. KV version 2; token or AppRole login, token revoked after startup. Guide: [A secrets server: OpenBao](../docs/connections-and-monitoring.md#a-secrets-server-openbao). Kubernetes and JWT login are C14. |
| C8 | ⏳ | Token-based database login: RDS IAM, Azure AD (Azure SQL, PostgreSQL), Cloud SQL IAM | Cloud packaging | A token provider hook that fetches a fresh token as connections are opened. Also enables rotation without a restart. |
| C9 | ⏳ | Oracle Wallet | Docs | The driver reads a wallet from the JDBC URL (`TNS_ADMIN`). Document it, and add a sample. |
| C10 | ✅ | ~~Refuse a `file` secret that other users can read ([#73](https://github.com/djclarke/Persidom-MCP/issues/73))~~ | Next | **Done**: a POSIX permissions check as each file secret is read; the server stops when the group or others can read it, with no opt-out ([decision C10](decisions.md#c10-a-secret-file-others-can-read-stops-the-server)); skipped where there are no POSIX permissions ([secret file permissions](../docs/connections-and-monitoring.md#secret-file-permissions)). |
| C11 | ✅ | ~~`persidom secret set` and `persidom secret check`: store a secret in the keychain without echoing it, and check that every reference in a definition resolves, without printing a value ([5.3.3](server-definition.md#533-the-secret-command)) ([#162](https://github.com/djclarke/Persidom-MCP/issues/162))~~ | Next | **Done**: the skill offers it for desktop servers. |
| C12 | ✅ | ~~Wallet in the AdventureWorks HTTP Compose sample: an OpenBao container, a one-shot init container, and a server that reads its database password from OpenBao ([5.3.2](server-definition.md#532-openbao-openbao)) ([#163](https://github.com/djclarke/Persidom-MCP/issues/163))~~ | Next | **Done**: the password leaves `compose.yaml`'s `mcp` service ([The wallet](../samples/adventureworks/http/README.md#the-wallet)). |
| C13 | ⏳ | Short-lived database logins from OpenBao's database secrets engine: a fresh PostgreSQL user per server start, revoked when its lease ends | Later | Needs the token provider hook (C8) to renew without a restart. |
| C14 | ⏳ | More `openbao` logins: Kubernetes service account, JWT/OIDC (for example a Keycloak client credentials token), TLS client certificate | On request | AppRole and token cover Compose and most VMs. |
| C15 | ⏳ | HashiCorp Vault as a tested target of the `openbao` resolver: a documented setup and a compatibility check | On request | Works through the same API ([decision S28](decisions.md#s28-wallet-openbao-reached-through-vaults-api)); not tested in CI, since Vault's BSL licence keeps its image out of our samples. |

## Packaging (spec: [server-definition 3.5](server-definition.md#35-building-packages-package))

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| P1 | ✅ | ~~`package --as jar`: bundled JAR with runtime, definition and drivers~~ | Packaging | **Done** (2026-12-12). No Java runtime included; unpacks its definition on first start. See [packaging](../docs/packaging.md). |
| P2 | ✅ | ~~`package --as mcpb --target ...`: desktop bundle per platform, default Eclipse Temurin JRE 21 unchanged~~ | Packaging | **Done** (2026-12-12). Connection settings as `user_config`; passwords `sensitive`. Install in Claude Desktop still to be tried on each platform. |
| P3 | 🚧 | `--jdk <target>=<dir>` (jlink) and `--runtime <target>=<dir>` overrides | Packaging | Any vendor, Java 21 or later. No GraalVM. **`--runtime` done** (2026-12-12, with P2); `--jdk` still to do. |
| P4 | ✅ | ~~`--writes none\|definition` and the bundle's *Allow changes* setting, default off~~ | Packaging | Narrows the definition's writes, never widens them. **Done** (2026-12-12, with P2): the setting passes `--allow-changes`. |
| P5 | ✅ | ~~`package --as image` on an `eclipse-temurin` base image~~ | HTTP milestone | **Done** (2026-12-12): build context plus `docker build` per Linux target, HTTP with OAuth on Eclipse Jetty (5.4). |
| P6 | ⏳ | Subset form of `--writes` (`Order:update`) | Later | Checked against the definition at startup. |
| P7 | ⏳ | Trim the default runtime with `jlink` | Later | Roughly halves bundle size. |
| P8 | ✅ | ~~Publish the runtime JAR as a GitHub Release (tagged builds, checksum), so trying Persidom MCP needs no clone or Maven build~~ ([#74](https://github.com/djclarke/Persidom-MCP/issues/74)) | Next | **Done** (2026-12-18): [`0.1.0-alpha.2`](https://github.com/djclarke/Persidom-MCP/releases/tag/v0.1.0-alpha.2) is published as a public pre-release with the runtime JAR, the skills zip and `SHA256SUMS`; [Getting started](../docs/getting-started.md#from-a-release) downloads it with no clone or Maven build. Proposed 2026-12-12. Release workflow built 2026-12-16 ([decision B](decisions.md#b-releases-start-as-github-drafts), [RELEASING.md](../RELEASING.md)): a manual run builds a draft release. `0.1.0-alpha.1` was published on 2026-12-16 under the old names, withdrawn on 2026-12-17 for the Persidom rename, and not published again. First step of the install-the-skills-only path ([above](#two-ways-to-use-persidom-mcp)); signing and provenance are listed in RELEASING.md under "Not done yet". |
| P9 | ✅ | ~~Ship the design-time skills without a clone, through two channels that carry the same `SKILL.md` files: a plain skills download (a zip of `skills/` attached to each GitHub Release, for any agent that supports Agent Skills, with the folder to copy it to for each agent) and an installable Claude Code plugin. Both fetch the released runtime JAR~~ ([#77](https://github.com/djclarke/Persidom-MCP/issues/77)) | Next, after P8 | **Done** (2026-12-18, [decision K](decisions.md#k-skills-ship-without-a-clone)). The skills zip is built by the P8 release workflow, with the release's version written into the skill. This repository is a Claude Code plugin marketplace named `persidom` (`/plugin marketplace add djclarke/Persidom-MCP`, then `/plugin install persidom-mcp@persidom`), and the plugin is pinned to each published release's tag and version by the `pin-release` workflow ([#125](https://github.com/djclarke/Persidom-MCP/issues/125)). The skill's `scripts/persidom-runtime.sh` downloads the runtime JAR of its release and checks it against `SHA256SUMS`, and fetches JDBC drivers from Maven Central with their checksum; in a clone it uses the clone's build. User guide: [Install the skill](../docs/building-a-definition.md#install-the-skill). Left for later: further channels such as a Theia or VS Code extension, on request. With D1 and D2, completes the install-the-skills-only path. |
| P10 | ⏳ | JVM launch defaults per package form: the image adds `-XX:MaxRAMPercentage=75` (the container runs only the server) and `-XX:+ExitOnOutOfMemoryError` (the orchestrator restarts it); the desktop bundle caps the heap (for example `-Xmx256m`) and uses the Serial GC for a small footprint; `package --jvm-options` changes them, and `package.json` records them | Later | Proposed (2026-12-16). Today every form runs `java -jar` on JVM defaults: 25% of the container's or machine's memory, G1 or Serial as the JVM picks. Size the caps from M5's measurements. Heap dumps stay off by default, because they hold row data. |
| P11 | ⏳ | User guide page "Running the JVM": heap sizing (roughly `pool.max` × `limits.maxRows` × row size, plus the shared cache of reference entities), GC choice (G1 for HTTP, Serial for desktop, ZGC only for large heaps), setting options with `JDK_JAVA_OPTIONS`, threads, and why heap dumps need care | Later, with P10 | Proposed (2026-12-16). `JDK_JAVA_OPTIONS` already works with every form but isn't documented. Threads: Jetty's platform thread pool stays, since `connection.pool.max` already bounds calls at the database. |
| P12 | ⏳ | Move the default runtime to Java 25 LTS, then try virtual threads for Jetty requests | Later | Proposed (2026-12-16). On Java 21, JDBC drivers pin virtual threads inside `synchronized` blocks; Java 24 and later no longer pin there. Keep Java 21 as the minimum. See [Java versions](#java-versions) (V4). |
| P13 | ⏳ | `package` also writes the [MCP Registry](https://registry.modelcontextprotocol.io) `server.json` for a generated server: name, title, description and version from the descriptor, a `packages` entry for each form built (`oci` for `--as image`, `mcpb` with its `fileSha256` for `--as mcpb`), and `remotes` for a hosted HTTP endpoint the user names. The image gets the `io.modelcontextprotocol.server.name` label the registry checks. The user publishes it with the registry's `mcp-publisher` CLI or a CI step | Later, after P8 and D4 | Proposed (2026-12-17, [S22](open-questions.md#s22-listing-generated-servers-in-the-mcp-registry)). Persidom itself is not listed there: it is a factory and runtime with no tools until it has a definition. Each generated server, such as the Chinook sample, can be its own entry. Registry constraints (checked 2026-12-17; the registry is still in preview): the name is reverse-DNS, `io.github.<user>/<server>` proven by GitHub sign-in or a domain the publisher proves; packages come only from public registries (npm, PyPI, NuGet, crates.io, Docker Hub, GHCR, Quay and a few cloud registries, MCPB on GitHub or GitLab Releases); there is no Maven or plain JAR type, so the image and the MCPB bundle are the listable forms. The `server.json` version follows the generated server's version ([#117](https://github.com/djclarke/Persidom-MCP/issues/117)), not the runtime's. |
| P14 | ⏳ | List Persidom MCP in the frameworks or builder sections of community MCP lists (for example the awesome-MCP lists), not in the server registry | After P9 | Proposed (2026-12-17). Worth doing once the no-clone path (P8, P9) works, so a reader can try it without building. |

## Definition repositories (spec: [server-definition 3.6](server-definition.md#36-generating-into-a-git-repository))

Until D1 the skill ran inside a clone of this repository and `init` wrote the definition to a local folder; the docs said
a definition is "reviewed in git", but nothing created a repository, a branch or a commit. Once the runtime is a release
(P8) and the skill a plugin (P9), users no longer work inside our clone, so the definition should go where their own
work lives: a git repository they choose (Doug, 2026-12-16). Proposed (2026-12-16). D1, D2, D6, D9 and D10 are done (2026-12-19), as part of the install-the-skills-only path ([above](#two-ways-to-use-persidom-mcp)): the runtime's `check` and `repo` commands, which the skill drives ([Your own repository](../docs/your-repository.md)); the rest are not scheduled yet. Dependencies: `git` and Java 21, plus Maven for the build file (D10). `gh` or `glab` is optional and used only to create the repository (D6) or open a pull
request; without it, the skill pushes with `git` and the user's existing credentials, and the user opens the request.
The user creates the target repository, or the skill does with `gh` or `glab` after asking ([decision J](decisions.md#j-the-new-user-journey)). The runtime JAR takes no git dependency; where it needs git (D5) it uses Eclipse
JGit.

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| D1 | ✅ | ~~Skill: generate into a target git repository the user chooses, an existing one the user has created (a local checkout, or one the skill clones), at a path in it (for example `mcp/<name>/` beside their application), on a new branch~~ ([#94](https://github.com/djclarke/Persidom-MCP/issues/94)) | Next, with P9 | **Done** (2026-12-19): `repo start` checks the repository and the path and switches to `persidom/<name>`; it clones a URL with the user's own git. The core case. The skill asks for the repository and path once, refuses a dirty working tree or a path that already holds other files, and never commits to the default branch. Works with any git host, since it only needs `git`. The skill never creates the repository: for a new one, the user creates an empty repository on their host first ([decision D](decisions.md#d-the-user-creates-the-target-repository), 2026-12-16). |
| D2 | ✅ | ~~Skill: commit each accepted step (`init`, each `edit`, queries, reports, writes) with a clear message naming the change, and write a `.gitignore` in the definition folder for driver JARs, local secret files and `target/`~~ ([#94](https://github.com/djclarke/Persidom-MCP/issues/94)) | Next, with D1 | **Done** (2026-12-19): `repo commit` validates, then commits the definition folder with `<step>: <change>`, the decisions in the body and the three trailers; the first commit writes the `.gitignore`. The commits are the approval trail: each one is a change the user accepted, with `--validate` passing, and its message records the question asked and the user's answer ([3.6.1](server-definition.md#361-commit-messages-record-the-decisions), [decision R](decisions.md#r-decisions-are-recorded-in-the-commits)). Step commits are kept, never squashed. The definition never holds a secret (5.3), so it is safe to commit as is. Whether drivers are committed stays the user's choice (3.3); the default leaves JARs out. |
| D3 | ⏳ | Skill: optionally push the branch and open a pull request (or merge request) with the user's own sign-in: `gh` for GitHub, `glab` for GitLab, plain `git push` for any other host | With D1 | Never asks for or stores a token; it uses whatever the user's git and CLI are already signed in with. The request's description lists the tools, writes, entity kinds and the definition fingerprint. |
| D4 | ⏳ | CI template written by the skill: on every pull request, run `--validate` against a test database (or the descriptor and model checks alone when CI has no database); on a version tag, `package --as image` and publish to the repository's container registry | After P8 | With T4, it also runs the definition's tests (`--test`). GitHub Actions and GitHub Container Registry first, since the template only downloads the released runtime JAR (P8) and a Temurin JDK; GitLab CI next. Any OCI registry works. Database credentials come from the CI system's secrets, never the repository. Downloads the runtime release the definition pins (D7) and checks its checksum. |
| D5 | ⏳ | Tie the audit's definition fingerprint (A1) to a commit: `package` records the commit and whether the tree was clean in `package.json` (read with Eclipse JGit, not the `git` command), the startup line and audit records carry it when known, and `--validate` prints the fingerprint | With D4 | An auditor can then check out the exact definition that served a call. The fingerprint already covers only the definition folder (5.5), so a definition inside a larger application repository still has a stable fingerprint. Works without git too: the commit is simply absent. |
| D6 | ✅ | ~~Skill: create the target repository on the host with the user's own `gh` or `glab` sign-in, after asking, when that CLI is installed and signed in; otherwise the user creates it~~ ([#102](https://github.com/djclarke/Persidom-MCP/issues/102)) | Next, with D1 | **Done** (2026-12-19): `repo create <name> [--host gitlab]`, private with a README, cloned; only after the skill asks. Moved to Next by [decision J](decisions.md#j-the-new-user-journey) (2026-12-16), amending [decision D](decisions.md#d-the-user-creates-the-target-repository). Private by default. Only where the skill runs on the user's machine with their sign-in; a cloud session asks the user to create it. |
| D7 | ⏳ | Runtime version pin: `runtime: <version>` in the descriptor, written by `init`; startup and `--validate` refuse an older runtime or another major version and log a newer one; `package` and the CI template use the pinned release ([3.6.2](server-definition.md#362-which-runtime-a-definition-needs), [S21](open-questions.md#s21-runtime-version-pin)) | With P8 | Proposed (2026-12-16). Today a definition names only its format (`apiVersion`), so it runs on whatever runtime starts it. Without a pin, nothing in a definition repository says which Persidom MCP it was tested with. |
| D8 | ⏳ | Skill: `upgrade` step that moves a definition to a newer runtime release: reads the release notes, changes `runtime`, runs `migrate` when the format changes, runs `--validate` and `--test`, and commits the result as one reviewed step | After D7 | Proposed (2026-12-16). `migrate` is built with the first format change (there is no `v2` yet). Renovate or similar can open the same change on each release; that is the user's choice. |
| D9 | ✅ | ~~Skill: check what runs locally before it starts (Java 21 or later, git, Maven, the database's JDBC driver, that the database answers, and optionally `gh` or `glab`), and say how to get each missing piece for the user's platform~~ ([#103](https://github.com/djclarke/Persidom-MCP/issues/103)) | Next, with D1 | **Done** (2026-12-19): `check`, with install hints per platform (Eclipse Temurin for Java). Proposed (2026-12-16), step 2 of [decision J](decisions.md#j-the-new-user-journey). Checks only; it installs nothing without asking. |
| D10 | ✅ | ~~Skill: write a build file into the target repository that pins the runtime (D7), fetches it and the JDBC driver, and lets the user test and package from their own code base: `mvn verify` runs `--validate` and `--test`, `mvn package` runs `package`~~ ([#104](https://github.com/djclarke/Persidom-MCP/issues/104)) | Next, with D2 | **Done** (2026-12-19): `repo build-file`. The runtime is fetched as a release asset with Maven's antrun plugin and checked against `SHA256SUMS`, since it is in no Maven repository; `--test` joined `mvn verify` with T1/T2 ([#98](https://github.com/djclarke/Persidom-MCP/issues/98), 2026-12-19). Proposed (2026-12-16), step 5 of [decision J](decisions.md#j-the-new-user-journey). Maven first (no code; it only runs the runtime JAR); Gradle on request. The runtime comes from its release (P8), installed into the local Maven repository, as in the chinook-mcp-sample repository. CI (D4) then runs the same build. |

## Definition tests (spec: [server-definition 3.7](server-definition.md#37-definition-tests-tests))

Before T1 and T2, a definition had structural checks only: `--validate` loads the model and confirms that every query, report and
write resolves against the database (6), and `call` runs one tool by hand, with writes as a dry run unless `--commit`
is given (7.5). The samples' `SCENARIOS.md` files are prompts run by hand, with no expected results. Nothing in a
definition says "this call should return this", so a later edit, a database change or a runtime upgrade can change what
agents see without anyone noticing. These items let a user keep domain tests for their own mappings, queries, reports
and writes beside the definition, in their own repository (D1), and run them by hand or in CI (D4). Proposed
(2026-12-16, Doug). Tests are plain YAML run by the runtime's command line, so they work the same whichever agent or
person wrote them ([decision N](decisions.md#n-agent-neutral-by-default)). Open points: [S20](open-questions.md#s20-definition-tests).

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| T1 | ✅ | ~~Test files `tests/*.yaml` in the definition: one or more steps, each calling a tool with arguments, with assertions on the JSON result (row counts, key fields, the shape of items, an expected error such as `CONFLICT`, `PRECONDITION_FAILED` or a refused write); a step can use values from an earlier step's result~~ ([#98](https://github.com/djclarke/Persidom-MCP/issues/98)) | Next | **Done** (2026-12-19): [Testing a definition](../docs/testing-a-definition.md). Format in spec 3.7: `error`, `count`/`minCount`/`maxCount`, `fields` (values, `in`, `matches`, `present`, `absent`, list counts) and `shape`, with `[0]` and `[*]` paths and `${step.path}` references. Assertions are structural; golden files are not built (S20). `tests/` is left out of the definition fingerprint and out of packages, since tests don't change what is served. |
| T2 | ✅ | ~~`--test` runner: runs every test (or the ones named) through the same tool code as an MCP call, prints pass and fail per test, exits non-zero on a failure, and writes JUnit XML for CI with `--test-report <dir>`; each test runs in one transaction that is rolled back, so write tests can be run again and leave no rows, history or change records~~ ([#98](https://github.com/djclarke/Persidom-MCP/issues/98)) | Next, with T1 | **Done** (2026-12-19). Writes commit as for an agent inside the test's transaction, which is rolled back; each step runs under a savepoint, so an expected error does not end the test. A write the account may not make skips the test (S20), as does `skip: <reason>`. Runs against the database in the descriptor, which for tests should be a test database (S20). The build file (D10) runs it in `mvn verify` with the report in `target/persidom-tests/`; the chinook-mcp-sample repository picks that up when it next regenerates its build file on a release. |
| T3 | ⏳ | Skill: write a test for each query, report and write the user accepts, from the example call it already showed them, so the user approves the expected result once; the skill says what the test asserts and why (stable fields, not today's totals) | With D2 | Committed in the same commit as the tool it checks (D2). The skill runs `--test` after each step, as it runs `--validate`. Also adds a `CONFLICT` test for each locked write, from the stale-version case. |
| T4 | ⏳ | The CI template (D4) runs `--test` after `--validate` on every pull request, and publishes the JUnit report | With D4 | Needs a test database in CI (S20); without one, CI runs `--validate`'s model checks only and reports the tests as skipped. |
| T5 | 🚧 | Turn the samples' `SCENARIOS.md` into `tests/` in their definitions (Chinook first, then AdventureWorks), run in this repository's CI, as the worked example of domain tests | After T2 | **Started** (2026-12-19): the Chinook music store has five tests (scenarios 1 to 3, a report and refused writes) and the order desk two, run by this repository's build on H2 (`DefinitionTestsTest`, `OrderDeskSampleTest`). Still to do: the rest of the scenarios, a PostgreSQL CI run, AdventureWorks. Each scenario's tool sequence becomes a test, with its numbers as assertions where the sample data is fixed. Chinook runs in CI on PostgreSQL; AdventureWorks waits for its database image (S4, S5). Scenarios 6 and 7 (history, as-of) need history turned on. |
| T6 | ⏳ | Fixture data for tests: a test can create the rows it reads through write tools in its own rolled-back transaction, and read entities with history `asOf` a fixed time, so assertions need not depend on rows other people change | Later | Write fixtures need the definition's write operations (a read-only definition has none) and a database account that may write; as-of reads need history (2.10). Seed scripts stay the user's own (S20). |

## HTTP and OAuth (spec: [server-definition 5.4](server-definition.md#54-http-endpoint-and-oauth))

Phases in order; sizes are rough working days.

| # | | Item | Size | Notes |
|---|:-:|---|---|---|
| H1 | ✅ | ~~Stateless streamable HTTP on embedded Jetty, health endpoints, Origin check, localhost-only without auth~~ | 2 to 3 | **Done** (2026-12-10). Usable with MCP Inspector locally. |
| H2 | ✅ | ~~OAuth resource server: protected resource metadata, `401`/`403` challenges, JWT validation (Nimbus), audience, write scope per caller, caller in the audit~~ | about 5 | **Done** (2026-12-10): `HttpTransportTest` with in-test keys; write claim can be a nested role claim. The audit record's shape is the audit work (A1 to A3). |
| H3 | ✅ | ~~Writable entities never shared-cached; two-instance `CONFLICT` test~~ | 1 | **Done** (2026-12-10). Startup check in `ToolService`. Since K7 the mapping file sets each entity's cache, and a `writable` entity with a shared cache is refused at startup. |
| H4 | ✅ | ~~`package --as image` (P5) and a Compose sample with Keycloak realm import and PostgreSQL~~ | 3 to 4 | **Compose sample done** (2026-12-10) as `samples/adventureworks/http`, with a Dockerfile that builds the server from the checkout and `demo.sh`. **`package --as image` done** (2026-12-12, P5). |
| H5 | ⏳ | Claude custom connector end to end; setup pages for Entra ID, Okta, Auth0, Keycloak | about 2 | Longer if a provider needs workarounds. |
| H6 | ⏳ | Later: opaque tokens (introspection), metrics (M2), per-caller row filters and multitenancy (security model) | | |
| H7 | ⏳ | Browser sign-in from Claude Code and other native clients: a sample realm client that accepts loopback redirects on any port (or a client ID metadata document), tried with `claude mcp add --transport http` and no `--header` | about 1 | Proposed (2026-12-12), from the [connectivity guide](../docs/connecting-clients.md). Today the HTTP sample passes a token from a demo-only password grant in a header, which expires after an hour. |
| H8 | ⏳ | Okta setup page and smoke test: the existing OAuth resource server (H2) with Okta as the issuer, by configuration only (issuer, audience, write claim) | about 1 | Proposed (2026-12-14). The Okta part of H5, done first. Keycloak stays the default sample: it is free and runs locally. Okta's agent identity features ([Agent SSO](https://okta.com/newsroom/press-releases/okta-brings-first-class-identity-to-ai-agents-with-agent-sso/), [Cross App Access](https://www.okta.com/ko-kr/newsroom/articles/cross-app-access-extends-mcp-to-bring-enterprise-grade-security-to-ai-agents/), now an MCP authorization extension) work in the authorization server; agents still present ordinary access tokens, so they need no server change. |
| H9 | ⏳ | Clustered deployment: running several HTTP instances as one service, including whether and how to cache rarely changed entities across instances | | Proposed 2026-12-16 (Doug), not yet designed. Starting points from the first look ([PR 109](https://github.com/djclarke/Persidom-MCP/pull/109)): EclipseLink cache coordination only sees writes made through the cluster's own instances, so it cannot keep `reference` or `external` data fresh; a channel should be generally available, need minimal extra infrastructure and not be tied to one database vendor (which rules out brokers, multicast and vendor-only change notification as the default); the change-record table (2.10) already carries the entity and key of every write in its own transaction, so polling it is one vendor-neutral option. |
| H10 | ⏳ | Request limits: per source address and per caller, with `429` and `Retry-After`; failed sign-ins limited much harder than calls with a valid token | Later | Proposed (2026-12-18). Eclipse Jetty 12.1's [`DoSHandler`](https://javadoc.jetty.org/jetty-12.1/org/eclipse/jetty/server/handler/DoSHandler.html) (leaky bucket per client) in front of the OAuth filter, so no new library. Each refusal is a security event (X1). The same as X7, listed here with the HTTP items. |

## Entity kinds and multitenancy (spec: [server-definition 2.8](server-definition.md#28-entity-kinds-reference-external-and-writable) and [2.9](server-definition.md#29-multitenancy))

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| K1 | ✅ | ~~`mcp.kind` and `edit set-kind`; the runtime maps kinds to EclipseLink read-only and cache settings; `describe_entity` reports the kind~~ | **Built** (2026-12-10) | Default `external` keeps today's behavior. Every sample marks the entities it writes `writable`. |
| K2 | ✅ | ~~Startup and `edit` rules: `tools.writes` only on writable entities; reference entities refer only to reference entities; `copy` reads its source from the database~~ | **Built** (2026-12-10) | `copy` sources were already read with a refresh. The multitenancy rules came with K3. |
| K3 | ✅ | ~~`edit multitenant` (single table, table per tenant) and descriptor `tenancy.tenant` for stdio, with the relationship rules~~ | **Built** (2026-12-12) | `MultitenancyTest` runs the order desk with a `TENANT_ID` column (PRODUCT shared) and with a schema per tenant, and proves one tenant never sees, finds, reports on or writes another's rows. User guide: [multitenancy.md](../docs/multitenancy.md). Not yet: row history on tenant entities, a tenant column in the key, integer tenant columns. The AdventureWorks sample (S1) waits for K4, so its HTTP deployment can take the tenant from the token. |
| K4 | ⏳ | `tenancy.claim` from the validated token | With H2 (OAuth) | The OAuth resource server is built (H2). The call context already carries a tenant, and `ModelRuntime.createEntityManager(tenant)` sets it per call, so a single-table model needs only the claim read and checked. A table per tenant initializes its descriptors for one tenant, so it will need a runtime (EntityManagerFactory) per tenant, created on first use. |
| K5 | ✅ | ~~Desktop bundle asks for the tenant (`user_config`)~~ | With P2 | **Done** (2026-12-12): a `${env:...}` in `tenancy.tenant` becomes the *Tenant* field. |
| K6 | ✅ | ~~Skill step: classify each entity's kind and tenancy~~ | **Built** (2026-12-12) | Step 5 asks once whether the database is multitenant, and asks nothing more about tenancy if it is not. If it is, it asks once how tenants are kept apart, adds `tenancy`, then asks per entity whether it belongs to a tenant or is shared. |
| K7 | ✅ | ~~Each kind's EclipseLink settings (`read-only`, `<cache>`, `<expiry>`) written into the entity's mapping file by `init`, `edit set-kind` and `migrate`; startup checks them against the kind instead of applying them~~ ([#137](https://github.com/djclarke/Persidom-MCP/issues/137)) | 0.1.0 | **Built** (2026-12-18), [decision E](decisions.md#e-entity-kinds-write-their-eclipselink-settings-into-the-mapping-file). Files that state none still get them applied, with a warning naming `persidom migrate`. The in-repo samples are migrated; `chinook-mcp-sample` follows after the next release. |

## Locking (spec: [server-definition 4.9](server-definition.md#49-optimistic-locking))

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| L1 | ✅ | ~~Changed-attributes locking: `edit lock-changed`, `expected` input on update and delete, field-locking policies, `CONFLICT` naming the changed attributes~~ | Done (2026-12-10) | Tests: two writers on the same column conflict; on different columns both succeed; floating-point and LOB attributes refused. |
| L2 | ✅ | ~~AdventureWorks or Chinook: one write on a version-less table using it ([#75](https://github.com/djclarke/Persidom-MCP/issues/75))~~ | Done (2026-12-19) | AdventureWorks `update_address` on `person.address`, left as published (no version column): `edit lock-changed Address` in `shape.sh`, scenario 6 in its SCENARIOS.md (different columns both succeed; the same column is `CONFLICT`, refresh, decide with the user), and `AdventureWorksSampleTest` on PostgreSQL. The retrieval agent sample's `update_customer` uses it on H2 (2026-12-10). |

## Change history and evidence (spec: [server-definition 2.10](server-definition.md#210-change-history-and-change-records))

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| E1 | ✅ | ~~`edit history` and the runtime's `HistoryPolicy` from `mcp.history`; DDL and grants printed for the DBA; startup checks the table~~ | **Built** (2026-12-10) | History for an entity locked through another needs the lock holder's. Database time; every attribute kept, confidential ones included ([S13b](decisions.md#s13b-row-history-keeps-every-attribute)). Chinook runs without history and turns it on as a separate step (`enable-history.sh`, `db/history-*.sql`) to show the impact. |
| E2 | ✅ | ~~Change records: descriptor `audit.changes`, one row per write call in the same transaction~~ | **Built** (2026-12-10) | Caller from `audit.caller` on stdio, from the token with H2 (`CallContext`). |
| E3 | ✅ | ~~Privilege check: warn when the account can update or delete history and change tables~~ | **Built** (2026-12-10) | JDBC `getTablePrivileges`; `UPDATE (row_end)` alone is allowed on history. |
| E4 | ✅ | ~~`audit: values` and `confidential` attribute flags~~ | **Built** (2026-12-10) | `edit audit <Entity>.<attr> values\|confidential\|none` (`mcp.audit`). Old and new values only for `values` attributes; also decides what audit lines show. |
| A1 | ✅ | ~~Structured JSON audit record per call: caller, request id, rows, outcome, definition fingerprint~~ | **Built** (2026-12-10) | stderr; spec 5.5. |
| A2 | ✅ | ~~Argument masking: every value masked unless its attribute is marked `values` or is a key; `confidential` never shown~~ | **Built** (2026-12-10) | Report and query parameters and cursors always masked. |
| A3 | ✅ | ~~Write audit: versions before and after and changed attribute names in the audit record and the change table~~ | **Built** (2026-12-10) | With E2. |
| A4 | ⏳ | Agent identity in the audit: record the calling agent apart from the human, the client id (`azp` or `client_id`) and, when an agent acts for a user, the RFC 8693 `act` claim, next to the token subject, in the audit record and the change table | Later | Proposed (2026-12-14). Vendor neutral, works with any identity provider. Lets evidence show which agent made a change for which person, including agents signed in through Okta Agent SSO or Cross App Access (H8). |
| E5 | ✅ | ~~As-of reads: `asOf` on read tools through `AsOfClause`~~ | **Built** (2026-12-10) | `find_entity` and `query_entities` on a historical session; paths into entities without history refused. Named queries later. Chinook scenario 7. |
| E7 | ✅ | ~~`entity_history` read tool: the versions of one row, with `row_start` and `row_end`, through the same type contract and audit masking~~ | **Built** (2026-12-10) | Lets an agent answer "what was it before, and when did it change" without SQL. Chinook scenario 6. |
| E6 | ✅ | ~~Skill: require locks, recommend history and change records for each writable entity~~ | **Built** | Commands land with E1 and E2. |

## Samples (see [samples/README.md](../samples/README.md))

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| S1 | ⏳ | AdventureWorks multitenancy: one tenant per territory group (North America, Europe, Pacific), product catalogue shared | With K4 | `db/overlay.sql` adds and fills the column; `shape.sh` adds `edit multitenant`. Waits for K4: the sample's HTTP deployment would otherwise serve every caller as one tenant. |
| S2 | ✅ | ~~AdventureWorks entity kinds: catalogue and lookup tables `reference`, products `external`, orders `writable`~~ | **Built** (2026-12-10) | `shape.sh` sets every entity's kind; SpecialOffer with a 1h TTL. SalesTerritory stays `external` (running sales totals). `set-kind` takes several entities for mutually referring ones. |
| S3 | 🚧 | AdventureWorks history: an EclipseLink-maintained history of sales orders and lines in an `audit` schema, plus change records, for as-of reads and the compliance walkthrough | With E1 and E2 | Its own effective-dated tables are queryable today. |
| S4 | ⏳ | Publish the AdventureWorks database image (for example to GitHub Container Registry) so `docker compose up` needs no build | Packaging | Built by CI from `db/`. |
| S5 | ⏳ | Run the AdventureWorks tests in CI against the image | With S4 | Today they run when `AW_DB_URL` is set. |
| S6 | ✅ | ~~AdventureWorks over HTTP with OAuth: a Keycloak realm with a reader and an order entry user, only the second holding `adventureworks:write`~~ | With H2 | **Done** (2026-12-10): [samples/adventureworks/http](../samples/adventureworks/http/README.md). |
| S7 | 🚧 | Agentic retrieval demo with a local model ([#29](https://github.com/djclarke/Persidom-MCP/issues/29)): an order schema, a Java host (LangChain4j) running a logged agent loop as the MCP client, Ollama with Qwen3 8B, fully offline; model endpoint by configuration only | Next | **Built** (2026-12-10): [samples/retrieval-agent](../samples/retrieval-agent/README.md). Walkthrough video in its README; the same chat in the Eclipse Theia IDE (`theia/setup.sh`); agents may add and rename customers (`create_customer`, `update_customer` with changed-attributes locking), off in the scripted demo with `--writes none`. Still to do ([#68](https://github.com/djclarke/Persidom-MCP/issues/68)): record traces from real runs in the README, check the Theia setup in real Theia, refresh the walkthrough for writes; optionally the same over streamable HTTP, for both the LangChain4j agent and Theia (whose remote MCP settings take a URL and a token or OAuth), as listed in the [connectivity guide](../docs/connecting-clients.md). |
| S8 | ✅ | ~~Event-driven agent sample: a watcher polls named queries through MCP without a model and starts an agent when a row starts matching (an order becomes overdue, a customer cancels one); PostgreSQL, LangChain4j, Ollama with Qwen3 8B~~ | Next | **Done** (2026-12-19, [#119](https://github.com/djclarke/Persidom-MCP/issues/119)): [samples/event-agent](../samples/event-agent/README.md), on the retrieval agent's data moved to PostgreSQL. Read-only; briefs go to files. The README has a recorded run with `qwen3:8b`; recording it found a server bug (named queries by primary key were refused) and led to `report_order_value` and a customer filter on `overdue_orders`. Proposed next, not decided: declared watches served as events of the MCP [Events extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md) (poll first, client-held cursor), with the PostgreSQL `NOTIFY` triggers of cache coordination only waking a watch early. |

## Connection pool and monitoring (spec: [server-definition 5.5.1, 5.6](server-definition.md#56-scaling-and-availability))

For HTTP deployments, where one pool and one database account serve every caller.

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| M1 | ✅ | ~~`connection.pool` `min`, `max`, `waitSeconds` with defaults per transport; admission of at most `max` calls; `BUSY` error; pool numbers in `/health/ready`, `--validate` and the startup line; `waitMs` in audit records~~ | **Done** (2026-12-10) | `ConnectionPoolTest`. Also fixed the pool sizes, which were never applied before (EclipseLink ran 32 connections). |
| M2 | ✅ | ~~OpenTelemetry metrics: tool call duration and errors per tool, pool gauges, wait time, `BUSY` count; Prometheus endpoint on its own port, or OTLP over HTTP~~ | **Done** (2026-12-10) | [S15](decisions.md#s15-performance-monitoring). `MetricsTest`, including a fake OTLP collector. Off by default. |
| M3 | ✅ | ~~EclipseLink `SessionProfiler` adapter: database time per entity and query kind, slow queries logged and counted without SQL~~ | **Done** (2026-12-10) | `QueryProfiler`. |
| M4 | ⏳ | External `DataSource` (HikariCP or JNDI) for idle timeout, max lifetime and test on borrow | Later | Admission stays in front of it. |
| M5 | 🚧 | Load test: many concurrent agents against the AdventureWorks HTTP sample on PostgreSQL, to check the defaults; add Prometheus to its Compose file ([#76](https://github.com/djclarke/Persidom-MCP/issues/76)) | Next | Record results in the sample's README. Also record heap use per concurrent call and GC pauses, to size the JVM defaults in P10. The first run of the load harness (W1, W2); later runs follow [Load testing](#load-testing). **Prometheus done** (2026-12-16, with M8); the load test and its recorded results are still to do. |
| M6 | ⏳ | OTLP traces per tool call, with the audit `requestId` | Later | |
| M7 | ✅ | ~~Pool sizing signals: idle connections and `pool.min` (`db.client.connection.count` state `idle`, `db.client.connection.idle.min`), the peak in use between exports (`persidom.connection.peak_used`), and connections opened and closed (`eclipselink.connection.opens`, `.closes`, from EclipseLink's profiler); sizing rules in the guide~~ | **Done** (2026-12-16) | `MetricsTest`. EclipseLink keeps at most `pool.min` connections open between calls, so steady opens under load mean `min` is too low. Idle timeout and maximum lifetime still need M4. Guide: [sizing the pool](../docs/connections-and-monitoring.md#sizing-the-pool). |
| M8 | ✅ | ~~Metrics demo: a `monitoring` Compose profile in the AdventureWorks HTTP sample with Prometheus and a provisioned Grafana dashboard (tool calls, errors, pool, pool sizing, EclipseLink query time), and `load.sh` (reads, a `CONFLICT`, a pool driven into `BUSY`, then the exported names and labels)~~ | **Done** (2026-12-16) | [Watch it run](../samples/adventureworks/http/README.md#watch-it-run-metrics). First run on a Mac (2026-12-16) found fixes, made in the follow-up: `load.sh` JSON on macOS bash 3.2, a demo pool with no wait so `BUSY` shows, counts of first-time errors, Grafana provisioning mounts. |
| M11 | ⏳ | Reconnect after a database failover on any database: EclipseLink's connection health check on error (with the platform's ping SQL), query retry count and delay between reconnect attempts, set through `connection.pool` | Later | Portable, so it also covers PostgreSQL HA (a primary switchover behind a virtual IP or proxy). Retries only reads and calls that have not committed; a write that fails mid-commit is reported, never retried, so the agent re-reads as on `CONFLICT` (4.9). Oracle RAC adds FAN and replay (O7). Proposed 2026-12-16. |
| M13 | ✅ | ~~No-monitoring mode: `init` writes `monitoring.metrics: none`; with `none` no OpenTelemetry class loads, and `package` leaves the OpenTelemetry and Prometheus libraries out of the server JAR; a server without them that is asked for metrics stops with a clear message~~ | **Done** (2026-12-16) | [S23](decisions.md#s23-no-monitoring-by-default). `NoMonitoringTest` runs the server without the libraries on its class path. Guide: [running with no monitoring](../docs/connections-and-monitoring.md#running-with-no-monitoring). |

## Load testing

Proposed (2026-12-18, Doug asked for load testing infrastructure). Today `load.sh` in the AdventureWorks HTTP sample
(M8) drives a short scripted story for the metrics demo; it is not a load test. These items make load tests repeatable,
so each release can say how it performs and a change that slows it down is noticed. They run against the AdventureWorks
HTTP sample on PostgreSQL, with its Keycloak realm and its `monitoring` profile, so Grafana shows the run as it happens.
Load tests run on demand (a developer runs `-Pload` against the sample), not in CI, for now (Doug, 2026-12-18). The harness never ships in the runtime JAR. It uses Jetty Load Generator ([decision S26](decisions.md#s26-load-test-tool)).

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| W1 | ⏳ | Load harness: a `load/` Maven module (profile `-Pload`, not part of the runtime build) where each virtual user is an agent: it gets its own token from the sample's Keycloak realm, then sends MCP `tools/call` requests over streamable HTTP | With M5 | Tool ([decision S26](decisions.md#s26-load-test-tool), 2026-12-18): the Eclipse Jetty team's [Jetty Load Generator](https://github.com/jetty-project/jetty-load-generator) (EPL-2.0 or Apache 2.0, on the same Jetty `HttpClient` the runtime uses) with a small agent layer of our own. The server is stateless, so every call is a plain `POST /mcp` and needs no MCP session. M5 ([#76](https://github.com/djclarke/Persidom-MCP/issues/76)) is its first run. |
| W2 | ⏳ | Agent workload profiles from the sample's `SCENARIOS.md`: a browsing agent (`describe_entity`, `query_entities`, `find_entity`), a reporting agent (named reports), and an order entry agent (`create_order`, `add_order_line`, and the re-read after a `CONFLICT`), with think time between calls and a configurable mix | With W1 | Real tool sequences, not one tool hammered. Two order entry agents on the same order make real `CONFLICT`s, which must stay errors the agent handles, never server failures. |
| W3 | ⏳ | Recorded results: each run writes a summary (p50, p95, p99 per tool, calls per second, error and `BUSY` rates, pool wait, heap and GC pauses) next to the definition fingerprint and runtime version; a release's results go in `load/results/` and a compare step flags a slowdown | After W1 | Feeds P10 (JVM defaults) and the pool sizing rules in the guide. Numbers come from Gatling and the server's own metrics (M2, M7), so they agree with Grafana. |
| W4 | ⏳ | CI smoke load: a short run (about a minute) in GitHub Actions on a PostgreSQL service and the built JAR, with thresholds | On request | Doug (2026-12-18): load tests run on demand, not in CI, for now. If added later, advisory only, like the EclipseLink 6.0 job (E1): shared runners are too noisy to block a merge. |
| W5 | ⏳ | Soak test: hours at moderate load, watching heap growth, connections opened and closed, and pool waits | Later | Finds leaks the short runs cannot. Run on a developer machine or a cloud VM, not in CI. |
| W6 | ⏳ | Load with hostile traffic: invalid and expired tokens, and write calls without the write scope, mixed with normal agents | With X1 and X7 | Checks that refusals stay cheap, that security events and their flood control (X3) keep up, and that valid callers keep their latency while an attack runs. |
| W7 | ⏳ | Several instances behind a load balancer | With H9 | Concurrent writes across instances (`CONFLICT`), and the cache of `reference` entities per instance. |

## Security events and attack detection

Proposed (2026-12-18). Doug asked whether requests that fail authentication (AuthN) or authorization (AuthZ) should
notify a security solution (a SIEM) for near real-time attack detection. Proposed answer: **yes, as security events
in the audit stream that any SIEM can collect, not as a push to a particular SIEM.** The server writes each refusal as
one structured JSON line, with a fixed vocabulary of reasons, on the same stream as the audit lines (A1), and can also
export them over OpenTelemetry. Getting them into Splunk, Microsoft Sentinel, Elastic, OpenSearch, Wazuh or Google
SecOps is the job of the deployment's log pipeline (a container platform's log driver, Fluent Bit, or an
OpenTelemetry Collector), which delivers within seconds. The server stays vendor-neutral, needs no new
infrastructure, and has nothing to retry or queue when a SIEM is down. Detection rules ship as
[Sigma](https://sigmahq.io) rules, which most SIEMs import. Open points are in
[open question S27](open-questions.md#s27-security-events-for-a-siem).

Today a refused request never reaches the audit stream: a missing or invalid token (`401`), a missing read scope, and a
write tool called without the write claim (`403`) are only written to the server log at INFO, with no request id and
no source address. Audit lines (A1) cover only calls that reached a tool.

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| X1 | ⏳ | Security event lines: `"event":"auth_failure"` for every `401` and `"event":"access_denied"` for every `403`, on the audit stream, with `requestId`, `reason` (`missing_token`, `malformed_token`, `bad_signature`, `expired`, `not_yet_valid`, `wrong_issuer`, `wrong_audience`, `unknown_key`, `missing_read_scope`, `write_not_allowed`), source address, user agent, method and path, the tool when known, and the definition fingerprint | Later | The token is never logged. On a `401` the subject and client are not trusted, so they are left out (or kept as `unverifiedSubject`, an open point). On a `403` the token is valid, so the line carries `caller`, `client` and, with A4, the acting agent. The source address is the connection's, or the first `X-Forwarded-For` hop only from configured trusted proxies. On by default with the audit lines (`logging.audit`). Later reasons: tenant mismatch (K4) and row filters (security model). |
| X2 | ⏳ | Refusal metrics: `persidom.auth.refusals` by `reason`, and a Grafana panel and alert rule in the AdventureWorks HTTP `monitoring` profile (M8) | With X1 | The cheapest alarm: a spike of `bad_signature` or `missing_token` from nowhere. Reason is the only label (no subject or address labels, which would explode the series). |
| X3 | ⏳ | Flood control: per source address, the first refusals in a window are written in full, then one summary line per window (`"event":"auth_failure_summary"`, count, reasons, first and last time) | With X1 | So a brute-force run cannot fill the disk or the SIEM's ingest budget, and the summary is itself the signal. |
| X4 | ⏳ | OCSF option: `logging.audit.format: ocsf` writes audit and security lines as [OCSF](https://schema.ocsf.io) events (Authentication, class 3002, for `401`s; API Activity, class 6003, for tool calls and `403`s) | Later | Lets SIEMs that read OCSF (Amazon Security Lake, Splunk, OpenSearch, and others) take the lines with no custom parser. MongoDB and Redpanda already offer OCSF audit logs. The default stays the current shape. |
| X5 | ⏳ | OpenTelemetry log export: audit and security lines as OTLP log records over HTTP, with the same exporter settings as metrics (M2) | Later | Off by default, and left out of the JAR with `monitoring.metrics: none` (M13). An OpenTelemetry Collector then forwards to any SIEM. No SIEM-specific exporters in the server. Syslog (RFC 5424 over TLS) only on request. |
| X6 | ⏳ | Detection rules and a sample: Sigma rules for token guessing (many `401`s from one source), scope probing (repeated `write_not_allowed` for one caller), tokens for another server (`wrong_audience`), and refusals spread across many sources; a `security` profile in the AdventureWorks HTTP sample that loads them into a free stack and fires an alert during W6 | After X1 | Free tools only. The stack is part of S27. |
| X7 | ⏳ | Slow attackers down, not just report them: request limits per source and per caller (H10), with `429` and `Retry-After`, and every limit refusal written as a security event | Later | Detection without a limit leaves the server open to brute force and to load from a stolen token. Eclipse Jetty's `DoSHandler`, so no new library. |
| X8 | ⏳ | Abuse signals from valid callers: calls to unknown or hidden tools, bursts of invalid arguments, and reads that page through a whole table (data scraping), as `"event":"suspicious_use"` | Later | Needs thresholds that do not flag normal agents, so it comes after W2 shows what normal looks like. |

## Keys and sequencing (spec: [server-definition 4.3](server-definition.md#43-tools))

Before G1 to G4, `init` marked a single-column key as generated (`IDENTITY`) when the driver reported it as
auto-increment, and every other key was caller input on create, with nothing shown to the user. A wrong guess failed
late, on the first create: a key the caller cannot know, or duplicate keys when the allocation size does not match
the sequence's `INCREMENT BY` (Doug, 2026-12-12). Now `init` reports each key's generation and basis, `edit key` maps
sequences, sequence tables and UUIDs checked against the database, and startup checks every key a create write makes
([guide](../docs/building-a-definition.md#keys-on-create)).

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| G1 | ✅ | ~~Report each entity's key generation in `init` output, the definition README and `describe_entity`: database identity, sequence, or caller input, and the evidence (auto-increment flag, column default such as `nextval('...')`) ([#79](https://github.com/djclarke/Persidom-MCP/issues/79))~~ | Done | Built 2026-12-12. Detects sequence defaults that the driver does not flag, and maps them with the sequence's increment as the allocation size. Keys that are not numbers, and composite keys, are reported as caller input with no sequencing. |
| G2 | ✅ | ~~`edit key <Entity> identity\|sequence <name> [allocation <n>]\|table <TABLE> [allocation <n>]\|uuid\|caller` (`<generated-value>` with `<sequence-generator>` or `<table-generator>` in the ORM), validated against the database and rolled back on failure ([#80](https://github.com/djclarke/Persidom-MCP/issues/80))~~ | Done | Built 2026-12-12. Checks that the sequence exists and that its increment matches the allocation size (left out, the allocation is the increment: decisions G); a sequence table's counter row exists and is at or above the highest key; an identity column is filled in by the database; a UUID column holds 36 characters. Composite and non-numeric keys accept only `caller` (and `uuid` for character keys). With no strategy it shows the key and the database's evidence. |
| G3 | ✅ | ~~Skill step: confirm key generation with the user for every entity before enabling a `create` write, showing what `init` found ([#81](https://github.com/djclarke/Persidom-MCP/issues/81))~~ | Done | Built 2026-12-12. The skill shows the choice and its basis for entities that get a create write, and asks only when the choice is unclear (a numeric caller key, a candidate sequence). |
| G4 | ✅ | ~~Startup check: a `create` write on an entity with a caller-supplied key, or a sequence whose increment does not match its allocation size, gives a clear warning or error before any call ([#82](https://github.com/djclarke/Persidom-MCP/issues/82))~~ | Done | Built 2026-12-12 with G2: every entity a create write makes is checked as `edit key` checks it, so startup fails on a missing or mismatched sequence; a caller-supplied key on a column the database fills in is a warning. |
| G5 | ⏳ | Sequence tables with other column names, a check that a sequence's next value is above the existing keys, and keys of the database's own UUID type | Later | Proposed (2026-12-12). The UUID type needs a decided JSON shape in the fixed type contract (4.2). |

## Relationships and ownership (spec: [server-definition 2.11](server-definition.md#211-relationships-ownership-and-order))

Doug (2026-12-12): every foreign key is mapped on its owning side; the inverse collection only when it is small and has business value (an order's lines); dependent rows are deleted with their parent, and a delete never reaches the rows a to-one refers to (a customer, a product).

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| R1 | ✅ | ~~`init`: one-to-one for unique foreign keys, collections only for dependent rows, owned~~ | **Built** (2026-12-12) | `GeneratorTest`, golden samples. Chinook and AdventureWorks shape scripts rebuild the committed models on PostgreSQL. |
| R2 | ✅ | ~~`relationships` (children per parent from the database), `edit add-inverse`, `edit owned`~~ | **Built** (2026-12-12) | `EditCommandTest`. User guide: [building-a-definition](../docs/building-a-definition.md#relationships). |
| R3 | ✅ | ~~Owned rows deleted with their parent by a `delete` write; startup refuses a cascade on a to-one~~ | **Built** (2026-12-12) | `WriteToolsTest.deletingAnOrderDeletesItsLinesButNotItsCustomerOrProducts`. |
| R4 | ✅ | ~~`many-to-many` mapping that hides a link table of foreign keys only (the README marks it "a many-to-many link"), one way, with the direction recommended by `relationships` and confirmed by the user~~ | **Built** (2026-12-14) | `edit many-to-many`, [S18](decisions.md#s18-many-to-many-for-link-tables-is-one-way-and-the-user-picks-the-side). `ManyToManyTest`. A join table with a qualifier in its key or other values stays an entity. |
| R9 | ⏳ | Two-way `many-to-many` (`mapped-by` inverse), and writes that add or remove links through it | On request | Today a link agents change stays an entity, which writes and `lock-through` need. |
| R5 | ⏳ | Inverse of a `one-to-one` (an employee's photo), and owned one-to-one rows | On request | Needs rendering of a non-owning to-one without a foreign key in the row. |
| R6 | ⏳ | A to-one to a unique key other than the primary key | On request | Stays a basic attribute today; JSON references assume the target's key. |
| R7 | ✅ | ~~Ordered collections: `edit ordered`, a position on create, a move on update, renumbering on delete~~ | **Built** (2026-12-13) | Chinook playlists ([S17](decisions.md#s17-ordered-collections-renumber-as-ordinary-updates)). `ChinookSampleTest`, `ChinookHistoryTest`, `EditCommandTest`. |
| R8 | ⏳ | Use EclipseLink's `<order-column>` once it works on VIRTUAL entities and its renumbering is kept in row history | On request | EclipseLink 5.0.2 fails with a `NullPointerException` in `OrderColumnMetadata.process` on a dynamic entity. |

## Named queries and reports in JPQL (spec: [server-definition 2.12](server-definition.md#212-named-queries-and-reports-in-jpql))

Doug (2026-12-18, [S24](decisions.md#s24-named-queries-and-reports-are-jpql-in-the-entitys-mapping-file)): named queries and reports are JPQL `<named-query>` elements in their root entity's mapping file, not YAML in `queries/` and `reports/`; named writes stay YAML but move into `model/` beside their entity ([S25](decisions.md#s25-named-writes-live-beside-their-entity-in-model)). Built on the one-file-per-entity model ([#128](https://github.com/djclarke/Persidom-MCP/pull/128)).

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| J1 | ✅ | Runtime: `query_` and `report_` tools from named queries, with the named entity graph as shape and load plan, `mcp.*` hints, startup checks, `--validate`, resources; the YAML formats removed ([#129](https://github.com/djclarke/Persidom-MCP/issues/129)) | Next | Parameter and column types from EclipseLink's JPQL parser. |
| J2 | ✅ | `edit add-query` and `remove-query`; renames rewrite JPQL and entity graphs; the skill writes queries through `edit` ([#129](https://github.com/djclarke/Persidom-MCP/issues/129)) | Next | `call` previews as today. Renames use Persidom's own JPQL reader (EclipseLink's refactoring tool is not on the class path). `change-query` not built: remove and add. |
| J3 | ✅ | Migrate the samples here, then in chinook-mcp-sample after the next release; update the queries-and-reports user guide page and the skill ([#129](https://github.com/djclarke/Persidom-MCP/issues/129)) | Next | |
| J6 | ✅ | Named writes move from `writes/` to `model/<Entity>.<label>_write.yaml`; root from the file name, tool name from `name`; `edit` renames them with the entity ([#129](https://github.com/djclarke/Persidom-MCP/issues/129), [S25](decisions.md#s25-named-writes-live-beside-their-entity-in-model)) | Next | Format unchanged. |
| J4 | ✅ | `persidom migrate`: one-time command that converts a definition's YAML queries, reports and writes | Next | Built with J1, to convert the samples. |
| J5 | ⏳ | A hint that keeps a named query out of the tool list (`mcp.tool` `false`), for a helper agents should not call | On request | Today every named query is a tool, by decision (S24). |

## Oracle-specific features (spec: [server-definition 2.9](server-definition.md#29-multitenancy))

EclipseLink supports several features that work only on Oracle Database. Persidom MCP can support them, but has not
built them yet: the first releases use only features that work on every database, and the samples use PostgreSQL. None
of these is scheduled. If you need one, [open an issue](https://github.com/djclarke/Persidom-MCP/issues) that says which feature and what you would use it for;
requests decide which comes first. Oracle features are validated in CI on Oracle's supported database versions through Oracle Test Pilot (O0).

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| O1 | ⏳ | Oracle Virtual Private Database (VPD) multitenancy: `edit multitenant <Entity> vpd <COLUMN>` | On request | EclipseLink's `VPD` multitenant type. The database adds the tenant predicate through a VPD policy, so rows stay isolated even for SQL that does not come through EclipseLink. Needs the tenant set on each connection (a session context), and a DBA to create the policy. Today the runtime refuses a VPD mapping with a message. Can be built and tested on Oracle Database 23ai Free, which includes VPD ([licensing information](https://docs.oracle.com/en/database/oracle/oracle-database/23/dblic/Licensing-Information.html), Security table), as EclipseLink's own tests use. |
| O2 | ⏳ | Oracle Flashback for as-of reads | On request | `asOf` on entities without history tables, through EclipseLink's `AsOfClause` and Flashback Query. Limited by the database's undo retention, so not a replacement for row history as compliance evidence (2.10). |
| O3 | ⏳ | Database change notification for `reference` entities | On request | EclipseLink's Oracle DCN invalidates cached rows when they change, instead of a time to live or a restart (2.8). |
| O4 | ⏳ | PL/SQL procedures, records and collections as tools | On request | EclipseLink's `PLSQLStoredProcedureCall`. Would come after stored-procedure tools in general. |
| O5 | ⏳ | Oracle proxy authentication | On request | Each call runs as the caller's own database user through one pooled account, so the database enforces per-caller privileges (relates to Q13a, the security model). |
| O0 | ⏳ | Oracle CI through [Oracle Test Pilot](https://testpilot.oracle.com/) | Before O1 | Oracle's free program for open-source GitHub projects: existing GitHub Actions tests run against Oracle Base Database Service 19c, 21c and 26ai (including 26ai RAC) and Autonomous AI Database 19c and 26ai, on runners Oracle provides. Projects are nominated, then reviewed and onboarded; Hibernate ORM, Micronaut Data, Quarkus and Django use it. Steps: an Oracle test profile (the driver fetched in CI, never shipped, 3.3) that runs the type contract, kinds, multitenancy and write tests on Oracle Database 23ai Free locally, then nominate the repository and run the same profile through Test Pilot on every supported version. It validates portable features on Oracle first, and each O item adds its own tests there. |
| O6 | ⏳ | Oracle-specific types (`XMLType`, spatial `SDO_GEOMETRY`) | On request | The type contract (4.2) is fixed, so each would need a decided JSON shape. |
| O7 | ⏳ | Oracle RAC failover: Oracle UCP as an external `DataSource` (instead of EclipseLink's internal pool) with FAN and Fast Connection Failover, and Application Continuity (or Transparent Application Continuity) to replay in-flight work on a surviving instance | On request | Must keep the `BUSY` admission gate (M1) in front of UCP and size it from UCP's limits, and must show that a replayed write cannot apply twice or slip past optimistic locking: each write is one local transaction, so replay either completes it once or returns an error, and the `CONFLICT` guidance (4.9) still holds. Builds on M4 (external `DataSource`) and the portable reconnect settings (M11). Tested on 26ai RAC through O0. UCP and the driver are fetched, never shipped (3.3). Proposed 2026-12-16. |

## EclipseLink versions

The runtime is built on EclipseLink 5.0.x (Jakarta Persistence 3.2) by default ([decision Q3](decisions.md#q3-eclipselink-version)),
and also builds and tests on EclipseLink 6.0 milestones and master snapshots (Jakarta Persistence 4.0).

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| E1 | ✅ | ~~Build and test on EclipseLink 6.0: Maven profiles `eclipselink-6` (newest milestone) and `eclipselink-snapshot` (master), and an advisory CI job on the milestone ([#139](https://github.com/djclarke/Persidom-MCP/issues/139))~~ | **Done** (2026-12-18, PR 140) | The whole suite passes on 5.0.2, 6.0.0-M1, and 6.0.0-M1 with Jakarta Persistence API 4.0.0-M8. Bump the profile's version with each new milestone. |
| E2 | ⏳ | Default moves to EclipseLink 6.0 | Later | At 6.0's GA release. Then drop the 5.0 workarounds 6.0 no longer needs, one by one with a test each. |
| E3 | ⏳ | Accept the standard `jakarta.persistence.loadgraph` hint naming a graph on a named query, besides `mcp.graph` | After E2 | EclipseLink 5.0.2 refuses a graph name in that hint at login; 6.0 resolves it. |
| E4 | ⏳ | Use what Jakarta Persistence 4.0 adds where it helps the MCP, for example `TypedQuery.getResultCount()` for result counts and `EntityAgent` for stateless reads | After E2 | See the wiki page on EclipseLink 6.0 and Jakarta Persistence 4.0 features. |

## Java versions

Java 21 is the minimum and the version the runtime is built and tested on
([decision Q2](decisions.md#q2-java-and-build), 2026-11-23), and the default runtime that packages bundle (Eclipse Temurin JRE 21). Doug
(2026-12-16) wants newer Java versions on the roadmap. Today `package --runtime` already accepts any Java 21 or later
runtime, and nothing stops the JAR running on a newer JVM, but only Java 21 is tested. Proposed (2026-12-16):
**support every LTS release from 21 on, test the latest non-LTS release on a best-effort basis, and raise the minimum
only with a new major version of the runtime.**

| # | | Item | Milestone | Notes |
|---|:-:|---|---|---|
| V1 | ⏳ | CI build and test matrix: Java 21 (minimum), Java 25 (LTS) and the latest GA release, on Eclipse Temurin | With P8 | So each release says which Java versions it was tested on. The latest GA release is advisory: a failure there is an issue, not a blocked release. |
| V2 | ⏳ | `package --java <feature version>`: choose the default Temurin runtime's version (21, 25, ...) instead of always 21; the container image's `eclipse-temurin` base tag follows it | After V1 | `--jdk` and `--runtime` (P3) stay for other vendors and vetted runtimes. Recorded in `package.json` as now. Only versions V1 tests are offered without a warning. |
| V3 | ⏳ | Definition repositories pick their Java version: the skill's prerequisite check (D9) accepts any tested version from 21 on, and the build file (D10) and CI template (D4) pin the Java version next to the runtime version | With D10 | A team on Java 25 never has to install 21. |
| V4 | ⏳ | Default runtime moves to Java 25 LTS | Later | Same as P12, which also tries virtual threads for Jetty requests. The minimum stays 21 until a major version of the runtime. |
| V5 | ⏳ | Use newer Java features where they help, behind the minimum: virtual threads (P12), and later scoped values or structured concurrency for per-call context, only once the minimum allows them | Later | Never by raising the minimum within a major version. |

## Other later milestones

See [requirements 4.6](requirements.md#46-later-milestones): writes beyond named write operations, multi-definition hosting, composite persistence units, HTTP transport, change notifications, and the security model (section 5). See [server-definition 4.8](server-definition.md#48-loading-related-data-and-json-shapes) for MOXy rendering of named query graphs, plus opt-in per-query binding sets. XML output (the same MOXy model serialized as XML) is deferred; payloads are JSON only for now (requirements [4.2](requirements.md#42-json-binding)).
