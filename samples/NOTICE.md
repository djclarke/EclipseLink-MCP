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
| sales-db, sales-db-generated, order-desk | None: the H2 database is built from this repository's own script | | |

Each sample's README also has a *Sources and licences* table, which lists what a sample only links to or
expects you to download yourself, such as the PostgreSQL JDBC driver (BSD-2-Clause).

A sample that downloads third-party material must have a `NOTICE.md` listed here, and a Dockerfile that builds it
into an image must copy that notice into the image. `SampleNoticeTest` checks both.
