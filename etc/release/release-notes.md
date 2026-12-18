> **Pre-release of an incubator project.** Persidom MCP is independent, not an official Eclipse Foundation or
> EclipseLink project. Commands and formats can still change between releases, and there is no support.

Persidom MCP @VERSION@, built from @COMMIT@.

## Files

| File | What it is |
|---|---|
| `persidom-mcp-server-@VERSION@.jar` | The runtime: one JAR with all its dependencies. Needs Java 21 or later. |
| `persidom-mcp-skills-@VERSION@.zip` | The design-time skills in [Agent Skills](https://agentskills.io) format, one folder per skill. Unzip into your agent's skills folder, for example `.agents/skills/` or `.claude/skills/`. |
| `LICENSE.md`, `NOTICE.md` | The licenses (EPL-2.0 OR BSD-3-Clause) and the notices for what the runtime bundles. |
| `SHA256SUMS` | SHA-256 of every file above. |

Check a download before you use it:

```sh
sha256sum -c --ignore-missing SHA256SUMS        # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
```

## Getting started

[Getting started](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/getting-started.md#from-a-release) shows how to
run the runtime from this release, and
[Install the skill](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#install-the-skill)
how to use the skills zip or the Claude Code plugin. The skills in this zip download and check this release's runtime
JAR themselves, so they need no clone.
