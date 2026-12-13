# Chinook on H2 (tests only)

The Chinook sample runs on PostgreSQL; [its README](../README.md) is all you need to try it. This folder is for the
automated tests, which run the same sample on an H2 file so `mvn test` needs no database server.

| File | What it is |
|---|---|
| [chinook-mcp-h2.sql](chinook-mcp-h2.sql) | The H2 twin of `db/chinook-mcp-postgresql.sql`: lock versions, `added_at` and `position` on playlist entries, generated keys, two accounts ([the full list](../README.md#what-the-sample-adds-to-chinook)) |
| [history-h2.sql](history-h2.sql) | The H2 twin of `db/history-postgresql.sql`: the audit schema, history tables and change table |

## How the tests build it

`ChinookDatabase` (in `src/test/java`) downloads the same upstream `Chinook_PostgreSql.sql` that
`db/setup-postgresql.sh` uses, checks the same SHA-256, and runs it on H2 in
`MODE=PostgreSQL;DATABASE_TO_LOWER=TRUE`, so table and column names match PostgreSQL's. Two changes are made on the
way in: the `CREATE DATABASE` and `\c` lines are dropped, and dates written `'2021/1/1'` become `'2021-01-01'`. Then
it runs `chinook-mcp-h2.sql`, and `history-h2.sql` for the tests of the music store with history.

`ChinookSampleTest` runs `init` against the H2 copy and fails on any difference from the committed
`chinook-generated` folder, apart from the URL it records. With
`CHINOOK_PG_URL=jdbc:postgresql://localhost:5432/chinook` and `CHINOOK_PG_DRIVERS=target/chinook/drivers` set, it
also runs it against PostgreSQL and expects the folder exactly.

## Differences from PostgreSQL

- H2 has no column grants, so `mcp_store` may update every column of `playlist_track`, not only `position`.
- H2 has no column grants and no PL/pgSQL, so with history on `mcp_store` can update whole history tables and no
  trigger stops it changing a closed version. The server warns about this at startup.
- Everything else, including the definition, reports, queries and writes, is the same.

## Trying the sample on H2

If you have no PostgreSQL server, you can point the music store at the test copy:

```sh
mvn test -Dtest=ChinookSampleTest     # builds target/test-db/chinook
export CHINOOK_DB_URL="jdbc:h2:file:$PWD/target/test-db/chinook;MODE=PostgreSQL;DATABASE_TO_LOWER=TRUE;AUTO_SERVER=TRUE"
```

Then follow the main README's [Run it](../README.md#run-it), leaving out `--drivers`: H2 is bundled with the
runtime. To reset the data, run the test again.
