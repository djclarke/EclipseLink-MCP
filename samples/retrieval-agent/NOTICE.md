# Third-party material used by the retrieval agent sample

This sample's own files (scripts, definition, agent source, data) are under the repository's licence,
EPL-2.0 OR BSD-3-Clause. Its order data is made up and comes from `db/orders-h2.sql` in this folder.

None of the material below is committed to this repository. `demo.sh` downloads the model through Ollama, and
Maven downloads the agent's libraries, when you run the sample.

| Material | How it is fetched | Licence | Source |
|---|---|---|---|
| Qwen3 8B model weights (`qwen3:8b`), by the Qwen team, Alibaba Cloud | `ollama pull qwen3:8b`, run by `demo.sh` if the model is missing | Apache-2.0 | [ollama.com/library/qwen3](https://ollama.com/library/qwen3), [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) |
| Ollama | You install it (`brew install ollama`); the sample only calls it | MIT | [github.com/ollama/ollama](https://github.com/ollama/ollama) |
| Eclipse Theia IDE (optional, for the chat in `theia/`) | You install it; `theia/setup.sh` only writes its workspace settings | EPL-2.0 | [theia-ide.org](https://theia-ide.org) |
| LangChain4j 1.25.0 (`langchain4j-mcp`, `langchain4j-ollama`, `langchain4j-open-ai`) and their dependencies | Maven, when `demo.sh` builds the agent; bundled into `agent/target/retrieval-agent.jar` | Apache-2.0 (LangChain4j) | [github.com/langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) |
| SLF4J Simple 2.0.17 | Maven, bundled into the agent JAR | MIT | [slf4j.org](https://www.slf4j.org) |

If you point the agent at another model (`llm.model`) or endpoint, that model's own licence applies.
