# Releasing Persidom MCP (committers)

This is how a committer builds, rehearses and publishes a release of Persidom MCP. Contributors don't need it:
see [CONTRIBUTING.md](CONTRIBUTING.md).

Persidom MCP is an incubator project, independent and not an official Eclipse Foundation or EclipseLink project.
A version with a suffix (`0.1.0-alpha.6`) is a pre-release; one without (`0.1.0`) is a release, the repository's "Latest". The release notes open with "Pre-release of an incubator project" or "Release of an incubator project" to match, and keep the incubator warning either way.

## What a release is

A release is a **GitHub Release** on this repository, tagged `v<version>`, with these files attached:

| File | What it is |
|---|---|
| `persidom-mcp-server-<version>.jar` | The runtime: the shaded JAR from `mvn verify`, with all its dependencies. Its manifest carries `Implementation-Version: <version>`. |
| `persidom-mcp-skills-<version>.zip` | The contents of `skills/`, one folder per skill, in [Agent Skills](https://agentskills.io) format ([decision N](design/decisions.md#n-agent-neutral-by-default)), to unzip into an agent's skills folder. The build writes the release's version into each skill's `runtime-version` file, so the skill downloads the runtime JAR of the same release. |
| `LICENSE.md`, `NOTICE.md` | The licenses and the notices for what the runtime bundles. `NOTICE.md` covers only what ships; sample notices stay in `samples/NOTICE.md`. |
| `SHA256SUMS` | SHA-256 of every file above, in `sha256sum` format. |

Nothing goes to Maven Central or GitHub Packages. Anyone who wants the runtime in a Maven build downloads the JAR and
installs it into their local repository (see [Using a release from Maven](#using-a-release-from-maven)).

The same files can be built locally, without GitHub, with `etc/release/build-release.sh <version>`; they land in
`target/release/`.

## Versions

- Releases use `MAJOR.MINOR.PATCH`, with an optional pre-release suffix `-alpha.N`, `-beta.N` or `-rc.N`: the first
  published is `0.1.0-alpha.2` (`0.1.0-alpha.1` was withdrawn for the rename and never published again). The tag is the version with a `v` in front (`v0.1.0-alpha.2`). The release workflow refuses
  any other form.
- A version with a suffix is marked **pre-release** on GitHub, so it never becomes the repository's "Latest" release.
- **`main` always keeps a `-SNAPSHOT` version** (now `0.2.0-SNAPSHOT`). The release build sets the version only in
  its own checkout (`versions:set`), so no release commit or version bump lands on `main`, and the tag points at an
  ordinary `main` commit. The JAR built from that commit at the release version is the release.
- Move `main` to the next snapshot (`0.3.0-SNAPSHOT` after `0.2.0`) in an ordinary PR when the next release's scope changes the
  minor version. Pre-releases of the same version (`0.1.0-alpha.1`, `-alpha.2`, `-rc.1`, then `0.1.0`) don't need a
  bump.
- A version is released once. If something is wrong after publishing, release the next version; never move or
  reuse a tag.

## Draft first, publish later

Every release starts as a **draft**. A draft release on GitHub:

- is visible only to people with write access to the repository, so nothing is public;
- **creates no tag** until it is published, so the [docs workflow](.github/workflows/docs.yml), which publishes a
  frozen docs version on every `v*` tag, does not run;
- can be deleted or rebuilt as often as needed. Its assets can be downloaded only with a signed-in account that has
  write access (`gh release download`), not with a plain URL.

This is how to rehearse the whole release, including the install journey from a definition repository such as
`chinook-mcp-sample`, without publishing anything.

### 1. Build the draft

1. Make sure `main` has what the release needs, including the user guide pages, and that its last docs run passed.
   Pages that name a release write `{{ release }}`, which the docs build fills in: the tag's version in the docs
   frozen at a tag, and the last published release (the skill's `runtime-version` on `main`) in the draft docs.
2. Under **Actions → release → Run workflow**, pick `main` and enter the version (for example `0.1.0-alpha.3`). From
   the command line: `gh workflow run release.yml --ref main -f version=0.1.0-alpha.3`.
3. The [release workflow](.github/workflows/release.yml), on Eclipse Temurin 21:
   1. refuses the version if its tag already exists;
   2. runs `etc/release/build-release.sh`, which sets the version, runs `mvn clean verify` (all tests), and builds
      the files above into `target/release/`;
   3. writes the release notes from [`etc/release/release-notes.md`](etc/release/release-notes.md);
   4. deletes any earlier **draft** for the same tag (it refuses if a published release exists), and creates a new
      draft, targeting the exact commit it built, with the files attached. The run summary lists the checksums.

Running it again for the same version replaces the draft, including any notes edited by hand, so edit the notes
just before publishing, or edit the template.

### 2. Rehearse with the draft

Download the draft's files with your own `gh` sign-in and check them:

```sh
mkdir -p /tmp/emcp && cd /tmp/emcp
gh release download v0.1.0-alpha.3 --repo djclarke/Persidom-MCP --clobber
sha256sum -c SHA256SUMS                       # macOS: shasum -a 256 -c SHA256SUMS
java -jar persidom-mcp-server-0.1.0-alpha.3.jar --help
```

To try it the way users will, use it from a definition repository. The private `chinook-mcp-sample` repository
installs the draft's JAR into the local Maven repository with its `etc/install-runtime.sh` and pins that version in
its `pom.xml`. The skills zip can be unzipped into a scratch project's `.agents/skills/` or `.claude/skills/`; its
skill downloads the runtime from the release, which a draft does not allow, so point it at the JAR you downloaded
with `export PERSIDOM_MCP_JAR=/tmp/emcp/persidom-mcp-server-<version>.jar`.

Anything that needs fixing is fixed on `main` by an ordinary PR; then run the workflow again for the same version.

### 3. Publish

When the rehearsal passes:

1. Under **Releases**, open the draft, check the target commit, the pre-release box and the notes, and choose
   **Publish release**.
2. Publishing creates the tag `v<version>` on the draft's target commit. The tag starts the docs workflow, which
   publishes the docs at that version and moves `latest` to it. Check **Actions → docs**; if it did not run, run
   **docs** by hand on the tag (**Run workflow**, "Use workflow from" the tag).
3. The release, its files and its tag are now public and permanent: don't delete or move them. Downloads need no
   sign-in: `https://github.com/djclarke/Persidom-MCP/releases/download/v<version>/<file>`.
4. Move the definitions that pin a release, such as `persidom-mcp.version` in `chinook-mcp-sample`'s `pom.xml`, to
   the new version. To fix a published release's docs, fix them on `main` and run **docs** on `main` with
   **release** set to the version: it republishes that version's docs from `main` (and keeps it `latest` unless you
   untick **latest**). Links in them still point at the release's tag.
5. Merge the PR that the [pin-release workflow](.github/workflows/pin-release.yml) opens when the release is
   published. It runs `etc/release/pin-release.sh <version>`, which pins the Claude Code plugin's marketplace entry
   to the tag `v<version>` with that version, and sets the skill's `runtime-version` to it, the runtime release the
   skill downloads ([decision K](design/decisions.md#k-skills-ship-without-a-clone)). If the workflow could not open
   the PR (Actions may not be allowed to create PRs), its summary links to the pushed branch; or run the script
   yourself and open the PR. It refuses a version with no tag: a draft's files can't be downloaded.
6. After a final release (no suffix), start the next docs draft as described in
   [CONTRIBUTING.md](CONTRIBUTING.md#the-published-site), and move `main` to the next snapshot if it isn't already.

A draft that is no longer wanted can be deleted under **Releases**; it leaves nothing behind.

## Using a release from Maven

The runtime is not in any Maven repository. A definition repository that runs it from its build (roadmap D10) puts
the downloaded JAR into the local Maven repository once, and then pins the version as usual:

```sh
mvn install:install-file -Dfile=persidom-mcp-server-0.1.0-alpha.2.jar \
    -DgroupId=io.github.djclarke -DartifactId=persidom-mcp-server -Dversion=0.1.0-alpha.2 -Dpackaging=jar
```

## Not done yet

- Signing and build provenance (for example GitHub artifact attestations) for the release files.
- Testing each release on the Java versions after 21 (roadmap V1).
