# AdventureWorks over HTTP with OAuth

The [AdventureWorks sample](../README.md) as a shared server: one deployment that colleagues reach over
streamable HTTP, signing in through an identity provider. What each caller may do comes from their access
token, not from which server they reach:

| User (password) | Keycloak realm role | Tools |
|---|---|---|
| `analyst` (`analyst`) | none | 11 read tools: entities, reports, named queries |
| `orderdesk` (`orderdesk`) | `adventureworks:write` | The same, plus `create_sales_order`, `add_order_line`, `update_sales_order`, `update_email_address` |

Three containers, started by one Compose file:

```mermaid
flowchart LR
    client["MCP client<br/>demo.sh, MCP Inspector, Claude Code"]
    keycloak["Keycloak :8180<br/>realm adventureworks"]
    mcp["EclipseLink MCP :8080/mcp<br/>stateless HTTP on Jetty,<br/>JWT checks with Nimbus"]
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

The server's settings are in the definition, [`../definition/eclipselink-mcp.yaml`](../definition/eclipselink-mcp.yaml)
under `transport.http`, filled from environment variables that [`compose.yaml`](compose.yaml) sets:

| Variable | Demo value | Meaning |
|---|---|---|
| `AW_PUBLIC_URL` | `http://localhost:8080/mcp` | The endpoint's URL as clients reach it: the OAuth resource and the audience every token must carry |
| `AW_OAUTH_ISSUER` | `http://localhost:8180/realms/adventureworks` | Tokens must come from this issuer (`iss`) |
| `AW_OAUTH_JWKS_URI` | `http://keycloak:8080/.../certs` | Where the server fetches the signing keys. Needed here because the server reaches Keycloak on the Compose network, not at `localhost:8180`; by default the keys are found through the issuer's discovery document |
| `AW_OAUTH_WRITE_CLAIM` | `realm_access.roles` | The claim that must hold `adventureworks:write`. Default `scope`, an OAuth scope; Keycloak grants per-user permissions as roles, so the demo reads the realm roles |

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
