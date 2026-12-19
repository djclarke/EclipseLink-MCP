# AdventureWorks over HTTP with OAuth

The [AdventureWorks sample](../README.md) as a shared server: one deployment that colleagues reach over
streamable HTTP, signing in through an identity provider. What each caller may do comes from their access
token, not from which server they reach:

| User (password) | Keycloak realm role | Tools |
|---|---|---|
| `analyst` (`analyst`) | none | 11 read tools: entities, reports, named queries |
| `orderdesk` (`orderdesk`) | `adventureworks:write` | The same, plus `create_sales_order`, `add_order_line`, `update_sales_order`, `update_email_address`, `update_address` |

Three containers, started by one Compose file:

```mermaid
flowchart LR
    client["MCP client<br/>demo.sh, MCP Inspector, Claude Code"]
    keycloak["Keycloak :8180<br/>realm adventureworks"]
    mcp["Persidom MCP :8080/mcp<br/>stateless HTTP on Jetty,<br/>JWT checks with Nimbus"]
    db[("PostgreSQL<br/>adventureworks")]
    client -- "1 sign in, get a token" --> keycloak
    client -- "2 MCP + Bearer token" --> mcp
    mcp -. "signing keys (JWKS)" .-> keycloak
    mcp -- "JDBC, account mcp_adventureworks" --> db
```

## Run it

You need Docker Desktop (or another Docker with Compose), `curl` and `jq` (macOS 15 ships `jq`; otherwise
`brew install jq`). Ports 8080 and 8180 must be free. Java and Maven are not needed: the server is built
inside Docker from this checkout.

```sh
cd samples/adventureworks/http
docker compose up -d --build     # first time: a few minutes (loads the database, builds the server)
docker compose ps                # db and keycloak "healthy", mcp "running"
./demo.sh                        # the guided tour; Enter moves to the next step
```

`docker compose logs -f mcp` shows the server, including an audit line per tool call with the caller's token
subject and client. `docker compose down` stops everything. The data resets with
`docker compose up -d --force-recreate db`.

## What the demo shows

1. **No token, no access.** `POST /mcp` without a token gets `401` with
   `WWW-Authenticate: Bearer resource_metadata=".../.well-known/oauth-protected-resource/mcp"`. That document
   (RFC 9728) names Keycloak as the authorization server, which is how an MCP client finds where to sign in.
2. **Two people sign in.** Both tokens carry the server's URL, `http://localhost:8080/mcp`, as audience; only
   the order desk's carries the realm role `adventureworks:write`.
3. **Same server, different tools.** `tools/list` gives the analyst 11 tools and the order desk 15.
4. **Reads for everyone.** The analyst runs `report_sales_by_territory`.
5. **Writes refused by token.** The analyst calls `update_sales_order` anyway: `403 insufficient_scope`,
   before the database is touched.
6. **Writes allowed by token.** The order desk approves an open order with the `revisionNumber` it read; the
   revision goes up by one.
7. **No lost updates.** A second write with the old revision gets `CONFLICT`, with the call that re-reads the
   order past the cache. Each server instance reads writable entities from the database every time, so several
   instances behind a load balancer cannot serve each other stale orders.
8. **Audit.** Each call is logged with the token's subject and client id, never the token.

## Watch it run: metrics

A four-minute narrated walkthrough of one run, from agents reading to a full pool:

https://github.com/user-attachments/assets/3919606c-3e43-45d1-bba4-e68ce6e54736

The server exports OpenTelemetry metrics ([connections and monitoring](../../../docs/connections-and-monitoring.md#metrics-with-opentelemetry)).
The `monitoring` profile adds Prometheus, which scrapes them, and Grafana, with a ready-made Persidom MCP
dashboard. Ports 3000 and 9090 must also be free.

On a Mac with Colima instead of Docker Desktop, check two things first: `--build` needs BuildKit
(`brew install docker-buildx`), and the checkout must be in a folder Colima can read, such as your home folder.
By default macOS doesn't let Colima read `~/Documents`, so the build and the dashboard files fail there.

Start the stack:

```sh
docker compose --profile monitoring up -d --build
docker compose --profile monitoring ps     # mcp, prometheus and grafana should be running
```

Then open the dashboard in your browser at <http://localhost:3000> (on a Mac, `open http://localhost:3000`).
Anyone can view it without signing in; sign in as admin / admin to edit it. Prometheus itself is at
<http://localhost:9090>. With the dashboard open, play about three minutes of traffic:

```sh
./load.sh
```

When you're done, stop everything (this removes the containers, Grafana included):

```sh
docker compose --profile monitoring down
```

```mermaid
flowchart LR
    load["load.sh<br/>(agents)"] -- "tools/call" --> mcp["MCP server<br/>:8080/mcp"]
    prom["Prometheus :9090"] -- "scrape every 5s<br/>mcp:9464/metrics" --> mcp
    grafana["Grafana :3000"] -- "PromQL" --> prom
```

The metrics port, 9464, is only on the Compose network: it is not published on your machine, and it is never the
MCP port. `load.sh` changes no data. It first restarts the server with a small demo pool, 3 connections with no
wait for a free one (`AW_POOL_MAX`, `AW_POOL_WAIT_SECONDS`), so that act 3 can fill it. Then it plays three acts,
and says which panels to watch:

| Act | What happens | Where it shows |
|---|---|---|
| 1. Agents read | Three analysts run reports, queries and lookups for two minutes, one call at a time each, so the pool never runs out | Calls per second and p95 call time by tool; database time and queries per entity; connections in use |
| 2. A stale write | The order desk approves an order with an old revision, three times. Each is refused with `CONFLICT`, and nothing changes | CONFLICT since the server started; Errors in the last minute |
| 3. Too many calls | 60 calls at once against the 3 connections: a few are answered, the rest get `BUSY` at once | Connections at max; BUSY; Pool sizing at 100% of max |

Last, it lists every metric name and label Prometheus holds, to show that tool, entity and error names are all
there is: no SQL, argument or row value is exported. `./load.sh --reads 30` runs only the first act. The server
keeps the demo pool afterwards; `docker compose up -d mcp` restores the usual one.

The dashboard's **Pool sizing** row answers "is the pool the right size?" for the time range shown, using the
rules in [sizing the pool](../../../docs/connections-and-monitoring.md#sizing-the-pool): grow `max` when calls wait
or get `BUSY`, shrink it when the peak stays well under it at the busiest time. The dashboard is
[`monitoring/grafana/dashboards/persidom-mcp.json`](monitoring/grafana/dashboards/persidom-mcp.json): import
it into your own Grafana as it is.

To push to an OpenTelemetry collector instead of being scraped, set `monitoring.metrics: otlp` and the standard
`OTEL_EXPORTER_OTLP_*` variables (see the guide).

### Walkthrough: one run

These screenshots come from one run of `./load.sh` on a Mac (Colima, Apple silicon); your numbers will differ a
little. The full log is in [`media/load-sample-output.txt`](media/load-sample-output.txt).

**Act 1, agents read.** After two minutes the top row shows 1,245 calls and no errors. *Calls per second by tool*
shows which tools the analysts lean on, and *p95 call time* shows how long the slowest 5% of calls take, per tool.

![Act 1: calls, errors and call time by tool](media/metrics-act1-calls.png)

Further down, the **EclipseLink** row breaks the same work down by entity: database time and queries per second
for `SalesOrderHeader`, `Product`, `Customer` and the rest. Entity names come from the server definition, so this
is where to look when one tool gets slow. *Slow queries in the last minute* stays empty here: the demo sets the
slow line at 50 ms (`AW_SLOW_QUERY_MILLIS`) and every query in this run was faster.

![Act 1: database time and queries per entity](media/metrics-act1-eclipselink.png)

**Act 2, a stale write.** The order desk approves order 75128 three times with revision 0 while the order is at
revision 1. Each call is refused with `CONFLICT` and nothing changes. *CONFLICT since the server started* reads 3,
and *Errors in the last minute* shows them against `update_sales_order`. In real use the agent then re-reads the
order and asks the user, rather than retrying.

![Act 2: three CONFLICT errors on update_sales_order](media/metrics-act2-conflict.png)

**Act 3, too many calls.** 60 calls arrive at once against 3 connections with no wait allowed: 19 are answered and
41 get `BUSY` straight away. *Connections* sits at the max of 3, the BUSY line jumps, and **Pool sizing** shows
the peak at 3 of 3, 100% of max, in red. That is the signal to grow `max` (or allow a short wait); a pool whose
peak stays well under max at the busiest time could shrink.

![Act 3: connections at max, BUSY and pool sizing at 100%](media/metrics-act3-pool.png)

**The end.** The run finishes with 1,600 calls and 44 errors: the 3 conflicts and 41 BUSY refusals. Act 4 then
lists every metric name and label Prometheus holds, so you can check that no SQL, argument or row value is there.
The full dashboard at each step: [act 1](media/metrics-1-reads.png), [act 2](media/metrics-2-conflict.png),
[act 3](media/metrics-3-busy.png), [the end](media/metrics-4-end.png).

## Load test

`./load-test.sh` plays many agents against this server at rising rates with the
[load harness](../../../docs/load-testing.md): it restarts the server with its GC log, runs the harness, and writes a
summary to `load-results/`. It needs Java 21 and Maven besides Docker, and it adds order lines to the seeded open
orders, so reset the data afterwards with `docker compose up -d --force-recreate db mcp`.

```sh
./load-test.sh                                  # 40 agents at 1, 2, 4 and 8 sessions per second
./load-test.sh --agents 400 --rates 16,32,64,128,192,256
```

Each agent signs in as `analyst` or `orderdesk` and works in sessions of four calls taken from
[SCENARIOS.md](../SCENARIOS.md): browsing, reports, and order entry that writes to the order it read in its previous
session, so other agents' writes in between give real `CONFLICT`s.

### First run (2026-12-19)

The first run (roadmap M5) used this sample's definition, Keycloak realm and server build, and the database from
`../db/install.sh`, in a Linux cloud machine with 4 vCPUs and 15 GB, which the server, PostgreSQL 16, Keycloak and the
harness all shared. The server ran on the JVM's defaults: G1, with a maximum heap of 3.4 GB. 400 agents (200 browse,
120 report, 80 order entry) shared the 20 open orders; each rate ran for 60 seconds after a 30 second warm-up.

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 16 | 62.5 | 0.3 (2) | 4 | 12 | 32 | 151 | 0 | 0 | 29 | 98 (9.5) | 66 (72) | 199 |
| 32 | 125.0 | 0.6 (2) | 3 | 12 | 31 | 305 | 0 | 0 | 56 | 189 (10.5) | 66 (77) | 225 |
| 64 | 250.6 | 1.0 (4) | 2 | 11 | 29 | 609 | 0 | 0 | 132 | 416 (8.9) | 66 (74) | 275 |
| 128 | 500.2 | 1.9 (6) | 3 | 12 | 29 | 1218 | 0 | 0 | 166 | 575 (10.3) | 69 (81) | 376 |
| 192 | 752.0 | 5.6 (31) | 4 | 26 | 51 | 1838 | 0 | 0 | 121 | 663 (16.0) | 112 (117) | 529 |
| 256 | 905.8 | 1116.7 (1571) | 1511 | 2234 | 2378 | 2559 | 0 | 0 | 123 | 1234 (22.1) | 217 (256) | 725 |

Per tool at 192 sessions per second, the busiest rate before the limit:

| Tool | Calls | p50 ms | p95 ms | p99 ms | Outcomes |
|---|---:|---:|---:|---:|---|
| `add_order_line` | 2303 | 6 | 28 | 58 | CONFLICT 1838, ok 465 |
| `describe_entity` | 5760 | 2 | 12 | 25 | ok 5760 |
| `find_entity` | 10366 | 2 | 16 | 35 | ok 10366 |
| `query_entities` | 11520 | 3 | 16 | 33 | ok 11520 |
| `query_list_price_history` | 3455 | 2 | 14 | 29 | ok 3455 |
| `query_open_orders` | 2303 | 19 | 64 | 107 | ok 2303 |
| `report_sales_by_channel` | 3455 | 5 | 19 | 36 | ok 3455 |
| `report_sales_by_territory` | 3455 | 6 | 22 | 38 | ok 3455 |
| `report_top_products` | 3455 | 14 | 51 | 75 | ok 3455 |

What it found:

- **The pool's `min` was too low for HTTP.** The run began on the old HTTP default, `min` 2 with `max` 10. Up to
  125 calls per second it kept a p95 of 11 ms. At 64 sessions per second it reached only 136 calls per second, with a
  p95 of 28 seconds, 870 calls in flight, 86 failed calls, and `/health/ready` no longer answering. EclipseLink's
  pool opens every connection above `min` for one call and closes it afterwards, and it connects while it holds the
  pool's lock, so under load every call waited in line to sign in to PostgreSQL. Over HTTP, `min` now defaults to
  `max` ([decision Q13](../../../design/decisions.md#q13-connection-pooling)), and the table above is the new default.
- **About 750 calls per second with a p95 under 30 ms,** and a limit near 900, where the 4 shared CPUs were busy.
  Past it, calls queued: p95 rose to 2.2 seconds.
- **No `BUSY` even past the limit.** The extra calls queued inside the HTTP server before they reached the pool's
  admission, so they waited instead of getting a prompt `BUSY`. Roadmap M14 proposes admission ahead of that queue.
- **`CONFLICT` only where it should be.** 80 order entry agents shared 20 orders and wrote one session after they read,
  2 to 25 seconds later depending on the rate, so most writes found the order changed. Each `CONFLICT` was followed by the forced refresh it named, and no
  call failed in the server.
- **Heap and GC, for the JVM defaults (roadmap P10).** The heap still in use after a collection stayed near 66 MB
  up to 500 calls per second, 112 MB at 750, and at most 256 MB with 1,500 calls queued. The longest pause was 22 ms,
  and collection took under 1.5% of the time up to the limit and 2% past it. Each call allocated 200 to 725 KB: more
  as the load rose, and as the orders grew lines that `find_entity` returns. A heap per call in flight could not be
  told apart from that growth at these loads: calls are short, so even 750 calls per second held only 6 in flight.
  Below the limit a 256 MB heap would hold the live data with room to spare; a server that can be pushed past its
  limit needs about twice that, until M14 bounds the queue.

### Baseline on a Mac (2026-12-19)

The same command with `./load-test.sh` on Docker Compose: a MacBook Pro with an Apple M6 (12 cores, 32 GB) on mains
power, Colima with 8 CPUs and 16 GB for the containers, and the harness on the Mac itself. It is one run, so repeat
it two or three times before reading anything into small differences. Other idle database containers shared the VM.

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 16 | 63.5 | 0.4 (2) | 4 | 15 | 23 | 149 | 0 | 0 | 15 | 38 (4.4) | 71 (86) | 205 |
| 32 | 127.2 | 0.4 (2) | 2 | 9 | 19 | 302 | 0 | 0 | 36 | 63 (6.0) | 76 (97) | 218 |
| 64 | 254.4 | 0.6 (3) | 2 | 5 | 14 | 608 | 0 | 0 | 49 | 52 (2.4) | 68 (81) | 284 |
| 128 | 509.2 | 1.1 (4) | 2 | 6 | 14 | 1220 | 0 | 0 | 85 | 91 (1.7) | 78 (103) | 382 |
| 192 | 763.6 | 1.7 (8) | 2 | 7 | 14 | 1832 | 0 | 0 | 176 | 212 (2.7) | 82 (102) | 535 |
| 256 | 1018.4 | 2.5 (10) | 2 | 9 | 16 | 2450 | 0 | 0 | 272 | 406 (3.0) | 85 (129) | 732 |

The Mac kept a p95 under 10 ms at 1,018 calls per second, the highest rate tried, so this run does not show its limit.
The heap after GC stayed under 130 MB and the longest pause was 6 ms. Numbers from different machines measure the
machines, not a code change: compare runs on the same machine only.

Higher rates on the same Mac, with 800 agents and 4 sender threads:

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 384 | 1510.6 | 9.2 (152) | 3 | 19 | 63 | 4091 | 0 | 0 | 162 | 409 (19.1) | 134 (197) | 378 |
| 512 | 2011.8 | 18.9 (116) | 5 | 34 | 56 | 5448 | 0 | 0 | 218 | 803 (15.9) | 138 (164) | 614 |
| 768 | 901.4 | 240.7 (924) | 118 | 496 | 643 | 2481 | 0 | 129 | 96 | 559 (11.5) | 236 (254) | 813 |

It held 2,000 calls per second at a p95 of 34 ms and broke down at 768 sessions per second, with 129 calls that
never reached the server. The same rates with the harness on the Compose network (`./load-test.sh --in-network`),
which bypasses Colima's port forwarding from the Mac into its VM:

| Sessions/s | Calls/s | In flight, mean (max) | p50 ms | p95 ms | p99 ms | CONFLICT | BUSY | Other errors | GC pauses | Pause ms, total (max) | Heap after GC, mean (max) MB | Allocated per call KB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 512 | 2010.0 | 6.0 (64) | 2 | 10 | 24 | 5461 | 0 | 0 | 216 | 585 (18.4) | 140 (212) | 434 |
| 640 | 2503.2 | 47.8 (309) | 6 | 75 | 111 | 6788 | 0 | 0 | 260 | 1069 (14.0) | 155 (234) | 730 |
| 768 | 2147.1 | 2267.8 (3200) | 112 | 3312 | 3493 | 8619 | 0 | 0 | 308 | 2109 (38.6) | 364 (623) | 1060 |

So the failed calls were Colima's forwarding: on the Compose network none failed. The server kept up at 640 sessions
per second (2,500 calls per second, p95 75 ms) and fell behind at 768, with the pool full, about 70 calls waiting for a
connection and the rest queued ahead of it, so again no `BUSY` (roadmap M14). Other Java tests started on the Mac
during this run and left almost no idle CPU at 768, so 768 is not this Mac's true limit; measure the maximum on a
machine that runs nothing else.

## Connect an MCP client

Get a token (it lasts an hour; use `analyst` for the read-only view):

```sh
export AW_TOKEN=$(curl -s -d grant_type=password -d client_id=mcp-demo -d username=orderdesk -d password=orderdesk \
    http://localhost:8180/realms/adventureworks/protocol/openid-connect/token | jq -r .access_token)
```

- **MCP Inspector:** `npx @modelcontextprotocol/inspector`, then Transport *Streamable HTTP*, URL
  `http://localhost:8080/mcp`, and under Authentication the header `Authorization` with `Bearer <token>`.
- **Claude Code:**
  `claude mcp add --transport http adventureworks http://localhost:8080/mcp --header "Authorization: Bearer $AW_TOKEN"`,
  then ask it, for example, *Which territories sold the most last year?* or *Approve order 75140*.

The password grant is for the demo only. Real MCP clients sign the user in through the browser (authorization
code with PKCE). Signing in from Claude as a custom connector needs the server on a public HTTPS URL and dynamic
client registration in the realm; that is roadmap H5.

## How it is configured

The server's settings are in the definition, [`../definition/persidom.yaml`](../definition/persidom.yaml)
under `transport.http`, filled from environment variables that [`compose.yaml`](compose.yaml) sets:

| Variable | Demo value | Meaning |
|---|---|---|
| `AW_PUBLIC_URL` | `http://localhost:8080/mcp` | The endpoint's URL as clients reach it: the OAuth resource and the audience every token must carry |
| `AW_OAUTH_ISSUER` | `http://localhost:8180/realms/adventureworks` | Tokens must come from this issuer (`iss`) |
| `AW_OAUTH_JWKS_URI` | `http://keycloak:8080/.../certs` | Where the server fetches the signing keys. Needed here because the server reaches Keycloak on the Compose network, not at `localhost:8180`; by default the keys are found through the issuer's discovery document |
| `AW_OAUTH_WRITE_CLAIM` | `realm_access.roles` | The claim that must hold `adventureworks:write`. Default `scope`, an OAuth scope; Keycloak grants per-user permissions as roles, so the demo reads the realm roles |
| `AW_METRICS`, `AW_METRICS_HOST` | `prometheus`, `0.0.0.0` | Serve Prometheus metrics on port 9464, on every interface of the container. Unset, metrics are off |
| `AW_SLOW_QUERY_MILLIS` | `50` | Queries slower than this are counted and logged as slow (default 1000; low here so the demo shows some) |
| `AW_POOL_MAX`, `AW_POOL_WAIT_SECONDS` | empty | Pool size and wait. Empty keeps the HTTP defaults (10 connections, 10 s); `load.sh` sets 3 and 0 |

The Keycloak realm, [`keycloak/adventureworks-realm.json`](keycloak/adventureworks-realm.json), is imported at
startup: the public client `mcp-demo` (with an audience mapper that puts the server's URL in `aud`), the role
`adventureworks:write` and the two users. The admin console is at http://localhost:8180/admin (`admin` /
`admin`).

To run the server outside Docker against the same Keycloak, with the database from [../compose.yaml](../compose.yaml)
(steps 2 and 3a of the [sample README](../README.md#run-it)), from the repository root:

```sh
AW_DB_PASSWORD=adventureworks AW_OAUTH_ISSUER=http://localhost:8180/realms/adventureworks \
AW_OAUTH_WRITE_CLAIM=realm_access.roles \
java -jar "$JAR" --definition samples/adventureworks/definition --transport http
```

Without `AW_OAUTH_ISSUER` the server runs with no OAuth, bound to 127.0.0.1 only, for trying it with MCP
Inspector on one machine.

## An image for your own definition

The demo's `Dockerfile` builds the server from this checkout. For your own definition, `package --as image` builds
the same layout on `eclipse-temurin:21-jre` from the built JAR ([packaging](../../../docs/packaging.md)). For this
sample, once the PostgreSQL driver is in `samples/adventureworks/drivers` ([sample README](../README.md)):

```sh
java -jar "$JAR" package --definition samples/adventureworks/definition --as image --target linux-x64
docker run -p 8080:8080 -e AW_DB_URL=... -e AW_DB_PASSWORD=... -e AW_OAUTH_ISSUER=... adventureworks:0.1.0
```

## Sources and licences

The `compose.yaml` services other than the server pull these images. None is built into an image here.

| What | Image | Licence | Used for |
|---|---|---|---|
| Keycloak | `quay.io/keycloak/keycloak:26.8.2` | [Apache-2.0](https://github.com/keycloak/keycloak/blob/main/LICENSE.txt) | The demo's authorization server |
| Prometheus | `prom/prometheus:v3.16.0` | [Apache-2.0](https://github.com/prometheus/prometheus/blob/main/LICENSE) | `monitoring` profile: scrapes and stores the metrics |
| Grafana | `grafana/grafana:13.3.3` | [AGPL-3.0](https://github.com/grafana/grafana/blob/main/LICENSE) | `monitoring` profile: the dashboard. Run unmodified; the dashboard JSON and provisioning files are this sample's own |

The database image and its sources are in the [sample README](../README.md#sources-and-licences).
