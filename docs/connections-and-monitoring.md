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
java -jar eclipselink-mcp-server.jar --definition defs/sales --drivers ~/jdbc/postgresql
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
`env` block, which stores it in plain text. OS keychains and cloud secret managers are planned as plugins (see the
[roadmap](../design/roadmap.md)).

Use an account with only the grants the server needs: read-only for a read-only server, and only the tables and
actions its write operations change otherwise. Any caller can read whatever this account can read.

## Connection pool

Each tool call uses one connection at a time, from the server's pool:

```yaml
connection:
  pool:
    min: 1            # opened at startup and kept. Default 1 (stdio), 2 (http)
    max: 4            # most connections, and most calls at the database at once. Default 4 (stdio), 10 (http)
    waitSeconds: 30   # how long a call waits for a free connection. 0 fails at once. Default 30 (stdio), 10 (http)
```

- stdio serves one agent, so the defaults favour patience. HTTP serves everyone, so they favour a quick answer.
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

Metrics are off by default. Turn them on in the descriptor:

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
| `db.client.connection.count`, `db.client.connection.max` | Connections in use, and the pool's maximum |
| `db.client.connection.pending_requests` | Calls waiting for a connection |
| `db.client.connection.wait_time` | How long calls waited |
| `db.client.connection.timeouts` | Calls refused with `BUSY` |
| `eclipselink.query.duration` | Time of each query EclipseLink runs, by entity and kind (`read`, `report`, `write`) |
| `eclipselink.query.slow` | Queries slower than `slowQueryMillis` |

A slow query also logs one line on stderr, with the `requestId` of the call's audit line:

```json
{"event":"slow_query","entity":"Order","kind":"read","ms":1840,"requestId":"1a1c2668-..."}
```

No metric or log line carries argument values, row values or SQL. Names follow OpenTelemetry's semantic
conventions for MCP servers and database connection pools. Those conventions are still in development upstream,
so names may change with them.

## Not built yet

- An external connection pool or JNDI `DataSource` (`connection.dataSource`).
- Traces per tool call.
- Keychain and cloud secret manager plugins.
