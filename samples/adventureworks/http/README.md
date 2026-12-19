# AdventureWorks over HTTP with OAuth

The [AdventureWorks sample](../README.md) as a shared server: one deployment that colleagues reach over
streamable HTTP, signing in through an identity provider. What each caller may do comes from their access
token, not from which server they reach:

| User (password) | Keycloak realm role | Tools |
|---|---|---|
| `analyst` (`analyst`) | none | 11 read tools: entities, reports, named queries |
| `orderdesk` (`orderdesk`) | `adventureworks:write` | The same, plus `create_sales_order`, `add_order_line`, `update_sales_order`, `update_email_address`, `update_address` |

Four containers and a one-shot setup, started by one Compose file:

```mermaid
flowchart LR
    client["MCP client<br/>demo.sh, MCP Inspector, Claude Code"]
    keycloak["Keycloak :8180<br/>realm adventureworks"]
    mcp["Persidom MCP :8080/mcp<br/>stateless HTTP on Jetty,<br/>JWT checks with Nimbus"]
    db[("PostgreSQL<br/>adventureworks")]
    bao["OpenBao<br/>the wallet: database login"]
    client -- "1 sign in, get a token" --> keycloak
    client -- "2 MCP + Bearer token" --> mcp
    mcp -. "signing keys (JWKS)" .-> keycloak
    mcp -- "JDBC, account mcp_adventureworks" --> db
    mcp -. "0 at startup: AppRole login, read the password" .-> bao
```

## Run it

You need Docker Desktop (or another Docker with Compose), `curl` and `jq` (macOS 15 ships `jq`; otherwise
`brew install jq`). Ports 8080 and 8180 must be free. Java and Maven are not needed: the server is built
inside Docker from this checkout.

```sh
cd samples/adventureworks/http
docker compose up -d --build     # first time: a few minutes (loads the database, builds the server)
docker compose ps                # db, keycloak and openbao "healthy", mcp "running"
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
3. **Same server, different tools.** `tools/list` gives the analyst 11 tools and the order desk 16.
4. **Reads for everyone.** The analyst runs `report_sales_by_territory`.
5. **Writes refused by token.** The analyst calls `update_sales_order` anyway: `403 insufficient_scope`,
   before the database is touched.
6. **Writes allowed by token.** The order desk approves an open order with the `revisionNumber` it read; the
   revision goes up by one.
7. **No lost updates.** A second write with the old revision gets `CONFLICT`, with the call that re-reads the
   order past the cache. Each server instance reads writable entities from the database every time, so several
   instances behind a load balancer cannot serve each other stale orders.
8. **Audit.** Each call is logged with the token's subject and client id, never the token.

## The wallet

The server's database password is not in `compose.yaml`'s `mcp` service, its image or its environment. The
server reads it from [OpenBao](https://openbao.org), an open-source secrets server (MPL-2.0) with HashiCorp Vault's
API, when it starts:

1. `openbao` runs OpenBao in dev mode. `openbao-init` runs [`openbao/init.sh`](openbao/init.sh) once: it stores
   the database login at `secret/adventureworks/db`, writes a policy that can only read that secret, creates an
   AppRole `adventureworks-mcp` with that policy, and puts the AppRole's role ID and a secret ID in the `approle`
   volume, mode `600`, owned by the server's user. Then it exits.
2. The `mcp` service mounts that volume read-only. Its image's definition says
   `password: ${openbao:secret/adventureworks/db#password}`, and its environment says where OpenBao is and where
   the AppRole files are (`BAO_ADDR`, `BAO_ROLE_ID_FILE`, `BAO_SECRET_ID_FILE`).
3. At startup the server logs in with the AppRole, reads the secret once, and revokes its login token. Its
   log shows a warning that OpenBao is reached over plain HTTP, which is fine on the Compose network only.

See what is stored, and that the server's policy can read nothing else:

```sh
docker compose exec -e BAO_TOKEN=demo-root-token openbao bao kv get -mount=secret adventureworks/db
docker compose exec -e BAO_TOKEN=demo-root-token openbao bao policy read adventureworks-mcp
docker compose logs openbao-init mcp | grep -i openbao
```

The shared definition, [`../definition/persidom.yaml`](../definition/persidom.yaml), reads the password from
`${env:AW_DB_PASSWORD}`, for the stdio flow of the [sample README](../README.md). The demo's `Dockerfile`
changes that one line as it builds the image, and fails if the line isn't there.

**Before you use this pattern for real.** Dev mode keeps everything in memory, starts unsealed, and has a fixed
root token. A real deployment runs OpenBao with persistent storage, sealed and unsealed by its operators (or
auto-unseal), with TLS (`BAO_ADDR=https://...`, and `BAO_CACERT` for a private CA), and no root token left after
setup. An operator stores the login and creates the policy and AppRole once; the platform delivers the secret ID
to the server (for example as an orchestrator secret mounted with mode `400`) rather than a shared volume. The
server's options are in [Credentials](../../../docs/connections-and-monitoring.md#a-secrets-server-openbao).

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
| `BAO_ADDR`, `BAO_ROLE_ID_FILE`, `BAO_SECRET_ID_FILE` | `http://openbao:8200`, `/run/openbao/role-id`, `/run/openbao/secret-id` | Where the wallet is, and the AppRole login the server uses to read its database password ([The wallet](#the-wallet)) |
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
| OpenBao | `openbao/openbao:2.7.4` | [MPL-2.0](https://github.com/openbao/openbao/blob/main/LICENSE) | The wallet that holds the database login, and the one-shot `openbao-init` setup. Run unmodified, as separate containers; the server only calls its HTTP API |
| Keycloak | `quay.io/keycloak/keycloak:26.8.2` | [Apache-2.0](https://github.com/keycloak/keycloak/blob/main/LICENSE.txt) | The demo's authorization server |
| Prometheus | `prom/prometheus:v3.16.0` | [Apache-2.0](https://github.com/prometheus/prometheus/blob/main/LICENSE) | `monitoring` profile: scrapes and stores the metrics |
| Grafana | `grafana/grafana:13.3.3` | [AGPL-3.0](https://github.com/grafana/grafana/blob/main/LICENSE) | `monitoring` profile: the dashboard. Run unmodified; the dashboard JSON and provisioning files are this sample's own |

The database image and its sources are in the [sample README](../README.md#sources-and-licences).
