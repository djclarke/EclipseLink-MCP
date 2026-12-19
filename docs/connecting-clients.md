# Connecting agents and clients

A Persidom MCP server speaks the Model Context Protocol, so any MCP client can use it: an IDE such as the
Eclipse Theia IDE or VS Code, Claude Desktop, Claude Code, Claude on the web, MCP Inspector, or an agent you write
yourself. Nothing in the server is specific to one client or model. This page explains the ways a client can reach a
server, which [package](packaging.md) fits each way, and what works today. Claude gets the most detail because it is
the client we test with; the same commands, arguments and URLs work in the others.

There are two transports, and the choice between them decides most of the rest:

- **stdio: the client starts the server.** The client runs `java -jar ...` as a child process on the user's machine
  and talks to it over standard input and output. Each user has their own copy of the server, with their own
  database settings. Nothing is hosted. This is the default.
- **Streamable HTTP: the client calls a hosted server.** You deploy one server, and every client calls its URL.
  Each caller signs in with OAuth, and their token decides whether they may write
  ([Remote HTTP with OAuth](remote-http-oauth.md)).

"Local" means where the server process runs, not where the database is. A server started over stdio on a laptop
can connect to a database anywhere the laptop can reach.

## The routes at a glance

| Route | Transport | What you hand out | Clients | Status |
|---|---|---|---|---|
| Desktop bundle (Claude Desktop extension) | stdio | A `.mcpb` per platform, with its own Java runtime (`package --as mcpb`) | Claude Desktop and other [MCP Bundle](https://github.com/modelcontextprotocol/mcpb) clients | Works |
| Client config with a JAR | stdio | The bundled JAR (`package --as jar`), or the runtime JAR plus a definition folder | Eclipse Theia, VS Code, Claude Code, Claude Desktop, MCP Inspector, your own agent, any stdio client | Works. Needs Java 21 on the user's machine |
| Hosted server, token in a header | Streamable HTTP | A URL and a way to get a token (`package --as image`) | Claude Code, VS Code, MCP Inspector, any client that can send an `Authorization` header | Works. Tried end to end with the [AdventureWorks HTTP sample](../samples/adventureworks/http/README.md) |
| Hosted server, local, no sign-in | Streamable HTTP | Nothing: the server listens on `127.0.0.1` only | MCP Inspector or Claude Code on the same machine | Works, for testing only |
| Claude custom connector | Streamable HTTP | A public HTTPS URL; users sign in through the browser | Claude on the web, Claude Desktop, Claude mobile | Not tried yet (roadmap H5) |

## Which one to choose

- **A few people, often the data owner, using Claude Desktop:** the desktop bundle. Each person installs it as a
  Claude Desktop extension and enters their own database settings. The password stays in their system's credential store.
  No hosting and no identity provider.
- **Developers using an IDE such as Eclipse Theia or VS Code, Claude Code, or their own agent:** a client config that starts the bundled JAR. It is
  one file to share, and the config can be checked into a project.
- **Many people, or different read and write rights per person:** one hosted server from the container image,
  behind your identity provider. The database password stays with the deployment, and nothing is installed on
  users' machines.

The [packaging guide](packaging.md) compares the bundle and the hosted server in its section "Bundle or remote
server?", and shows how to build each package.

## Eclipse Theia

The [retrieval agent sample](../samples/retrieval-agent/README.md) runs in the AI chat of the [Eclipse Theia IDE](https://theia-ide.org).
`theia/setup.sh` writes a `.theia/settings.json` that starts the server over stdio, with the read tools allowed
without asking and the write tools set to ask first. Theia does not pass the server's instructions to the model, so
`setup.sh` copies them into the chat agent's prompt. See the sample's README.

Theia can also call remote MCP servers by URL, with a token or OAuth. That has not been tried with Persidom MCP
(roadmap S7). Theia AI also reads Agent Skills (alpha in Theia), so the design-time skill can run there
([Building a server definition](building-a-definition.md#use-the-skill)).

## VS Code

VS Code's chat (GitHub Copilot) uses MCP servers too. Run **MCP: Add Server** from the Command Palette and choose
*Command (stdio)* with the same `java -jar ...` command and environment as a client config, or *HTTP* with the
server's URL and an `Authorization: Bearer <token>` header. VS Code can prompt for a password or token and keep it
in its secret storage instead of the config file. VS Code's [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
has the file formats. This has not been tried with Persidom MCP yet ([roadmap N3](../design/roadmap.md#agent-neutral)).

## Claude Desktop

**Desktop bundle, installed as an extension.** Claude Desktop installs a `.mcpb` as a desktop extension. In
**Settings → Extensions** (in newer versions, **Settings → Desktop app**, then **Manage** next to **Extensions**),
click **Advanced settings**, then **Install Extension…**, choose the file and fill in the form: the database URL,
user and password, and *Allow changes* when the definition has writes. A bundle with a required setting that has no
default, such as the password, installs switched off, so check that it is on, then start a new chat. The extension
stays on that page, where the user changes its settings later. See
[Install it in Claude Desktop as an extension](packaging.md#install-it-in-claude-desktop-as-an-extension).

**Config file.** Without a bundle, add the server to the `mcpServers` section of `claude_desktop_config.json`,
with `java` as the command and the bundled JAR as its argument, as in [Bundled JAR](packaging.md#bundled-jar).
This needs Java 21 or later and leaves the password in the config file unless the descriptor reads it from your
computer's keychain with `${keychain:...}` or from a `${file:...}` secret
([Credentials](connections-and-monitoring.md#credentials)).

Claude Desktop may start more than one copy of a stdio server, for example for Cowork. A client/server database
such as PostgreSQL needs nothing for this; an embedded H2 file needs `;AUTO_SERVER=TRUE`
([Getting started](getting-started.md#connect-an-mcp-client)).

**Hosted server.** Claude Desktop reaches a hosted server as a custom connector, the same as Claude on the web,
not through its config file. See [Claude custom connector](#claude-custom-connector) below.

## Claude Code

**stdio.** Add the server with `claude mcp add`. Everything after `--` is the command that starts it:

```sh
claude mcp add sales -e DB_URL=jdbc:postgresql://db:5432/sales -e DB_USER=mcp_reader -e DB_PASSWORD=... \
  -- java -jar /path/to/sales-1.0.0.jar
```

With `--scope project`, Claude Code writes the entry to `.mcp.json` in the project, which you can commit so the
team shares it. Keep the password out of that file: read it from an environment variable that each developer sets,
or from a `${file:...}` secret in the descriptor. Add `--writes none` after the JAR for a read-only view of a
definition that has writes.

Claude Code does not install `.mcpb` bundles, so use the bundled JAR or the runtime JAR with `--definition`.

**Streamable HTTP with a token.** Point Claude Code at the server's URL and send an access token in a header:

```sh
claude mcp add --transport http sales https://mcp.example.com/mcp --header "Authorization: Bearer $TOKEN"
```

The [AdventureWorks HTTP sample](../samples/adventureworks/http/README.md#connect-an-mcp-client) gets the token
from its Keycloak realm with a demo-only password grant. A token expires (an hour in the sample), and then the
server answers `401` until you add the server again with a new one.

Claude Code can also sign in through the browser for itself, using OAuth with a loopback redirect. That needs the
identity provider to register Claude Code as a client, by dynamic client registration, a client ID metadata
document, or a client you create and pass with `--client-id`. The sample realm is not set up for this yet, and it
has not been tried (roadmap H7).

**Local HTTP without sign-in.** For testing on one machine, a server started with `--transport http` and no
`auth.issuer` listens on `127.0.0.1` only, and Claude Code or MCP Inspector can call
`http://127.0.0.1:8080/mcp` with no token. Don't use this for shared data.

**The design-time skill.** Claude Code is also where we build definitions: the
[configure-server-from-schema](../skills/configure-server-from-schema/SKILL.md) skill runs in a clone of this
repository. It is in the open Agent Skills format, so other coding agents can run it too
([Building a server definition](building-a-definition.md#use-the-skill)). That is design time, not a connection to a
finished server.

## Claude custom connector

Claude on the web, Claude Desktop and Claude mobile reach a hosted server as a custom connector, added by its URL.
The connection is made from Anthropic's servers, not from the user's machine, so:

- the server needs a **public HTTPS address** that Anthropic's servers can reach, and so does the identity
  provider's discovery metadata. A server on `localhost`, or only on your company network, can't be used this way;
- the identity provider must let Claude register as a client: dynamic client registration, a client ID metadata
  document, or a client ID that the person adding the connector enters, with the redirect URI
  `https://claude.ai/api/mcp/auth_callback`.

The server side is built: the `401` challenge, the protected resource metadata that names the identity provider,
and token validation with read and write access per caller. Using it as a Claude connector end to end, with setup
pages for common identity providers, is roadmap H5 and has not been tried yet. Anthropic's own requirements are in
[Authentication for connectors](https://claude.com/docs/connectors/building/authentication).

## Your own agent

**The retrieval agent sample.** [samples/retrieval-agent](../samples/retrieval-agent/README.md) is a small Java
application built with [LangChain4j](https://docs.langchain4j.dev) that runs a logged agent loop against a local
model in Ollama. It starts the Persidom MCP server as a child process over stdio
(`StdioMcpTransport`), with the server JAR, the definition and any extra options such as `--writes none` taken from
`agent.properties`. Everything, model included, runs on one machine. It is a template for an agent that runs
beside its own server.

**The event agent sample.** [samples/event-agent](../samples/event-agent/README.md) uses the same stack for an
agent that nobody asks: a watcher calls named queries on a schedule, without the model, and starts the agent when a
row starts matching, such as an order becoming overdue. It shows where each part runs: the server runs the queries
and stays stateless, the watcher remembers what it has seen, and the agent runs only when something happened.

**Any MCP client library.** An agent in any language can start the server over stdio, or call a hosted server over
streamable HTTP with a bearer token, using its language's MCP SDK. The server's generated instructions, sent when
the client connects, tell the model which entities, queries, reports and writes exist.

The retrieval agent over streamable HTTP is not in the sample yet (roadmap S7).

## MCP Inspector

[MCP Inspector](https://github.com/modelcontextprotocol/inspector) (`npx @modelcontextprotocol/inspector`) lets you
call tools by hand. Use the stdio transport with the same command as a client config, or *Streamable HTTP* with
the server's URL and an `Authorization: Bearer <token>` header. For a quick look without any client, the
`call` command runs one tool from the command line ([Building a server definition](building-a-definition.md)).

## Read and write access on each route

Servers are read-only unless the definition enables writes in `tools.writes` ([Writes](writes-and-locking.md)).
Every route can only narrow that set, never widen it, and the database account's grants still apply.

| Route | Who decides whether a user may write |
|---|---|
| Desktop bundle | The user, with *Allow changes* (off by default), and the database account they enter |
| Client config | Whoever writes the config: `--writes none` makes it read-only. Each user's database account |
| Hosted server | The caller's token: write tools need the write scope or role. A caller without it doesn't see them. One deployment serves readers and writers |

On a hosted server every caller uses the deployment's one database account, so give each person read or write
rights through the identity provider, not through separate servers.

## Where the database password lives

| Route | Password |
|---|---|
| Desktop bundle | Entered at install, kept in the system's credential store by the client |
| Client config | In your computer's keychain (`${keychain:...}`, stored with `persidom secret set`), in a file the descriptor reads with `${file:...}`, or in the client's config as an environment variable |
| Hosted server | With the deployment only, as an environment variable, a mounted secret, or in a secrets server such as OpenBao (`${openbao:...}`). Users never see it |

## Not built yet

- **A Claude custom connector end to end** (roadmap H5): the server side is built, but it hasn't been tried
  against Claude, and the sample realm has no dynamic client registration.
- **Browser sign-in from Claude Code and other native clients** (roadmap H7): today the HTTP sample passes a token
  in a header.
- **The skill without a clone** (roadmap P9): the design-time skill as a Claude Code plugin, and a skill that no
  longer assumes a clone. The runtime JAR and a skills zip are released ([From a release](getting-started.md#from-a-release)).
- **The retrieval agent and Theia over streamable HTTP** (roadmap S7). Both use stdio today.
- **VS Code, and the skill in agents other than Claude Code** (roadmap N3): the documented steps follow each tool's
  own docs, but have not been tried end to end.

Persidom MCP is an incubator project: independent, not an official Eclipse Foundation or EclipseLink project.
