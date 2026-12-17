# Notices: event agent sample

The sample's own files are made available under the Eclipse Public License 2.0 or the BSD 3-Clause License,
EPL-2.0 OR BSD-3-Clause. Its order data is made up and comes from `db/orders-postgresql.sql` in this folder (the
retrieval agent sample's data, moved to PostgreSQL).

None of the material below is committed to this repository. `demo.sh` downloads the model through Ollama and the
PostgreSQL driver through Maven, and Maven downloads the agent's libraries, when you run the sample.

| Material | How it is fetched | Licence | Source |
|---|---|---|---|
| Qwen3 8B model weights (`qwen3:8b`), by the Qwen team, Alibaba Cloud | `ollama pull qwen3:8b`, run by `demo.sh` if the model is missing | Apache-2.0 | [ollama.com/library/qwen3](https://ollama.com/library/qwen3), [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) |
| Ollama | You install it (`brew install ollama`); the sample only calls it | MIT | [github.com/ollama/ollama](https://github.com/ollama/ollama) |
| PostgreSQL | You install it (`brew install postgresql@17`); the sample only connects to it | PostgreSQL License | [postgresql.org](https://www.postgresql.org) |
| PostgreSQL JDBC driver (pgjdbc) 42.7.4 | Maven (`dependency:copy`), run by `demo.sh` into `target/drivers/`; not bundled | BSD-2-Clause | [jdbc.postgresql.org](https://jdbc.postgresql.org) |
| LangChain4j 1.25.0 (`langchain4j-mcp`, `langchain4j-ollama`, `langchain4j-open-ai`) and their dependencies | Maven, when `demo.sh` builds the agent; bundled into `agent/target/event-agent.jar` | Apache-2.0 (LangChain4j) | [github.com/langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) |
| SLF4J Simple 2.0.17 | Maven, bundled into the agent JAR | MIT | [slf4j.org](https://www.slf4j.org) |
| JUnit 6.0.3 | Maven, for the agent's tests only; not bundled | EPL-2.0 | [junit.org](https://junit.org) |

If you point the agent at another model (`llm.model`) or endpoint, that model's own licence applies.
