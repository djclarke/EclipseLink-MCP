# Packaging a server for others

When a definition is finished and reviewed, `package` turns it into something you can hand to colleagues. They
install it and give their own connection settings. They never see or edit the definition's files. The precise rules
are in [server definition 3.5](../design/server-definition.md#35-building-packages-package).

| Form | What you get | Java on the user's machine | Use it for |
|---|---|---|---|
| `--as jar` | One executable JAR with the server, the definition and its JDBC drivers | Java 21 or later | A client config or a host that already has Java |
| `--as mcpb` | A desktop bundle (`.mcpb`) for one platform, with its own Java runtime | Not needed | Claude Desktop, where it installs as an extension, and other [MCP Bundle](https://github.com/modelcontextprotocol/mcpb) clients |
| `--as image` | A container image on `eclipse-temurin:21-jre`, serving streamable HTTP with OAuth | Not needed | Hosting one server for many people ([Remote HTTP with OAuth](remote-http-oauth.md)) |

```sh
java -jar target/persidom-mcp-server-*.jar package --definition my-server \
  --as mcpb --target macos-aarch64,windows-x64
```

```
Checking my-server (my-server 1.0.0) without its database
  drivers:  org.postgresql.Driver (from my-server/drivers)
  entities: Customer, Order, OrderLine, Product
  tools:    list_entities, describe_entity, find_entity, query_entities, query_open_orders, create_order, update_order
  writes:   create_order, update_order (a desktop bundle asks at install, default off)
  settings: DB_URL, DB_USER, DB_PASSWORD (sensitive)
  downloading OpenJDK21U-jre_aarch64_mac_hotspot_21.0.9_10.tar.gz (Eclipse Temurin jdk-21.0.9+10, macos-aarch64)
Wrote target/packages/my-server-1.0.0-macos-aarch64.mcpb (52.3 MB, Java jdk-21.0.9+10 from Eclipse Adoptium)
...
```

## Bundle or remote server?

A desktop bundle and a container image serve the same definition in two different places.

- **Desktop bundle (`.mcpb`): the server runs on each user's machine.** Claude Desktop starts it as a local
  extension and talks to it over stdio, which is the only kind of server the bundle format carries. "Local" means
  where the server process runs. The database can be anywhere the user's machine can reach. Each user enters their own
  connection settings, and the password stays on their machine. Nothing needs to be hosted, and no OAuth setup is
  needed. Use it when a few people, often the data owner, use the server from Claude Desktop or another client that
  installs MCP Bundles. For other stdio clients, such as an IDE, hand out the bundled JAR (`--as jar`) instead.
- **Container image: one server for many users.** It serves streamable HTTP and checks each caller's OAuth token, so
  read and write access can differ per caller ([Remote HTTP with OAuth](remote-http-oauth.md)). The database
  account and password stay with the deployment, not with the users. Any MCP client that can send a token can call
  it ([Connecting agents and clients](connecting-clients.md)). To use it from Claude as a custom connector, it
  must be reachable at a public HTTPS address. Testing it end to end as a Claude connector is not done yet (roadmap
  H5).

## Before you package

- **Set `server.version`** (such as `1.0.0`). It is the package's version, so a changed definition makes a new
  package with a new version.
- **Use `${env:...}` references for connection settings.** They become the questions a desktop bundle asks at
  install, and the environment variables a container reads. A literal password is refused, as when running.
- **Put the JDBC driver in the definition's `drivers/` folder** (`init --drivers` does this), or give
  `--drivers <dir|jar>`. H2 is built in; any other database needs its driver in the package.
- **Choose the writes.** The package carries exactly the writes in `tools.writes` and no more. Nothing at install or
  run time can add an entity or an action ([writes](writes-and-locking.md)).
- **Run the tests** with `--test` ([Testing a definition](testing-a-definition.md)). They check what agents will get;
  the package itself does not carry them.

`package` checks the definition without its database, because the build machine often cannot reach it: the files,
the mappings, entity kinds, locks, queries, reports and writes, against an empty in-memory database. Tables are
checked when the server starts. To check against the real database as well, add
`--validate-against <jdbc-url>`; the account and password come from the definition's environment variables.

## Options

```
java -jar persidom-mcp-server.jar package --definition <dir> --as jar|mcpb|image
  --target <os>-<arch>[,...]   mcpb and image: macos-aarch64, macos-x64, windows-x64, linux-x64, linux-aarch64
  --runtime <target>=<dir>     mcpb: bundle this Java runtime for that target, as is
  --drivers <dir|jar>          JDBC drivers to include (default: as for running, the definition's drivers/)
  --out <dir>                  output folder (default target/packages)
  --author <name>              author a desktop client shows (default: your user name)
  --validate-against <url>     also run the full startup check against this database
  --no-build                   image: write the build context only
```

`--as` can be repeated or given a list (`--as jar,mcpb`). Packages are named `<name>-<version>[-<target>]`.

**You name the targets.** `package` never guesses them from your machine, because the people installing a bundle
are usually on other machines. One machine builds every target.

## Bundled JAR

```sh
java -jar persidom-mcp-server.jar package --definition my-server --as jar
java -jar target/packages/my-server-1.0.0.jar            # runs it: no --definition needed
```

The JAR runs like the runtime JAR, with every runtime option (`--writes none`, `--transport http`, `--validate`).
On its first start it unpacks its definition and drivers into `~/.persidom/packages/` (or the temporary
folder when the home folder is not writable), and later starts reuse that folder. A rebuilt package unpacks into a
new folder. The connection settings come from the environment, as for the runtime JAR, for example in a client
config:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "java",
      "args": ["-jar", "/path/to/my-server-1.0.0.jar"],
      "env": { "DB_URL": "jdbc:postgresql://db:5432/sales", "DB_USER": "mcp_reader", "DB_PASSWORD": "..." }
    }
  }
}
```

The bundled JAR carries no Java runtime.

## Desktop bundle (`.mcpb`)

```sh
java -jar persidom-mcp-server.jar package --definition my-server --as mcpb --target macos-aarch64,windows-x64
```

One `.mcpb` per target, each with:

- **The server, the definition and its drivers**, unchanged.
- **A Java runtime for the target.** By default the **Eclipse Temurin JRE 21**, found through the Adoptium API,
  checked against its published SHA-256 checksum and bundled unchanged (not trimmed). Downloads are cached in
  `~/.persidom/runtimes` (or `PERSIDOM_RUNTIMES`), so the next package downloads nothing. When the
  Adoptium API cannot be reached, the newest cached runtime for that target is used, with a warning.
- **Install-time settings.** Each `${env:NAME}` in the descriptor becomes a field in the install form: *Database
  URL*, *Database user* and *Database password* for the connection, *Tenant* for `tenancy.tenant`, and the variable
  name for anything else. A `:-default` fills the field in. Passwords, and names that look like secrets, are marked
  sensitive, so the client keeps them in the system's credential store, not in a config file.
- **An *Allow changes* setting, off by default,** when the definition has writes. Off, the server starts read-only
  and offers no write tools. On, it offers the definition's writes. The setting can only narrow what the definition
  allows. The database account the colleague connects with still decides what the database lets them change, so
  give a read-only colleague a read-only account.
- **The tool list**, so the client shows it before install. Write tools are marked *[Needs Allow changes]*.

A definition that reads a `${file:...}` secret cannot be packaged as a bundle, since a bundle asks for its
settings instead: use `${env:...}` for the password.

To bundle another Java runtime for a target, such as one your team has already vetted, give
`--runtime <target>=<dir>` with any Java 21 or later runtime image for that platform (a folder with `bin/java` and
a `release` file; on macOS, the folder or its `Contents/Home`). It is copied as is. Building a trimmed runtime with a
JDK's `jlink` (`--jdk`) is not built yet. GraalVM native images are not supported.

### Install it in Claude Desktop as an extension

Claude Desktop installs a `.mcpb` as a **desktop extension**, a local MCP server it manages for you. Everything about
the server is then on one page, **Extensions**, where users find it, change its settings and switch it on or off.

1. Open **Settings**, then **Extensions**. In newer versions of Claude Desktop, this is **Settings → Desktop app**,
   then **Manage** next to **Extensions**.
2. Click **Advanced settings**, and under **Extension Developer** click **Install Extension…**.
3. Choose the `.mcpb` file for your platform, and fill in the form: the database URL, user and password, and
   *Allow changes* when the server has writes.
4. Check that the extension is switched on, and start a new chat so it picks up the tools.

Opening the `.mcpb` file (double click) with Claude Desktop installed starts the same install.

A bundle with a required setting that has no default, such as the database password, installs switched off: Claude
Desktop does not start an extension until its required settings are filled in. To change a setting later, such as
a new password, or to turn *Allow changes* on or off, click the extension on the **Extensions** page.

On a Team or Enterprise plan, an owner can add a custom extension for the whole organization, so colleagues find it
in their **Extensions** list instead of being sent a file. See Anthropic's
[Getting started with local MCP servers on Claude Desktop](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop).

## Container image

```sh
java -jar persidom-mcp-server.jar package --definition my-server --as image --target linux-x64
docker run -p 8080:8080 -e DB_URL=... -e DB_PASSWORD=... my-server:1.0.0
```

The image runs the server over streamable HTTP with OAuth on Eclipse Jetty
([Remote HTTP with OAuth](remote-http-oauth.md)), as the `mcp` system user, from `/opt/persidom` on the
`eclipse-temurin:21-jre` base image. The definition must have `transport.http.auth`: without OAuth the server only
listens on loopback, which nothing outside the container can reach.

`package` writes a build context folder (`target/packages/<name>-<version>-image/`, with its `Dockerfile`) and runs
`docker build` for each target when Docker is on the `PATH`. With one target the image is tagged
`<name>:<version>`; with two, `<name>:<version>-linux-x64` and `<name>:<version>-linux-aarch64`. With `--no-build`,
or without Docker, it prints the `docker build` commands instead. The `Dockerfile` lists the environment variables
the server reads, and settings stay `${env:...}` and `${file:...}` references that the orchestrator supplies as
environment variables and mounted secrets.

## What is in a package

Every form holds the same pieces:

| Path | What |
|---|---|
| `server/persidom-mcp-server.jar` | The Persidom MCP server |
| `definition/` | The definition, unchanged (hidden files and [`tests/`](testing-a-definition.md) left out), with its `drivers/` |
| `drivers/` | JDBC drivers given with `--drivers` or kept outside the definition |
| `runtime/` | The Java runtime for the target (desktop bundle only) |
| `manifest.json` | The MCP Bundle manifest (desktop bundle only) |
| `package.json` | What was packaged: the definition's name, version and fingerprint, the server JAR's SHA-256, the drivers, whether the monitoring libraries are included, the Java runtime's vendor, version, archive and SHA-256, the writes, and the build time |
| `NOTICE.md` | Notices for what the package holds |

In the bundled JAR they sit under `persidom-package/`; in an image under `/opt/persidom`.

The server JAR holds the OpenTelemetry and Prometheus libraries only when the definition can send metrics: when
`monitoring.metrics` is `prometheus`, `otlp` or an `${env:...}` reference. With `metrics: none`, the default that
`init` writes, `package` leaves them out and says so (`metrics:  none, so the OpenTelemetry libraries are left
out`). See [running with no monitoring](connections-and-monitoring.md#running-with-no-monitoring).

The audit log's definition fingerprint ([audit](audit.md)) is the same for a packaged definition as for its source,
so audit lines show which definition a package was built from.

## Licenses of what you ship

A package redistributes third-party software, and following its terms is the builder's responsibility. `package`
records what it bundled in `package.json` and `NOTICE.md`, but enforces nothing.

- **Eclipse Temurin** is under the GNU General Public License, version 2, with the Classpath Exception. Its own
  notices are in the bundle's `runtime/legal/` and `runtime/NOTICE`. Another vendor's runtime has its own terms.
- **JDBC drivers** each have their own license. The PostgreSQL driver is BSD-2-Clause; check any other driver you
  include.
- **The server** is under EPL-2.0 OR BSD-3-Clause, with the open source libraries it includes under their own
  licenses.

Persidom MCP is an incubator project: independent, not an official Eclipse Foundation or EclipseLink project.
