# Your own repository

A server definition is a folder of reviewable files, so it belongs in git, next to the application that owns the
database. The design-time skill generates it straight into a repository you choose: it checks what your machine has,
works on its own branch, commits each step you accept with the decision behind it, and writes a Maven build so you
test and package the server from your own code base. You need no clone of Persidom MCP.

The skill runs the commands on this page for you, and you can run every one of them yourself. The precise rules are in
[server definition 3.6](../design/server-definition.md#36-generating-into-a-git-repository).

The journey, from the user's side ([decision J](../design/decisions.md#j-the-new-user-journey)):

1. [Install the skill](building-a-definition.md#install-the-skill).
2. [Check what runs locally](#1-check-what-runs-locally).
3. [Choose or create the repository](#2-choose-or-create-the-repository).
4. [Build the server, one commit per step](#3-one-commit-per-step) ([Building a server definition](building-a-definition.md)).
5. [Test and package it with your own build](#4-test-and-package-with-maven).

Below, `persidom` stands for `java -jar persidom-mcp-server.jar`; the skill finds the JAR with its
`scripts/persidom-runtime.sh`.

## 1. Check what runs locally

```sh
export SALES_PW=...        # in your own shell, never in a file
persidom check --url jdbc:postgresql://localhost/sales --user mcp_reader --password-env SALES_PW \
  --drivers postgresql-42.7.4.jar
```

```
Persidom MCP 0.1.0 prerequisites on mac:
  ok        java      21.0.5 (Eclipse Adoptium) at /Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
  ok        git       git version 2.47.1
  ok        maven     Apache Maven 3.9.9
  ok        gh        gh version 2.63.0, signed in to github.com
  optional  glab      glab not installed (only needed to create the repository or open a pull request; plain git works without it)
            -> brew install glab, then glab auth login (optional)
  ok        driver    org.postgresql.Driver 42.7 (from postgresql-42.7.4.jar)
  ok        database  PostgreSQL 16.4 at jdbc:postgresql://localhost/sales as mcp_reader
Everything the skill needs is here.
```

`check` looks for Java 21 or later, git, Maven, the database's JDBC driver and the database itself, and for `gh` and
`glab`, which are optional. For each missing piece it says how to get it on your platform (Eclipse Temurin for Java),
and it exits with code 1 while anything required is missing. It installs nothing. With an existing definition, give
`--definition <dir>` instead of the connection options, and it reads them from the descriptor.

Java older than 21 cannot start the runtime at all: `java -jar` fails with `UnsupportedClassVersionError`. Install
Java 21 or later ([Eclipse Temurin](https://adoptium.net)) first.

## 2. Choose or create the repository

Use a repository you already have, a local checkout or a URL that git clones with your own credentials:

```sh
persidom repo start --repo ~/work/sales-app --path mcp/sales
persidom repo start --repo https://github.com/acme/sales-app.git --path mcp/sales   # clones into ./sales-app
```

```
Repository: /Users/me/work/sales-app (default branch main)
Branch:     persidom/sales (new, from main)
Definition: /Users/me/work/sales-app/mcp/sales
```

`repo start` refuses a working tree with uncommitted changes, a path that already holds other files, and a repository
with no commits yet. It switches to the definition's own branch, `persidom/<name>` unless you give `--branch`, and
never works on the default branch. Running it again for a path that already holds a definition switches to that
definition's branch, so you can carry on later.

For a new repository, create it on your host. Or, when `gh` (GitHub) or `glab` (GitLab) is installed and signed in,
the skill asks whether to create it for you:

```sh
persidom repo create sales-mcp                    # private, with a README, cloned into ./sales-mcp
persidom repo create acme/sales-mcp --host gitlab
```

It uses your own sign-in and stores no token. Repositories are private unless you pass `--public`. A cloud session
without your sign-in asks you to create the repository yourself.

## 3. One commit per step

Each step you accept is one commit: `init`, each `edit`, the entity kinds, queries, reports and writes. `repo commit`
first validates the whole definition against the database, as `--validate` does, and commits only if it passes, so
every commit in the history is a working definition.

```sh
persidom repo commit --definition mcp/sales --step kinds --subject "Country and Currency are reference data" \
  --body "Asked: can countries or currencies change while the server runs?
Answer: only with a release.
Applied: edit set-kind Country,Currency reference
Checked: --validate passed"
```

```
kinds: Country and Currency are reference data

Asked: can countries or currencies change while the server runs?
Answer: only with a release.
Applied: edit set-kind Country,Currency reference
Checked: --validate passed

Skill-Step: kinds
Runtime: 0.1.0
Definition-Fingerprint: sha256:4f1c...e9
```

- The subject is `<step>: <change>`, at most 72 characters. The steps are `init`, `edit`, `kinds`, `tenancy`,
  `queries`, `reports`, `writes`, `history`, `tests`, `build`, `ci` and `runtime`.
- The body records what the skill asked and what you answered, so the history is the design record: a reviewer reads
  why each tool and write exists without the conversation that produced it.
- The trailers name the step, the runtime release and the definition's fingerprint, the same fingerprint the
  [audit log](audit.md) records for every call. Read them with `git log --format='%(trailers)'`. Add your own, such
  as a co-author, with `--trailer 'Key: value'`.
- Only the definition folder (and any `--include` paths) is committed; other changes in your working tree stay as
  they are.
- The first commit writes a `.gitignore` in the definition folder for JDBC driver JARs, local secret files and build
  output. The definition itself holds no secret, so it is safe to commit as it is.

Keep the step commits when you merge: use a merge commit or a rebase merge rather than a squash, so the trail stays.
Changes you make by hand need no special form.

## 4. Test and package with Maven

```sh
persidom repo build-file --definition mcp/sales
persidom repo commit --definition mcp/sales --step build --include pom.xml --include .gitignore \
  --subject "validate and package with Maven"
```

`repo build-file` writes a `pom.xml` at the root of the repository, with no code to compile:

`mvn package` (or `mvn verify`, which runs the same steps) then:

1. downloads the pinned Persidom MCP release from [GitHub Releases](https://github.com/djclarke/Persidom-MCP/releases)
   into `~/.persidom-mcp/runtime/` (the same cache as the skill) and checks it against the release's `SHA256SUMS`;
2. copies the JDBC driver from Maven Central into the definition's `drivers/`;
3. validates the definition against its database, then runs its [tests](testing-a-definition.md) with `--test`
   (each rolled back), with a JUnit report in `target/persidom-tests/`;
4. [packages](packaging.md) the server as one runnable JAR in `target/packages/`.

- **The runtime is pinned** in the `persidom-mcp.version` property: the release the definition was built with. A
  release that fails its checksum is deleted and not used. Change the version in its own commit, with step `runtime`.
- **The database settings** come from the environment, as the descriptor says, so the same build runs on your
  machine and in CI with the CI system's secrets. `-DskipTests` skips the database check and the tests.
- **Your own runtime build:** `mvn verify -Dpersidom-mcp.jar=<path to the JAR>`.
- **A repository that already has a `pom.xml`** (a Java application) keeps it: `repo build-file` never overwrites a
  build file it did not write. Give `--out mcp/pom.xml` to write it beside the definition instead.
- **Behind a proxy,** give Maven `-Dhttps.proxyHost=... -Dhttps.proxyPort=...` (for example in `MAVEN_OPTS`).
- The driver comes from the JAR in the definition's `drivers/` folder, or the usual driver for the URL; give
  `--driver groupId:artifactId:version` for another. H2 needs none, since the runtime bundles it.

The runtime must be a release: in a development build of the runtime, give `--runtime <release>`.

## Not yet

These are on the [roadmap](../design/roadmap.md#definition-repositories-spec-server-definition-36):

- Pushing the branch and opening the pull or merge request from the skill (D3). Push with `git push -u origin
  persidom/<name>` and open it on your host; ask for a merge commit or rebase merge.
- A CI template that runs the same build, tests included, on every pull request (D4, T4).
- The runtime release named in the descriptor itself (D7), and an `upgrade` step (D8). Today the build file holds
  the pin.
- Gradle, on request.
