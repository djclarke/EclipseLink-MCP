# Connections, pool and monitoring

This page covers how a server reaches its database (drivers and credentials), how it shares connections between
calls, and how to watch it run. The precise rules are in [server definition 3.3, 5.3, 5.5 and 5.6](../design/server-definition.md#5-hosting).

## JDBC drivers

Only the H2 driver ships in the runtime, for the samples and tests. For any other database, you supply the
driver JAR. The server uses the first of these that is set:

1. `--drivers <dir>` on the command line;
2. `connection.drivers` in the descriptor, relative to the definition folder;
3. a `drivers/` folder inside the definition.

Every JAR in that folder is loaded, and `--drivers` also takes a single JAR file. A named folder that doesn't exist
or holds no JAR stops startup. `init`, `edit` and `call` take `--drivers` too. `init --drivers` copies the driver
into the new definition's `drivers/` folder, so the commands after it, and the server, need no `--drivers`.

To fetch a driver from Maven Central, for example PostgreSQL's:

```sh
mvn dependency:copy -Dartifact=org.postgresql:postgresql:42.7.4 -DoutputDirectory=drivers
```

If a connection fails with `No suitable driver`, the runtime has no driver for that URL: the message says to pass
`--drivers`, or, when you did, to check the URL prefix against the driver.

```sh
java -jar persidom-mcp-server.jar --definition defs/sales --drivers ~/jdbc/postgresql
```

## Credentials

A definition never holds a password. It holds a **reference** to one, resolved when the server starts:

```yaml
connection:
  url: ${env:SALES_DB_URL}
  user: ${env:SALES_DB_USER:-mcp_reader}           # :- gives a default
  password: ${file:/run/secrets/sales-db-password} # or ${env:SALES_DB_PASSWORD}
```

| Reference | Reads |
|---|---|
| `${env:NAME}` | An environment variable |
| `${file:PATH}` | A file's content, such as a Docker or Kubernetes secret. Use an absolute path (`~` isn't expanded) |
| `${definition.dir}` | The definition folder |

A literal password fails validation. References are substituted into parsed values, so an environment value can't
change the YAML's structure.

On a desktop, prefer `${file:...}` with a file only you can read over putting the password in the MCP client's
`env` block, which stores it in plain text.

### Secret file permissions

On Linux and macOS, the server checks each `${file:...}` secret as it reads it. If the file's group or other users
can read it, the server refuses to start, the way `ssh` refuses a private key that others can read. `--validate` and
the other commands that read the definition stop on it too. The message names the file and its permissions, never its
content:

```text
Invalid server definition: Secret file /run/secrets/sales-db-password can be read by other users (permissions rw-r--r--); restrict it to the account that runs the server, for example: chmod 600 /run/secrets/sales-db-password
```

Make the file readable only by the account that runs the server (mode `600` or `400`):

```shell
chmod 600 ~/.persidom/sales-db-password
```

There is no setting to turn the check off. In a container, set the mode where the secret is mounted:

- **Kubernetes:** set `defaultMode: 0400` on the secret volume; the default, `0644`, is refused. That file belongs
  to root, so it works when the server runs as root. A server that runs as another user can't use a mounted secret
  file directly: `fsGroup` makes it readable by the group, which is refused. Pass the secret as an environment
  variable instead (`env.valueFrom.secretKeyRef` and `${env:...}`), or copy it in an init container to an
  `emptyDir` volume, owned by the server's user with mode `0400`.
- **Docker swarm:** set `mode: 0400`, with `uid` set to the user the server runs as. The default, `0444`, is refused.
- **Docker Compose** (without swarm): the secret is the host file, with its owner and mode. Give the file to the
  container's user on the host (`chown`) and `chmod 600` it.

Where the file system has no POSIX permissions, such as on Windows, the check is skipped. OS keychains and cloud secret managers are planned as plugins (see the
[roadmap](../design/roadmap.md)).

Use an account with only the grants the server needs: read-only for a read-only server, and only the tables and
actions its write operations change otherwise. Any caller can read whatever this account can read.

## Connection pool

Each tool call uses one connection at a time, from the server's pool:

```yaml
connection:
  pool:
    min: 1            # opened at startup and kept. Default 1 (stdio), the same as max (http)
    max: 4            # most connections, and most calls at the database at once. Default 4 (stdio), 10 (http)
    waitSeconds: 30   # how long a call waits for a free connection. 0 fails at once. Default 30 (stdio), 10 (http)
```

- stdio serves one agent, so the defaults favour patience. HTTP serves everyone, so they favour a quick answer.
- Over HTTP the server keeps all `max` connections open. EclipseLink opens a connection above `min` for a call and
  closes it afterwards, and it opens it while holding the pool's lock, so under load a low `min` makes every call
  wait in line to connect. In the first [load test](load-testing.md), `min` 2 stopped the AdventureWorks sample at
  about 135 calls per second, and `min` 10 served 490 at the same call times. Set `min` lower only for a server
  that is rarely busy and a database short of sessions.
- `list_entities` and `describe_entity` need no connection.
- The query timeout (`limits.queryTimeoutSeconds`) starts once the call has its connection.
- **Size the pool to the database, not to the number of users.** Total connections are instances × `max`. For
  example, PostgreSQL's default of 100 connections serves about nine HTTP instances at `max: 10`. The startup line
  and `--validate` print the pool settings as a reminder.
- If the database restarts or a firewall drops idle connections, EclipseLink discards the dead connection and
  retries a read on a fresh one. A write that fails this way isn't retried: the agent gets `DATABASE_ERROR`, and
  optimistic locking makes a retry safe.

### BUSY

When every connection stays in use for `waitSeconds`, the call fails with `BUSY` before anything runs:

```json
{ "error": { "code": "BUSY",
    "message": "The server is busy: all 4 database connections stayed in use for 30s. Nothing was read or changed. Wait a few seconds and retry the same call once; if it is still busy, tell the user",
    "details": { "retryAfterSeconds": 15, "poolMax": 4 } } }
```

Nothing was read or changed. The agent is told to wait a few seconds, retry once, and then tell the user, so an
overloaded server isn't hammered with retries. Without this, a burst of calls would hang instead of failing.

## Health and logs

- Over HTTP, `GET /health/live` and `GET /health/ready` report the process and the database connection, with the
  pool's `max`, `inUse` and `waiting` ([Remote HTTP](remote-http-oauth.md#health-checks)). On stdio, `--validate`
  does the same job.
- Logs and [audit lines](audit.md) are JSON lines on stderr. `logging.level` sets the level.

## Metrics with OpenTelemetry

Metrics are off by default. `init` writes `monitoring.metrics: none` into every new descriptor, so a definition
starts with no monitoring, and you turn metrics on through configuration when you want them:

```yaml
monitoring:
  metrics: prometheus        # none (default) | prometheus | otlp
  prometheusHost: 127.0.0.1  # default 127.0.0.1. Use 0.0.0.0 in a container
  prometheusPort: 9464       # default 9464. Must differ from the MCP port
  slowQueryMillis: 1000      # default 1000. 0 logs every query
```

- **`prometheus`** serves a scrape endpoint at `http://<prometheusHost>:<prometheusPort>/metrics`, on its own port,
  so it isn't exposed with `/mcp`. It works for stdio servers too.
- **`otlp`** pushes to an OpenTelemetry collector over HTTP. Set the endpoint and headers with the standard
  `OTEL_EXPORTER_OTLP_*` variables. `service.name` defaults to the server's name. gRPC isn't supported.

| Metric | What it measures |
|---|---|
| `mcp.server.operation.duration` | Tool call time, by tool (`gen_ai.tool.name`), kind (`read`, `create`, `update`, `delete`) and error code (`error.type`). Call counts and error rates come from it |
| `db.client.connection.count` | Connections by `db.client.connection.state`: `used` (held by tool calls) and `idle` (open, unused) |
| `db.client.connection.max`, `db.client.connection.idle.min` | The pool's `max` and `min` |
| `persidom.connection.peak_used` | The most connections in use at once since the previous export, so a burst between two scrapes still shows |
| `eclipselink.connection.opens`, `eclipselink.connection.closes` | Connections opened and closed since startup, counted by EclipseLink |
| `db.client.connection.pending_requests` | Calls waiting for a connection |
| `db.client.connection.wait_time` | How long calls waited |
| `db.client.connection.timeouts` | Calls refused with `BUSY` |
| `eclipselink.query.duration` | Time of each query EclipseLink runs, by entity and kind (`read`, `report`, `write`) |
| `eclipselink.query.slow` | Queries slower than `slowQueryMillis` |

A slow query also logs one line on stderr, with the `requestId` of the call's audit line:

```json
{"event":"slow_query","entity":"Order","kind":"read","ms":1840,"requestId":"1a1c2668-..."}
```

### Running with no monitoring

With `metrics: none` (or no `monitoring` section), the server measures and sends nothing:

- No OpenTelemetry SDK starts, no EclipseLink profiler is installed, no metrics port opens, and nothing is pushed.
- No slow-query lines are logged (they come from the profiler).
- [Packages](packaging.md#what-is-in-a-package) leave the OpenTelemetry and Prometheus libraries out of the server
  JAR, about 4 MB of classes, so there are fewer third-party libraries to ship and patch.

What still runs, because it isn't monitoring:

- [Audit lines](audit.md), one per call. They're compliance evidence; `logging.audit: false` turns them off.
- `/health/live` and `/health/ready` over HTTP, which load balancers and orchestrators need.
- The pool admission that counts calls in use and refuses with `BUSY`.

To turn metrics on later, set `metrics` to `prometheus` or `otlp`, or to `${env:NAME:-none}` so each deployment
chooses, and package again. A package built from a definition with `metrics: none` can't send metrics: if its
definition is changed to ask for them, startup stops with a message saying to package it again.

No metric or log line carries argument values, row values or SQL. Names follow OpenTelemetry's semantic
conventions for MCP servers and database connection pools. Those conventions are still in development upstream,
so names may change with them.

### Sizing the pool

`max` limits both the connections the server opens and the calls at the database at once. Read these over a
period that includes your busiest time, such as a day or a week:

| What you see | What it means | What to do |
|---|---|---|
| `wait_time` rising, `pending_requests` above 0, or any `timeouts` (`BUSY`) | Calls queue for a connection | Raise `max`, if the database has room for instances × `max` connections. If it hasn't, first look for slow queries (`eclipselink.query.slow`) that hold connections |
| Peak in use (`max_over_time` of `peak_used`) reaches `max`, but no waits | Full at the peak, and just keeping up | Leave it, or raise `max` a little for headroom |
| Peak in use stays well under `max`, for example under half | The pool may open more connections than it ever needs | Lower `max`. It frees database sessions, and lets more instances share the database |
| `opens` keeps rising while the server is busy | More calls run at once than `min`. EclipseLink keeps at most `min` connections open between calls, so it opens each extra connection for a call and closes it afterwards | Raise `min` toward the usual number in use, so busy periods reuse connections instead of connecting each time |
| `idle` equals `min` in quiet periods | That is what `min` costs | Each open connection costs the database a session and some memory. Over HTTP, `min` defaults to `max`: lower it only for a server that is rarely busy |

Because of this, `idle` never goes above `min`. The server has no idle timeout and no maximum connection lifetime: the `min`
connections stay open until the server stops, or until the database drops them (EclipseLink then replaces them).
Those settings need an external pool (roadmap [M4](../design/roadmap.md#connection-pool-and-monitoring-spec-server-definition-551-56)).

The AdventureWorks HTTP sample's [metrics demo](../samples/adventureworks/http/README.md#watch-it-run-metrics) runs
Prometheus and Grafana with a dashboard that has a pool sizing row, and a script that drives a pool into `BUSY`.
To see where the defaults run out under many agents at once, run the [load harness](load-testing.md) against it.

## Not built yet

- An external connection pool or JNDI `DataSource` (`connection.dataSource`).
- Traces per tool call.
- Keychain and cloud secret manager plugins.
