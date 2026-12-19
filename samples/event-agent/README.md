# Event-driven agent: start an agent when the data says so

[Persidom MCP](../../README.md) usually answers an agent that a person has started. This sample turns that
around: a **watcher** keeps an eye on the order data through MCP, and when a condition becomes true for a row it
**starts an agent** to investigate and write a brief for a person. In the sample, an order becomes overdue, or a
customer cancels one.

Everything runs on your own machine: PostgreSQL, a local model in [Ollama](https://ollama.com), a small Java host
application built with [LangChain4j](https://docs.langchain4j.dev), and the Persidom MCP server in front of the
database. The data is the [retrieval agent sample](../retrieval-agent/README.md)'s order database, moved to
PostgreSQL.

This sample stands on its own: everything it uses is in this folder, plus the server JAR built from this
repository. Persidom MCP is an [incubator project](../../README.md#status): independent, and not an
official Eclipse Foundation or EclipseLink project.

| Folder or file | What it is |
|---|---|
| [demo.sh](demo.sh) | The demo in one command: builds what is missing, rebuilds the database, plays the story |
| [simulate.sh](simulate.sh) | Changes the world from outside the MCP server: moves the clock, cancels or ships an order |
| [agent.properties](agent.properties) | The watches, the model endpoint, the server. Configuration only, no code |
| [agent/](agent) | The host application: the watcher ([Watcher.java](agent/src/main/java/io/github/djclarke/persidom/sample/events/Watcher.java)) and a logged agent loop ([AgentLoop.java](agent/src/main/java/io/github/djclarke/persidom/sample/events/AgentLoop.java)) |
| [db/](db) | The PostgreSQL database: [orders-postgresql.sql](db/orders-postgresql.sql) (schema, made-up data, accounts) and [setup-postgresql.sh](db/setup-postgresql.sh) |
| [definition/](definition) | The Persidom MCP server definition: read-only, with the two watched queries (`overdue_orders`, `cancelled_orders`), `order_details`, `customers` and the `order_value` and `late_orders` reports |
| [NOTICE.md](NOTICE.md) | Third-party material the sample downloads (the model, the driver, the agent's libraries) |

## Quick start (macOS)

You need Java 21, Maven, PostgreSQL and Ollama:

```sh
brew install openjdk@21 maven postgresql@17 ollama
brew services start postgresql@17
brew services start ollama
```

Then, from this folder:

```sh
./demo.sh
```

The first run builds the server and the agent, downloads the PostgreSQL JDBC driver and the model (about 5 GB for
`qwen3:8b`, once), and creates the `order_watch` database. Then it plays the story below, one poll per step, and
lists the briefs the agent wrote in `target/outbox/`.

To drive it yourself, start the watcher, which polls every 10 seconds until Ctrl-C:

```sh
./demo.sh --watch
```

and change things from a second terminal:

```sh
./simulate.sh tick           # a day passes: open orders promised for yesterday are now overdue
./simulate.sh cancel 1103    # the order system cancels an open order
./simulate.sh ship 1100      # the order system ships one
```

The open orders are 1023, 1026, 1029, 1064, 1078, 1100, 1103, 1105, 1106, 1108 and 1109.

## Who does what

```
  order system ──(changes orders)──▶ PostgreSQL ◀── Persidom MCP server (read-only, stateless)
                                                          ▲
                                     query_overdue_orders │ query_cancelled_orders      no model,
                                     every 10 s           │                             no tokens
                                                     ┌────┴─────┐
                                                     │ watcher  │ remembers which rows matched
                                                     └────┬─────┘
                                       a row enters the   │ result: start the agent with the row
                                                     ┌────▼─────┐
                                                     │  agent   │ ◀──▶ local model (Ollama)
                                                     └────┬─────┘ reads more through the same MCP tools
                                                          ▼
                                                  target/outbox/*.md  (a brief for a person)
```

- **The MCP server runs the queries.** A watched condition is an ordinary named query in the definition, such as
  `Order.overdueOrders` in [model/Order.xml](definition/model/Order.xml): open orders promised before `asOf`. Reviewed like
  any other query, and callable by agents too. The server keeps no state about who is watching.
- **The watcher decides when to look and remembers what it saw.** It calls the query tool itself, without the
  model, so a quiet day costs one query per watch per interval and no tokens. Its memory (the keys that matched
  last time) is a file per watch in `target/state/`, so it carries on after a restart.
- **The agent runs only when something happened.** It gets the task for that watch, with the row that triggered
  it, reads the current order with `query_order_details` and its value with `report_order_value`, looks at the
  customer's history with `report_late_orders`, `query_overdue_orders` and `query_cancelled_orders`, and writes a
  brief. It only reads: the server has no write
  tools, and the brief goes to a person, who decides what to do.

### The rules for an event

[Watcher.java](agent/src/main/java/io/github/djclarke/persidom/sample/events/Watcher.java) applies four:

1. **An event is a key that enters the result**: it matches now and did not at the last poll.
2. **A key that leaves the result is forgotten**, so if the condition becomes true again later, that is a new event.
3. **A key is recorded only after the agent finishes.** If the model is down or the watcher stops half way, the
   event comes again at the next poll: at least once, never silently lost.
4. **The first poll is the starting point.** Rows that already match when a watch first runs are not events, so
   starting the watcher does not set off one agent per old overdue order. `watch.startFrom=beginning` changes that.

Because the watcher compares whole results, a condition does not have to be a change to one row. "Overdue" becomes
true when the clock passes a promised date, with no row changing at all, which is why a database trigger alone
could not detect it.

### Adding a watch

A watch is configuration only. Write the named query (or report) for the condition, then add it to
`agent.properties`:

```properties
watch.names=overdue,cancelled,bigorders
watch.bigorders.tool=query_big_open_orders
watch.bigorders.arguments={"minValue": "10000"}
watch.bigorders.key=id
watch.bigorders.task=Order {key} is a large open order. Check the customer's history, then write the brief.\n{event}
```

`{today}` in the arguments or the task is the watcher's date, `{key}` the row's key and `{event}` the row as JSON.

## The story in `demo.sh`

The data runs from June to mid-October 2026, and the demo's clock starts on 2026-10-15 (`agent.today`).

1. **The watcher starts.** Five orders are already overdue and six already cancelled. They are the starting point:
   nothing happens.
2. **Two days pass** (`simulate.sh tick 2`). Order 1106 for Lakeshore Robotics was promised for 2026-10-16, so it
   is now overdue. The agent finds that the order is worth 2,848.00, and that Lakeshore has had two orders ship late
   and one cancelled since June.
3. **The order system cancels order 1105** (`simulate.sh cancel 1105`), a 2,209.00 order from Mont-Royal Imprimerie.
   The agent finds the customer with the worst record in the data: four orders shipped late, order 1029 overdue
   since July, and now a third cancellation.

The briefs are written by the model, so their wording varies from run to run and model to model. The figures above
are what the tools return; the brief should quote them and nothing else. Each brief file ends with the event the
watcher saw, as JSON.

The clock is simulated only so the demo is repeatable. Leave `agent.today` empty and the watcher uses the real date.

## A recorded run

This is `./demo.sh` on a MacBook Pro on 2026-12-19, with `qwen3:8b` in Ollama 0.40.21, PostgreSQL 16.16 and
Java 21. The story took 36 seconds, with nothing to build: about 18 seconds for the first event and 16 for the
second, nearly all of it the model. The watcher's output, with the startup lines left out:

```
==> 1. The watcher starts. What already matches is its starting point, not events
Poll, today is 2026-10-15
  overdue: 5 rows already match query_overdue_orders; that is the starting point, not events
  cancelled: 6 rows already match query_cancelled_orders; that is the starting point, not events

==> 2. Two days pass
The demo's date is now 2026-10-17
Poll, today is 2026-10-17
  overdue: event 1106 (2026-10-17)
    [1] model -> tool call (9.3s): query_order_details {"orderId":1106}
    [1] model -> tool call (9.3s): report_order_value {"orderId":1106}
    [1] model -> tool call (9.3s): report_late_orders {"fromDate":"2026-06-01","toDate":"2026-10-18","asOf":"2026-10-17"}
    [1] model -> tool call (9.3s): query_overdue_orders {"asOf":"2026-10-17","customerId":2}
    [1] model -> tool call (9.3s): query_cancelled_orders {"customerId":2}
    [2] model -> brief (8.0s)
  overdue: 1106 handled: .../samples/event-agent/target/outbox/2026-10-17-overdue-1106.md
  cancelled: 6 rows match, nothing new

==> 3. The order system cancels order 1105
The order system set order 1105 to CANCELLED
Poll, today is 2026-10-17
  overdue: 6 rows match, nothing new
  cancelled: event 1105 (2026-10-17)
    [1] model -> tool call (5.9s): query_order_details {"orderId":1105}
    [1] model -> tool call (5.9s): report_late_orders {"fromDate":"2026-06-01","toDate":"2026-10-18","asOf":"2026-10-17"}
    [1] model -> tool call (5.9s): query_overdue_orders {"asOf":"2026-10-17"}
    [1] model -> tool call (5.9s): query_cancelled_orders {"customerId":4}
    [2] model -> brief (8.8s)
  cancelled: 1105 handled: .../samples/event-agent/target/outbox/2026-10-17-cancelled-1105.md
```

The model asks for everything it needs in its first turn, as parallel tool calls, and writes the brief in its
second. The brief for order 1106, as the model wrote it:

```markdown
### Brief for Account Manager

**Lakeshore Robotics' Order 1106 is now overdue, valued at $2,848.00. This is significant as it indicates a potential delay in customer satisfaction and may affect future orders.**

**Facts:**
- **Order Value:** $2,848.00
- **Late Orders:** 3 late orders for Lakeshore Robotics
- **Overdue Orders:** Order 1106 is overdue
- **Cancelled Orders:** One cancelled order (Order 1010)

**Suggested Next Step:**
1. Contact Lakeshore Robotics to confirm the status of Order 1106 and understand any issues causing the delay.
2. Offer assistance to expedite the order and ensure future orders are processed on time.
```

And for order 1105:

```markdown
### Brief for Account Manager

**What happened and why it matters:**
Order 1105, cancelled by Mont-Royal Imprimerie, was worth $2,209.00. This customer has a history of late orders and currently has overdue orders, indicating potential risks to their account.

**Facts:**
- **Order Value:** $2,209.00
- **Late Orders:** 5 late orders (Quebec)
- **Overdue Orders:** 1 overdue order (Mont-Royal Imprimerie)
- **Cancelled Orders:** 3 cancelled orders (Mont-Royal Imprimerie)

**Suggested next step:**
Review the overdue order (ID 1029) and reach out to Mont-Royal Imprimerie to understand the reasons for the cancellations and address any concerns about their order history.
```

Each file also starts with a title line and ends with the event as JSON. Every figure in both briefs matches the
database on 2026-10-17. The 3 late orders for Lakeshore include 1106 itself. The wording has small slips: the 1105
brief says "overdue orders" where there is one, and neither brief says the amounts are in CAD.

### What earlier runs got wrong

This was the fourth run. The earlier ones changed the sample, and show what to expect from a small local model:

- **The first run never reached the model.** The server rejected `Order.orderDetails` at startup, because
  EclipseLink turns a query by primary key into a different query type, which Persidom MCP refused as "not a
  SELECT". That is fixed in the server, with a test.
- **The second run counted two overdue orders for Mont-Royal Imprimerie, which has one.** The model had to pick
  one customer's rows out of everyone's overdue orders, and counted an order due that day. `query_overdue_orders`
  now takes an optional `customerId`, and its description says that an order due today is not overdue yet.
- **The third run gave order 1106's value as 1,748.00, not 2,848.00.** It read the right lines and added them up
  wrongly. `report_order_value` now adds them up in the database, and the descriptions tell the model to quote it.

In the recorded run the model used both new tools for order 1106 but not for order 1105, where it added up the lines
and picked the customer's overdue order out by itself, and got both right. So the lesson stands: give the model
queries and reports that return the figure it needs, rather than rows it must count or add up, and check its briefs
before you trust them. A larger model, or a task in `agent.properties` that names the tools to use, makes slips
like these rarer.

## Polling, a scheduler, or MCP events

This sample polls from a long-running watcher, which works with any MCP server and any database. Two variations
need no code changes:

- **A scheduler instead of the loop.** `java -jar agent/target/event-agent.jar --once` polls once and exits, so
  cron, a systemd timer or a CI schedule can run it. The state files make each run carry on from the last.
- **Another agent runtime.** The watcher needs nothing but MCP tool calls, so the same pattern works with any MCP
  client library, or with a scheduled job that starts Claude Code, a Theia agent or a LangChain4j service when the
  query returns a new row.

Where this is heading: the MCP specification now has an
[Events extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md),
in which a server lists event types and clients poll for them with a cursor they hold, or receive them by webhook.
A watched query is a natural event type, so the watcher's polling could move into the server as declared watches,
with PostgreSQL `LISTEN`/`NOTIFY` triggers (planned for cache coordination) only waking a watch early. That is a
design discussion, not built.

## Using another model or endpoint

Change `llm.*` in `agent.properties`, or pass `--set` to `demo.sh`:

```sh
./demo.sh --set llm.model=llama3.1:8b
AGENT_SKIP_OLLAMA=1 LLM_API_KEY=... ./demo.sh --set llm.provider=openai --set llm.baseUrl=https://.../v1 --set llm.model=...
```

## Running the parts by hand

```sh
# The database, as a PostgreSQL superuser (PGHOST, PGUSER pick the server)
sh db/setup-postgresql.sh

# The PostgreSQL JDBC driver, which the runtime does not bundle
mvn -q dependency:copy -Dartifact=org.postgresql:postgresql:42.7.4 -DoutputDirectory=target/drivers

# The server on its own: check the definition, or call the watched query directly
export ORDERS_DB_PASSWORD=orders
java -jar ../../target/persidom-mcp-server-*.jar --definition definition --drivers target/drivers --validate
java -jar ../../target/persidom-mcp-server-*.jar call --definition definition --drivers target/drivers \
  query_overdue_orders '{"asOf":"2026-10-17"}'

# The watcher
(cd agent && mvn -q package)
java -jar agent/target/event-agent.jar            # every 10 seconds
java -jar agent/target/event-agent.jar --once     # one poll
```

The agent project's tests (`cd agent && mvn test`) check the watcher's rules. With the database set up, the
driver downloaded and the server built, `ORDER_WATCH_IT=1 mvn test` also plays the story against the real server
and database, with a scripted model in place of Ollama.

## The data

The schema and data are the retrieval agent sample's, made up, for a small Canadian distributor: 8 customers,
10 products, 109 orders from June to mid-October 2026 and their lines. On PostgreSQL the table and column names
are lower case, and two accounts are added:

| Account | Password | Used by | May |
|---|---|---|---|
| `mcp_orders` | `orders` | The Persidom MCP server | Read every table |
| `order_system` | `orders` | `simulate.sh`, standing in for the order system | Read, and change an order's status, shipped date and promised date |

Every entity is `external`, the default [kind](../../docs/entity-kinds.md): the order system changes rows while
the server runs, so nothing is cached and each poll sees the database as it is.

## Sources and licences

The sample's files are EPL-2.0 OR BSD-3-Clause. What it downloads when you run it (the model, the PostgreSQL
driver and the agent's libraries) is listed in [NOTICE.md](NOTICE.md).
