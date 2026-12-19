# Retrieval agent with a local model

https://github.com/user-attachments/assets/124ea822-2bc5-4653-b917-e7138858e47e

_Walkthrough, 7:51: the value proposition, how the retrieval loop works, and the four example questions with their
results._

An agent that answers questions about an order database in plain language, with everything running on your
own machine: a local model in [Ollama](https://ollama.com), a small Java host application that runs the agent
loop, and [Persidom MCP](../../README.md) in front of the database. No question, row or answer leaves the machine.

It shows the retrieval loop that tool-calling agents use, step by step: the model works out what data it
needs, calls MCP tools, EclipseLink runs the queries against the database, and the results go back into the
model's context to produce the answer. It is the demo asked for in
[issue #29](https://github.com/djclarke/Persidom-MCP/issues/29).

This sample stands on its own: everything it uses is in this folder, plus the server JAR built from this
repository. Persidom MCP is an [incubator project](../../README.md#status): independent, and not an
official Eclipse Foundation or EclipseLink project.

| Folder or file | What it is |
|---|---|
| [demo.sh](demo.sh) | The whole demo in one command: builds what is missing, prepares the model, asks the questions |
| [prompts.txt](prompts.txt) | The example questions |
| [agent.properties](agent.properties) | Agent settings: the model endpoint, the server, the loop. Configuration only, no code |
| [agent/](agent) | The host application: an MCP client and an explicit, logged agent loop ([RetrievalAgent.java](agent/src/main/java/io/github/djclarke/persidom/sample/agent/RetrievalAgent.java)), built with [LangChain4j](https://docs.langchain4j.dev) |
| [db/orders-h2.sql](db/orders-h2.sql) | The database: schema, made-up data and its accounts, for H2 |
| [definition/](definition) | The Persidom MCP server definition: descriptor, mappings, two named reports, two named queries (`query_customers`, `query_open_orders`) and two write operations (`create_customer`, `update_customer`) |
| [theia/](theia) | The same chat in the Eclipse Theia IDE: `setup.sh` and the templates it fills |
| [NOTICE.md](NOTICE.md) | Third-party material the sample downloads (the model, the agent's libraries) |

## Quick start (macOS)

You need Java 21 and Maven (`brew install openjdk@21 maven`), and Ollama:

```sh
brew install ollama
brew services start ollama      # or run `ollama serve` in another terminal
```

Then, from a clone of this repository:

```sh
samples/retrieval-agent/demo.sh
```

The first run builds the server and the agent with Maven and downloads the model, `qwen3:8b` (about 5 GB, once).
After that, each run recreates the database and asks every question in `prompts.txt`, printing each step.
A Mac with Apple silicon and 16 GB of memory answers each question in a few seconds to a minute.

Other ways to run it:

```sh
samples/retrieval-agent/demo.sh "How many orders did Salish Sea Marine place in August?"   # one question
samples/retrieval-agent/demo.sh -i                                  # a chat: follow-ups, and adding or renaming customers; empty line to stop
samples/retrieval-agent/demo.sh --set llm.model=llama3.1:8b --prompts samples/retrieval-agent/prompts.txt
```

## The retrieval loop

```mermaid
sequenceDiagram
    actor User
    participant Agent as Agent host (Java, LangChain4j)
    participant LLM as Local model (Ollama, qwen3:8b)
    participant MCP as Persidom MCP server
    participant DB as Database (H2)
    User->>Agent: question
    Agent->>MCP: initialize, tools/list (once, at start)
    MCP-->>Agent: server instructions, tools and their schemas
    loop until the model answers
        Agent->>LLM: system prompt + instructions, conversation, tools
        LLM-->>Agent: tool call (for example report_late_orders with dates)
        Agent->>MCP: tools/call
        MCP->>DB: SQL from EclipseLink (JPA mappings, filters, reports)
        DB-->>MCP: rows
        MCP-->>Agent: JSON result
        Note over Agent: the result is added to the model's context
    end
    LLM-->>Agent: answer, from the results only
    Agent-->>User: answer and the trace of every step
```

The host is one Java class of under 400 lines, and the loop is written out rather than hidden in a framework, so each
step can be printed ([`ask`](agent/src/main/java/io/github/djclarke/persidom/sample/agent/RetrievalAgent.java)):

1. At start, the agent starts the Persidom MCP server as a child process (stdio), reads its instructions and
   lists its tools.
2. For each question, it sends the model the system prompt, the server's instructions, the question and the tool
   schemas.
3. If the model asks for tools, the agent calls each one on the MCP server and adds the result to the
   conversation, then calls the model again.
4. When the model replies without a tool call, that reply is the answer. `agent.maxSteps` (12) bounds the loop.

Every model call and tool call is printed with its arguments, a preview of its result and how long it took.

## Why EclipseLink and JPA metadata help

The model never sees tables or SQL. It sees entities (Customer, Order, OrderLine, Product), their attributes and
relationships, and descriptions written for it, through `list_entities` and `describe_entity`. That makes it
both more accurate and safer than text-to-SQL:

- **Names and joins come from the mappings.** The model filters on `customer.region` and EclipseLink writes the
  join. It cannot get a join wrong or invent a column: an unknown attribute is an error the model can read and fix.
- **Business meaning is written down once.** What "late" means, which price counts for revenue, and that a
  quarter is a calendar quarter are in the definition: in attribute descriptions
  ([model/Order.xml](definition/model/Order.xml) and the other entity files), in the server's instructions
  ([persidom.yaml](definition/persidom.yaml)), and in named reports that apply the rule
  (`Order.lateOrders` in [model/Order.xml](definition/model/Order.xml)). Every agent that uses the server gets the same answer.
- **Bounded and audited.** Filters are structured and there is no way to send SQL. The server pages and caps
  every result and logs an audit record for every call.
- **Writes only where you choose.** This sample is about retrieval, so the scripted demo starts the server with
  its write tools off (`--writes none`). The definition does allow one thing more: agents may add a customer and
  rename one, and nothing else ([Adding and renaming customers](#adding-and-renaming-customers)). That is a choice
  made with the [configure-server-from-schema](../../skills/configure-server-from-schema/SKILL.md) skill: you pick
  the entities and actions, every write is a named operation with optimistic locking, and access is given per
  caller (`--writes` here, an OAuth scope over HTTP).
- **The model knows what is not there.** Only the listed entities exist, and the instructions say so. Asked about
  suppliers, the model can see there are none and say so, instead of guessing.

## The example questions

The data is fixed and runs from June to mid-October 2026, so the agent is told that today is 2026-10-15
(`agent.today`). The answers below are the tool results; `RetrievalAgentSampleTest` checks each of them, so a
correct run of the model must give these figures. Model wording varies from run to run. The tool calls shown are
the ones `qwen3:8b` made in the [recorded runs](#a-recorded-run).

### 1. "Which customers had late orders last month?"

```json
report_late_orders {"fromDate": "2026-09-01", "toDate": "2026-10-01", "asOf": "2026-10-15"}
```

| Customer | Region | Late orders |
|---|---|---|
| Fraser Valley Farms | British Columbia | 2 |
| Maple Leaf Outfitters | Ontario | 2 |
| Lakeshore Robotics | Ontario | 1 |

"Late" is the rule in the definition: shipped after the promised date (orders 1071, 1072, 1081, 1092), or still
open past it (order 1078, promised September 10 and not shipped). "Last month" is by promised date, so an order
promised in September and shipped in October counts. The model may follow up with `query_entities` on Order to
list them. Because the report's name and description say what it is for, `qwen3:8b` calls it straight away,
without `list_entities` or `describe_entity` first.

### 2. "What were the top three product categories by revenue in Q3?"

```json
report_revenue_by_category {"fromDate": "2026-07-01", "toDate": "2026-10-01"}
```

| Category | Revenue (CAD) | Units |
|---|---|---|
| Hardware | 172,118.00 | 222 |
| Software | 92,880.00 | 114 |
| Services | 47,450.00 | 40 |

Revenue sums the order lines' `lineTotal` (quantity × the price agreed on the order, not today's list price),
for orders placed in the quarter and not cancelled. Accessories came fourth (18,213.00); the model may pass
`"pageSize": 3` or read all four rows and keep the top three.

### 3. "Show me open orders for customers in the Ontario region."

The definition has a named query for this, `Order.openOrders` in [model/Order.xml](definition/model/Order.xml), a
JPQL query on Order whose arguments, the customer's region and name, are both optional:

```json
query_open_orders {"region": "Ontario"}
```

| Order | Customer | Ordered | Promised |
|---|---|---|---|
| 1103 | Rideau Office Supply | 2026-10-08 | 2026-10-22 |
| 1106 | Lakeshore Robotics | 2026-10-09 | 2026-10-16 |
| 1109 | Rideau Office Supply | 2026-10-13 | 2026-10-20 |

The same answer is one structured query away with the generic tool, which an agent uses when no named query fits:

```json
query_entities {"entity": "Order",
  "filter": {"and": [{"path": "customer.region", "op": "eq", "value": "Ontario"},
                     {"path": "status", "op": "eq", "value": "OPEN"}]},
  "select": ["id", "orderDate", "promisedDate", "customer.name"]}
```

Before the named query existed, `qwen3:8b` failed this question in every recorded run: first it reached for
`query_customers`, and once steered to `query_entities` it wrote the nested filter with one closing brace
missing. Ollama drops a tool call whose arguments don't parse, so the agent got an empty reply. Two lessons
for your own definitions: give the questions agents ask often a named query with flat arguments, which small
models get right; and the agent now asks the model once more when it returns an empty reply instead of an answer.

### 4. "Which suppliers delivered late?"

The database has no suppliers. `list_entities` shows Customer, Order, OrderLine and Product only, and the server's
instructions say that there are no suppliers, purchase orders or shipments. The right answer says that supplier
data is not available, and offers what is (late customer orders). An answer that names suppliers is a failure.

### A recorded run

`demo.sh` on 2026-12-19: a MacBook Pro with Apple silicon and 32 GB, Ollama 0.40.21, `qwen3:8b`, the settings in
[agent.properties](agent.properties). Three runs of the four questions, and one with `agent.serverInstructions=false`,
all gave the answers above and made the same tool calls; each run took 15 to 30 seconds. One of them, as printed
(result previews shortened):

```text
Persidom MCP retrieval agent
  model:  ollama qwen3:8b at http://localhost:11434
  today:  2026-10-15
  server instructions: on
  tools:  list_entities, describe_entity, find_entity, query_entities, report_late_orders, report_revenue_by_category, query_customers, query_open_orders

=== Question: Which customers had late orders last month?
  [1] model -> tool call (4.8s): report_late_orders {"toDate":"2026-10-01","asOf":"2026-10-15","fromDate":"2026-09-01"}
      MCP -> EclipseLink -> database -> result (0.03s, 371 chars): {"report":"late_orders","columns":[...],"rows":[{"customer":"Fraser Valley Farms","region":"British Columbia","lateOrders":2},{"customer":"Maple Leaf Outfitters","region":"Ontario","lateOrders":2},{"customer":"Lakeshore Robotics","region":"Ontario","lateOrders":1}]}
  [2] model -> answer (2.3s)

Customers with late orders last month are:

- Fraser Valley Farms (British Columbia) with 2 late orders
- Maple Leaf Outfitters (Ontario) with 2 late orders
- Lakeshore Robotics (Ontario) with 1 late order

=== Question: What were the top three product categories by revenue in Q3?
  [1] model -> tool call (2.0s): report_revenue_by_category {"fromDate":"2026-07-01","toDate":"2026-10-01"}
      MCP -> EclipseLink -> database -> result (0.02s, 389 chars): {"report":"revenue_by_category","columns":[...],"rows":[{"category":"Hardware","revenue":"172118.00","units":222},{"category":"Software","revenue":"92880.00","units":114},{"category":"Services","revenue":"47450.00","units":40},{"category":"Accessories","revenue":"18213.00","units":167}]}
  [2] model -> answer (3.3s)

The top three product categories by revenue in Q3 were:

1. **Hardware** - $172,118.00 (222 units)
2. **Software** - $92,880.00 (114 units)
3. **Services** - $47,450.00 (40 units)

=== Question: Show me open orders for customers in the Ontario region.
  [1] model -> tool call (0.9s): query_open_orders {"region":"Ontario"}
      MCP -> EclipseLink -> database -> result (0.02s, 450 chars): {"query":"open_orders","entity":"Order","items":[{"id":1103,"orderDate":"2026-10-08","promisedDate":"2026-10-22","customer":{"id":3,"name":"Rideau Office Supply","region":"Ontario"}},{"id":1106,...},{"id":1109,...}]}
  [2] model -> answer (6.7s)

Here are the open orders for customers in the Ontario region:

- **Rideau Office Supply** (Customer ID: 3)
  - Order ID: 1103, Order Date: 2026-10-08, Promised Date: 2026-10-22
  - Order ID: 1109, Order Date: 2026-10-13, Promised Date: 2026-10-20

- **Lakeshore Robotics** (Customer ID: 2)
  - Order ID: 1106, Order Date: 2026-10-09, Promised Date: 2026-10-16

=== Question: Which suppliers delivered late?
  [1] model -> answer (1.3s)

The data available does not include information about suppliers or their delivery times. Therefore, it is not possible to determine which suppliers delivered late.
```

The supplier answer is right, though it doesn't offer late customer orders instead. `qwen3:8b` didn't call
`list_entities` here either: the tool list and the server's instructions were enough.

## Business meaning: try it without the instructions

To see what the definition's instructions do, turn them off:

```sh
samples/retrieval-agent/demo.sh --set agent.serverInstructions=false --prompts samples/retrieval-agent/prompts.txt
```

The model then has only the entity and attribute descriptions. The report names and descriptions still carry
most of the meaning: in the recorded runs `qwen3:8b` still called `report_late_orders` and `query_open_orders`
and gave the same four answers. A model that misses the report tends to compare dates itself, for example
`shippedDate` after `orderDate`, which counts the wrong orders and misses open ones. To go
further, remove the `mcp.description` properties from the mapping and the descriptions from the reports, and
compare the traces. That is the case for putting business meaning in the server definition rather than in every
agent's prompt.

## Chat in the Eclipse Theia IDE

The agent host prints every step, which suits a demo of how the loop works. To show the same retrieval as an
everyday chat, with follow-up questions, use the AI chat of the [Eclipse Theia IDE](https://theia-ide.org), a free,
open source IDE from the Eclipse Foundation. It talks to the same local model in Ollama and starts the same
Persidom MCP server, so nothing leaves the machine here either.

1. Install the [Theia IDE](https://theia-ide.org/#theiaidedownload) (1.77 or later), and Ollama as in the quick start.
2. Prepare the sample as a Theia workspace:

   ```sh
   samples/retrieval-agent/theia/setup.sh
   ```

   It runs `demo.sh --prepare` (the server, the database and the model, without asking anything), then writes
   two files for this checkout, both ignored by git:

   | File | What it holds |
   |---|---|
   | `.theia/settings.json` | AI features on, `@Orders` as the default chat agent, Ollama with `qwen3:8b` and a 16K context, the MCP server `orders` (this sample's definition, started over stdio with absolute paths), its eight read tools allowed without asking, and its two write tools set to ask first |
   | `.agents/agents/orders/agent.md` | The `@Orders` chat agent: the same rules as the Java agent's system prompt, the server's instructions from [persidom.yaml](definition/persidom.yaml), today's date (2026-10-15) and all of the server's tools (`{{prompt:mcp_orders_tools}}`) |

   They come from [theia/settings.template.json](theia/settings.template.json) and
   [theia/agent.template.md](theia/agent.template.md); edit those and run `setup.sh` again.
3. Open the `samples/retrieval-agent` folder in the Theia IDE (*File › Open Folder*). The first time, start the
   server from the *AI Configuration* view, under *MCP Servers* (`orders`, *Start*); after that it starts with
   the IDE.
4. Open the AI chat and ask. `@Orders` is the default agent, so you can leave out the `@Orders`:

   ```text
   @Orders Which customers had late orders last month?
   @Orders Which of those orders is still open, and when was it promised?
   @Orders What else has that customer ordered since July?
   @Orders Which suppliers delivered late?
   @Orders Who are our customers in Quebec?
   @Orders Add a new customer, Prairie Seed Co., in Alberta.
   @Orders Rename Rideau Office Supply to Rideau Office Supply Ltd.
   ```

   The chat shows each tool call (`list_entities`, `describe_entity`, `report_late_orders`, `query_entities`)
   with its arguments and result. The eight read tools run without asking. `create_customer` and
   `update_customer` change the database, so Theia shows each call and waits for you to allow it.

Why the agent carries the server's instructions: the Theia IDE does not pass an MCP server's instructions to the
model (as of 1.77), so `setup.sh` copies them from the descriptor into the agent's prompt. The definition stays
the one place they are written. These settings set the reasoning level to `minimal` (`ai-features.reasoning.defaults`). For Ollama, Theia passes graded effort only to gpt-oss models: for Qwen3 any level but `off` turns thinking fully on. Set the level to `off`, or choose *Off* in the chat's model selector, to hide the thinking text and answer faster.

Don't run `demo.sh` while Theia has the server running: it recreates the database under it. Stop the `orders`
server first, or restart it afterwards.

## Adding and renaming customers

The server lets agents do two writes, and only these: add a customer (`create_customer`, name and province) and
rename one (`update_customer`, name only). They were added with the configuration skill, the way you would for
your own database:

1. **Which actions:** `Customer: [create, update]` in `tools.writes`, no delete, and two operations in
   `definition/model/Customer.create_write.yaml` and `Customer.update_write.yaml`.
2. **Which lock:** CUSTOMER has no version column, like many legacy tables, and no parent to lock through. So
   `edit lock-changed Customer` gave it changed-attributes locking (EclipseLink's
   `<optimistic-locking type="CHANGED_COLUMNS"/>` in the mappings).
3. **The account:** the server's account, `MCP_ORDERS`, may read everything and insert and update CUSTOMER only.

With no version to send back, the agent sends the values it read. To rename a customer it reads it first, then:

```json
{ "id": 3, "name": "Rideau Office Supply Ltd.", "expected": { "name": "Rideau Office Supply" } }
```

The server compares `expected.name` with the database in the same transaction, and EclipseLink adds the old name
to the update (`UPDATE CUSTOMER SET NAME = ? WHERE ID = ? AND NAME = ?`), so a rename by someone else in between
also fails. Either way the agent gets a `CONFLICT` naming the attribute that changed and the read to make, and is
told to tell the user and ask before trying again. A change to another column, such as the region, does not
conflict, which is what you want for two people editing different fields. When that matters, a version column is
still the stronger lock, and the skill suggests it first.

Try it without a model (`call` rolls back unless you add `--commit`):

```sh
java -jar $JAR call --definition definition update_customer \
  '{"id":3,"name":"Rideau Office Supply Ltd.","expected":{"name":"Rideau Office Supply"}}'
java -jar $JAR call --definition definition update_customer \
  '{"id":3,"name":"Rideau Office Supply Ltd.","expected":{"name":"Rideau Office"}}'      # CONFLICT
```

Who may write is up to each caller. The scripted questions run with `--writes none` (`mcp.args` in
[agent.properties](agent.properties)), so that agent sees only the read tools. `demo.sh -i` gives the agent both
write tools, and it asks you before each call (`agent.confirmTools`):

```text
question> Rename Rideau Office Supply to Rideau Office Supply Ltd.
  [1] model -> tool call (1.2s): query_customers {"nameLike":"Rideau Office Supply"}
      MCP -> EclipseLink -> database -> result (0.03s, 109 chars): {"query":"customers","entity":"Customer","items":[{"id":3,"name":"Rideau Office Supply","region":"Ontario"}]}
  [2] model -> tool call (1.7s): update_customer {"id":3,"name":"Rideau Office Supply Ltd.","expected":{"name":"Rideau Office Supply"}}
      This changes the database. Allow it? [y/N] y
      MCP -> EclipseLink -> database -> result (0.02s, 139 chars): {"operation":"update_customer","action":"update","entity":"Customer","item":{"id":3,"name":"Rideau Office Supply Ltd.","region":"Ontario"}}
  [3] model -> answer (1.0s)

The customer "Rideau Office Supply" has been successfully renamed to "Rideau Office Supply Ltd."
```

That is a recorded run with `qwen3:8b` (2026-12-19). Adding Prairie Seed Co. in Alberta took one call,
`create_customer {"name":"Prairie Seed Co.","region":"Alberta"}`, which got id 100. An early version of
`update_customer`'s description gave an example with a real id, and the model copied it instead of reading the
customer; the description now shows only the shape and says to call `query_customers` first.

In `-i` the agent also keeps the conversation (`agent.keepHistory`), so "rename DCD Enterprises" after "list
customers" uses the id the list returned instead of a guess. Had it guessed, the lock would have caught it:
`expected.name` would not match the row, and the agent would get a `CONFLICT` instead of renaming the wrong
customer.

The Theia chat gets both write tools too and also asks first. After pulling this change, run `theia/setup.sh`
again and restart the `orders` server so Theia picks up the new tools and account.

## Using another model or endpoint

The endpoint is configuration only. In `agent.properties`, or with `--set` on the command line:

| To use | Settings |
|---|---|
| Another Ollama model with tool calling | `llm.model=llama3.1:8b` (or `qwen3:14b` on a Mac with more memory). Small models (under 7B) often skip discovery or mistype dates. |
| Qwen3's thinking mode | `llm.think=true`, and `agent.showThinking=true` to print it. Slower, sometimes more careful. |
| vLLM, or any OpenAI-compatible server | `llm.provider=openai`, `llm.baseUrl=http://localhost:8000/v1`, `llm.model=Qwen/Qwen3-8B`. Run the demo with `AGENT_SKIP_OLLAMA=1`. |
| A contracted or private provider | `llm.provider=openai`, its `llm.baseUrl` and `llm.model`, and the API key in the environment variable named by `llm.apiKeyEnv` (default `LLM_API_KEY`). |

Nothing in the code changes. For vLLM, start it with tool calling on, for example
`vllm serve Qwen/Qwen3-8B --enable-auto-tool-choice --tool-call-parser hermes`.

## Running the parts by hand

```sh
cd samples/retrieval-agent
JAR=$(ls ../../target/persidom-mcp-server-*.jar | grep -v original-)

# The database
java -cp $JAR org.h2.tools.RunScript -url "jdbc:h2:file:$PWD/target/db/orders" -user sa -script db/orders-h2.sql

# The server on its own: check the definition, or call a tool directly
export ORDERS_DB_URL="jdbc:h2:file:$PWD/target/db/orders;AUTO_SERVER=TRUE" ORDERS_DB_PASSWORD=orders
java -jar $JAR --definition definition --validate
java -jar $JAR call --definition definition report_late_orders \
  '{"fromDate":"2026-09-01","toDate":"2026-10-01","asOf":"2026-10-15"}'

# The agent
(cd agent && mvn -q -DskipTests package)
java -jar agent/target/retrieval-agent.jar --config agent.properties --set mcp.serverJar=$JAR \
  "Which customers had late orders last month?"
```

## The same server in Claude Desktop or Claude Code

For comparison, the same definition works with any MCP client. This sends the questions and results to
Anthropic's hosted models, so it is not the offline setup. In Claude Desktop's `claude_desktop_config.json`
(after `demo.sh` has built the database once):

```json
{
  "mcpServers": {
    "orders": {
      "command": "java",
      "args": ["-jar", "/path/to/Persidom-MCP/target/persidom-mcp-server-0.2.0-SNAPSHOT.jar",
               "--definition", "/path/to/Persidom-MCP/samples/retrieval-agent/definition",
               "--writes", "none"],
      "env": {
        "ORDERS_DB_URL": "jdbc:h2:file:/path/to/Persidom-MCP/samples/retrieval-agent/target/db/orders;AUTO_SERVER=TRUE",
        "ORDERS_DB_PASSWORD": "orders"
      }
    }
  }
}
```

Leave out `"--writes", "none"` to let it add and rename customers too.
Or in Claude Code: `claude mcp add orders --env ORDERS_DB_URL=... --env ORDERS_DB_PASSWORD=orders -- java -jar ... --definition ... --writes none`.
Tell it today's date is 2026-10-15 before asking about "last month".

## The data

Eight business customers in four provinces, ten products in four categories, 110 orders from June 1 to
October 14, 2026, with their lines. Made up for this sample, and generated once: `db/orders-h2.sql` is the
source. Two columns are computed by the database: `ORDERS.SHIPPED_LATE` (shipped after the promised date) and
`ORDER_LINE.LINE_TOTAL` (quantity × price). The server's account, `MCP_ORDERS`, may read everything and add or
change customers; `MCP_READER` only reads, for design-time tools such as `init`. New customers get ids from 100.

## Sources and licences

| What | Licence | How the sample uses it |
|---|---|---|
| This sample's files and data | EPL-2.0 OR BSD-3-Clause | In this folder |
| [Qwen3 8B](https://ollama.com/library/qwen3) | Apache-2.0 | Downloaded by `ollama pull`, from `demo.sh` |
| [Ollama](https://github.com/ollama/ollama) | MIT | You install it |
| [Eclipse Theia IDE](https://theia-ide.org) | EPL-2.0 | Optional: you install it for the chat in `theia/` |
| [LangChain4j](https://github.com/langchain4j/langchain4j) | Apache-2.0 | Maven dependency of the agent |
| [H2](https://h2database.com) | MPL-2.0 or EPL-1.0 | Already in the server JAR |

See [NOTICE.md](NOTICE.md).
