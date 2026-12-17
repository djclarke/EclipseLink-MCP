# Third-party notices for the samples

The repository's [NOTICE.md](../NOTICE.md) covers what EclipseLink MCP distributes: the source and the runtime JAR.
This file covers the samples. Their own files (scripts, definitions, tests) are under the repository's licence,
EPL-2.0 OR BSD-3-Clause. None of the third-party material below is committed to this repository: each sample's
scripts download it, pinned and checked by SHA-256, when you build its database. Where a sample builds it into a
Docker image, the image carries the sample's notice.

| Sample | Third-party material | Licence | Notices |
|---|---|---|---|
| [adventureworks](adventureworks) | Microsoft's AdventureWorks OLTP data; Lorin Thwaits' AdventureWorks for Postgres port; the `postgres:17` base image | MIT; MIT; PostgreSQL License | [adventureworks/db/NOTICE.md](adventureworks/db/NOTICE.md), also in the image at `/usr/share/doc/adventureworks/NOTICE.md` |
| [chinook](chinook) | Luis Rocha's Chinook database 1.4.5 | MIT | [chinook/db/NOTICE.md](chinook/db/NOTICE.md) |
| [retrieval-agent](retrieval-agent) | The Qwen3 8B model, pulled through Ollama by `demo.sh`; LangChain4j and its dependencies, fetched by Maven into the agent's JAR | Apache-2.0; Apache-2.0 and others | [retrieval-agent/NOTICE.md](retrieval-agent/NOTICE.md) |
| [event-agent](event-agent) | The Qwen3 8B model, pulled through Ollama by `demo.sh`; the PostgreSQL JDBC driver, fetched by Maven into `target/drivers/`; LangChain4j and its dependencies, fetched by Maven into the agent's JAR | Apache-2.0; BSD-2-Clause; Apache-2.0 and others | [event-agent/NOTICE.md](event-agent/NOTICE.md) |
| sales-db, sales-db-generated, order-desk | None: the H2 database is built from this repository's own script | | |

Samples built on these databases do commit material derived from them, such as table and column names in
generated definitions and models, and data values quoted in documentation, named reports and tests. Each sample's
notice says what that material is, and its licence text covers it.

Each sample's README also has a *Sources and licences* table, which lists what a sample only links to or
expects you to download yourself, such as the PostgreSQL JDBC driver (BSD-2-Clause).

A sample that downloads third-party material must have a `NOTICE.md` listed here, and a Dockerfile that builds it
into an image must copy that notice into the image. `SampleNoticeTest` checks both.
