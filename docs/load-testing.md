# Load testing

How a server holds up when many agents use it at once: how long calls take as the load rises, when the connection
pool runs out (`BUSY`), and how much heap and garbage collection each call costs. The load harness in the repository's
`load/` folder answers these by playing agents against a server over streamable HTTP. It is a developer tool: it never
ships in the runtime JAR, and it runs on demand, not in CI.

The harness's agents follow the [AdventureWorks sample](https://github.com/djclarke/Persidom-MCP/tree/main/samples/adventureworks)'s
scenarios, so today it runs against that sample's definition. Results from the sample are in its
[HTTP README](https://github.com/djclarke/Persidom-MCP/tree/main/samples/adventureworks/http/README.md#load-test). If you want profiles for your own
definition, please [ask for them](https://github.com/djclarke/Persidom-MCP/issues).

## Run it against the sample

With the AdventureWorks HTTP sample up (`docker compose up -d --build` in `samples/adventureworks/http`):

```sh
cd samples/adventureworks/http
./load-test.sh                                  # the default steps, about six minutes
./load-test.sh --rates 2,4 --step-seconds 30    # any harness option below
```

The script builds the harness, restarts the server with its garbage collector log on standard output, follows that
log, and runs the harness with every agent signed in at the sample's Keycloak. The summary is written to
`load-results/run-<time>.md`, next to the GC log it was read from. It needs Docker, curl, Java 21 and Maven.

At high rates the host's port forwarding can run out before the server does: on a Mac, Docker Desktop and Colima
pass every connection from the host into their virtual machine through a proxy. `./load-test.sh --in-network ...`
runs the harness instead as the sample's `load` Compose service, on the same network as the server, built from
`load/Dockerfile`; it then needs only Docker and curl.

The order entry agents add lines to the seeded open orders, so the run changes data. Reset the sample afterwards with
`docker compose up -d --force-recreate db mcp`, which also restores the server without its GC log. With the
`monitoring` profile up, Grafana shows the run as it happens.

## Run the harness by hand

```sh
mvn -q -f load/pom.xml package
java -jar load/target/persidom-mcp-load.jar --url http://localhost:8080/mcp --gc-log server-gc.log
```

To have a GC log to read, start the server with `-Xlog:gc,gc+init:stdout:utctime` (or `:file=server-gc.log:utctime`).
Without `--gc-log` the summary has no heap or GC columns.

| Option | Default | What it sets |
|---|---|---|
| `--url` | `http://localhost:8080/mcp` | The server's MCP endpoint |
| `--issuer` | `http://localhost:8180/realms/adventureworks` | The OAuth issuer; agents sign in at its token endpoint |
| `--token-url` | the issuer's, Keycloak style | The token endpoint, for another authorization server |
| `--no-auth` | | Send no token, for a server run without OAuth |
| `--client-id` | `mcp-demo` | The public client the agents sign in with |
| `--read-user`, `--write-user` | `analyst:analyst`, `orderdesk:orderdesk` | The users for reading agents and order entry agents, as `name:password` |
| `--agents` | 40 | How many agents |
| `--mix` | `browse=5,report=3,order=2` | The profiles, by weight |
| `--rates` | `1,2,4,8` | Sessions per second, one step each |
| `--step-seconds` | 60 | How long each step runs |
| `--warmup-seconds` | 30 | A warm-up at the first rate, not recorded |
| `--pause-seconds` | 5 | Quiet time between steps |
| `--hot-orders` | 20 | Open orders the order entry agents share: fewer give more `CONFLICT`s |
| `--threads` | 2 | Sender threads of the generator |
| `--timeout-seconds` | 60 | A call that takes longer counts as failed |
| `--gc-log` | | The server's GC log, read after the run |
| `--label` | | Where it ran, for the summary |
| `--out` | `target/load-results/run-<time>.md` | The summary |
| `--seed` | 1 | The random seed, for a repeatable run |

## What the agents do

Every agent signs in for its own token and keeps it, and sends each tool call as one `POST /mcp`. The server is
stateless, so no MCP session is opened. An agent works in **sessions** of four calls in a row, the way an agent
works through a task, each call chosen from what the last ones returned:

| Profile | Signs in as | A session |
|---|---|---|
| `browse` | reader | `describe_entity`; a product search with `like`; `find_entity` for a product; a customer's orders through the path `customer.customerId` |
| `report` | reader | For a random quarter, `report_sales_by_territory`, `report_sales_by_channel` for one territory and `report_top_products`; then `query_list_price_history` for a product ([scenarios 1 and 4](https://github.com/djclarke/Persidom-MCP/tree/main/samples/adventureworks/SCENARIOS.md)) |
| `order` | writer | `add_order_line` to the order it read in its last session, with the revision it read then; after a `CONFLICT`, exactly the forced refresh that the error names in `details.refresh`, or otherwise a read of that order; then `query_open_orders` and `find_entity` for the next order and its lines, which it writes to in its next session ([scenarios 2 and 3](https://github.com/djclarke/Persidom-MCP/tree/main/samples/adventureworks/SCENARIOS.md)). Its first session only reads |

The load is set by the **session rate**, not by the number of agents. The harness uses the Eclipse Jetty team's
[Jetty Load Generator](https://github.com/jetty-project/jetty-load-generator), which starts sessions at a steady rate
whether or not the server keeps up, the way agents keep arriving whatever the server's latency. Each generator user is
one agent, taken in turn, so an agent's think time between sessions is about the number of agents divided by the
rate: 200 agents at 20 sessions per second each start a session every 10 seconds. Within a session the calls run back
to back, which is harder on the server than an agent that thinks between calls.

An order entry agent writes one session after it reads, so its think time lies between the read and the write, as
when an agent shows the user the order and waits for a yes. Meanwhile another agent may have added a line to the same
order. A `CONFLICT` is part of that normal work: the agents share a few open orders (`--hot-orders`; the sample has 20),
and two that read the same revision cannot both add a line. It is counted on its own, never as an error, and it rises
with the rate, because more writes land on each order during an agent's think time.

## Reading the summary

The summary has one row per step, then one row per tool for the whole run.

| Column | Meaning |
|---|---|
| Calls/s | Tool calls answered per second |
| In flight, mean (max) | Calls sent and not yet answered, sampled every 20 ms |
| p50, p95, p99 ms | Call time seen by the agent, from sending the request to the end of the answer |
| CONFLICT | Writes refused because the order changed since it was read |
| BUSY | Calls refused because no database connection came free in time: see [BUSY](connections-and-monitoring.md#busy) and [sizing the pool](connections-and-monitoring.md#sizing-the-pool) |
| Other errors | Anything else that did not answer `ok`: should be 0 |
| GC pauses, Pause ms | The server's collections in the step, their total and longest pause |
| Heap after GC | The heap still in use after each collection: the live data plus what the collector left for later |
| Allocated per call | The heap the server allocated in the step, divided by the calls: what drives how often it collects |

Below the table, **heap per call in flight** is the slope of heap after GC against calls in flight across the steps:
the memory a call holds while it runs. With allocation per call, it sizes the JVM's heap for the number of calls a
server should carry at once ([roadmap P10](https://github.com/djclarke/Persidom-MCP/blob/main/design/roadmap.md#packaging-spec-server-definition-35)).
It is an estimate: G1 leaves old garbage in the heap until a mixed collection, so a run with few calls in flight
gives a noisy slope.

## Not built yet

Results kept per release with a compare step that flags a slowdown, a short smoke run in CI, soak tests, hostile
traffic and several instances behind a load balancer are on the [roadmap](https://github.com/djclarke/Persidom-MCP/blob/main/design/roadmap.md#load-testing)
(W3 to W7).
