# Remote HTTP with OAuth

Over stdio, each user runs their own copy of the server. Over HTTP, you deploy one server and colleagues add its URL
to their MCP client, signing in through your organization's identity provider: for example Claude (web, desktop or
mobile) as a custom connector, or VS Code, Eclipse Theia or Claude Code with a token.
Nothing is installed on their machines. The precise rules are in
[server definition 5.4](../design/server-definition.md#54-http-endpoint-and-oauth).

The quickest way to see it working is the [AdventureWorks HTTP sample](../samples/adventureworks/http/README.md):
one `docker compose up` starts the server, PostgreSQL and Keycloak with a ready-made realm and two test users.

## How it works

- **Streamable HTTP** at `/mcp`, served by embedded Eclipse Jetty.
- **Stateless.** No MCP session and no sticky sessions. Paging cursors and lock versions travel in the JSON, so
  any instance behind a load balancer can serve any call.
- **An OAuth resource server.** The server never issues tokens or sees passwords. Your identity provider signs
  users in and issues JWT access tokens. The server checks each token's signature against the provider's public
  keys, its expiry, its issuer, and that its audience is this server's URL, so a token issued for another service
  is refused.
- **Discovery.** A call without a valid token gets `401` with a pointer to the server's protected resource
  metadata, which names your identity provider. That is how Claude finds where to sign in.
- **No token passthrough.** The token is never sent to the database. The server connects with its own account.

## Configuration

Two settings make a working setup: the URL clients use, and the issuer.

```yaml
transport:
  type: http
  http:
    publicUrl: https://mcp.example.com/mcp           # the URL clients reach, and the token audience
    # host: 0.0.0.0                                  # default 0.0.0.0 with auth, 127.0.0.1 without
    port: 8080                                       # default 8080
    path: /mcp                                       # default /mcp
    allowedOrigins: []                               # browser origins allowed to call it. Default: none
    auth:
      issuer: https://login.example.com/realms/acme  # required. Signing keys are found through discovery
      # jwksUri: http://keycloak:8080/realms/acme/protocol/openid-connect/certs   # when the server reaches the
      #                                              #   issuer at a different address than clients do
      # audience: <publicUrl>                        # default: publicUrl
      # readScope: sales:read                        # default: none, any signed-in caller may read
      # writeScope: sales:write                      # default: <server.name>:write
      # writeClaim: scope                            # default scope. Or a claim such as realm_access.roles
```

- Every value accepts `${env:...}` and `${file:...}` references, so one definition serves several environments.
- An `issuer` that resolves to empty (`${env:ISSUER:-}`) means no OAuth. Without OAuth, the server binds only to
  `127.0.0.1` and logs a warning, for local testing with MCP Inspector. It refuses to start on any other address.
- No secret is needed to validate tokens: the issuer's keys are public. The only secret is still the database
  password.
- `--transport http` and `--port` on the command line override the descriptor.
- TLS is terminated by your ingress or load balancer.

Run it with the usual command. `--validate` shows the URL, the bind address and the OAuth settings:

```sh
java -jar persidom-mcp-server.jar --definition defs/sales --transport http
```

## Who can read and who can write

There is one deployment per definition. What each caller may do comes from their token, not from which server
they reach.

- **Reading.** Any signed-in caller can read what the server's database account can read. `readScope` limits who
  may connect at all.
- **Writing.** Write tools also need the write scope, `<server.name>:write` by default. A caller without it doesn't
  see the write tools in the tool list, and a direct call is refused with `403 insufficient_scope` before the
  database is touched.
- **Roles instead of scopes.** Many identity providers grant permissions as roles or groups. `writeClaim` names the
  claim to look in, and can be a dotted path such as `realm_access.roles` for Keycloak realm roles.
- **Narrowing only.** The token can only narrow access. The definition's `tools.writes`, `--writes none`, and the
  database account's grants still apply.

Every [audit line](audit.md) carries the token's subject and client id, never the token.

## Health checks

| Endpoint | Answers |
|---|---|
| `GET /health/live` | The process is up |
| `GET /health/ready` | The definition is loaded and a database connection works. The body includes the pool's state |

When every connection is busy with tool calls, readiness still answers `200`, with `"busy": true`, so a load
balancer doesn't drop a busy instance and push its load onto the others. See
[Connections, pool and monitoring](connections-and-monitoring.md).

## Setting up Keycloak

The AdventureWorks sample's realm, in `samples/adventureworks/http/keycloak`, is a working template:

- a public client, `mcp-demo`, with an audience mapper that puts the server's `publicUrl` in `aud`;
- a realm role, `adventureworks:write`, matched by `writeClaim: realm_access.roles`;
- two users, `analyst` (reads only) and `orderdesk` (reads and writes).

For another identity provider, create an API or resource whose identifier is the server's `publicUrl`, a write
scope or role, and a client for each MCP client, then copy the issuer URL into the descriptor.

## Adding it to Claude

Add a custom connector with the server's `publicUrl`. Claude discovers the identity provider from the server's
metadata and asks the user to sign in. Claude connects from Anthropic's servers, so the server and the identity
provider must be reachable at public HTTPS addresses, and the provider must let Claude register as a client. This
has not been tried end to end yet (roadmap H5). [Connecting agents and clients](connecting-clients.md) covers this and
the other ways to connect, such as Claude Code with a token in a header.

## Not built yet

- TLS served from a keystore, maximum concurrent calls, and per-caller rate limits.
- Security events for refused requests (`401` and `403`) in the audit stream, for collection by a SIEM. Today they
  go to the server log only.
- Dynamic client registration in the sample realm, so clients register themselves.
- Opaque tokens (introspection). Only JWT access tokens are supported.
- Notifications from server to client over HTTP.
- Per-caller row filters and field visibility. Every caller reads through the same database account.
