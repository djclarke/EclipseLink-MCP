# Testing a definition

`--validate` proves that a definition loads and that every tool resolves against the database. It says nothing
about what a tool returns. Definition tests do: each one calls tools as an agent would and checks the JSON that comes
back, so a model edit, a schema change in the database or a runtime upgrade that changes a result fails a test
instead of reaching an agent. The precise rules are in
[server definition section 3.7](../design/server-definition.md#37-definition-tests-tests).

Tests are plain YAML files in the definition's `tests/` folder, one test per file. Any person or agent can write them;
the format needs no particular tool.

```text
my-server/
├── persidom.yaml
├── model/
└── tests/
    ├── best-selling-rock-artists.yaml
    └── two-editors-one-playlist.yaml
```

## A test

A test has a `description` and one or more `steps`. Each step `call`s a tool with `arguments` and says what it
should `expect`:

```yaml
# tests/best-selling-rock-artists.yaml
description: Best-selling rock artists of 2024 and 2025, by copies sold
steps:
  - call: report_best_selling_artists
    arguments: { fromDate: "2024-01-01T00:00:00", toDate: "2026-01-01T00:00:00", genre: Rock, pageSize: 6 }
    expect:
      count: 6
      fields:
        rows[0].artist: U2
        rows[0].copiesSold: 49
      shape:
        rows[*]: [artistId, artist, copiesSold]
```

A step runs through the same code as an MCP call: argument checks, limits, entity kinds, write conditions and
locking all apply. A step with no `expect` must simply succeed.

## What a step can expect

| Key | Checks |
|---|---|
| `error` | The call fails with this code: `CONFLICT`, `PRECONDITION_FAILED`, `NOT_FOUND`, `INVALID_PARAMETER` and the other codes in [Reading data](reading-data.md) and [Writes](writes-and-locking.md). Without it, any error fails the step |
| `count`, `minCount`, `maxCount` | The number of items: `items` of a query, `rows` of a report, `versions` of `entity_history`, `entities` of `list_entities`, or 1 for `find_entity`'s `item` |
| `fields` | Values at paths into the result (below) |
| `shape` | The attribute names every object at a path has, and no others |

A path is attribute names joined with dots, with `[0]` for one list element or `[*]` for all of them:
`items[0].customer.name`, `rows[*].artist`, `error.details.refresh.tool`. With `[*]`, every element must pass.

A field's expected value is either a value, compared exactly, or one of these checks:

| Check | Passes when |
|---|---|
| `{ in: [OPEN, SHIPPED] }` | The value is one of the list |
| `{ matches: "INV-\\d+" }` | The value matches the regular expression, as a whole |
| `{ present: true }` | There is a value (it may be null) |
| `{ absent: true }` | There is no such attribute |
| `{ count: 2 }`, `{ minCount: 1 }`, `{ maxCount: 10 }` | The value is a list of that size |

Numbers compare by value, so `total: 2.97` matches the decimal string `"2.97"` that results carry
([Reading data](reading-data.md)). Quoting the value (`"2.97"`) works too.

## Using an earlier result

Name a step, and later steps can use its result with `${name.path}`, so a test never hard-codes a version or a key
the database generates:

```yaml
# tests/two-editors-one-playlist.yaml
description: A change made from a stale playlist version is a CONFLICT that says how to re-read
steps:
  - name: read
    call: find_entity
    arguments: { entity: Playlist, id: 18 }
  - name: colleague
    call: update_playlist
    arguments: { id: 18, version: "${read.item.version}", name: On-The-Go 1 (renamed) }
  - call: add_playlist_track
    arguments: { playlistId: 18, trackId: 1, playlistVersion: "${read.item.version}" }
    expect:
      error: CONFLICT
      fields:
        error.details.currentVersion: "${colleague.item.version}"
        error.details.refresh.tool: find_entity
```

A string that is only a reference takes the value as it is, so a number stays a number. A reference inside other text
is replaced by the value's text. References work in `arguments` and in expected values.

## Writes are rolled back

Each test runs in one database transaction that is rolled back when it ends, whether it passes or fails. Write tests
leave no rows, no [row history](history-and-as-of.md) and no [change records](audit.md#change-records), and can run
again and again. Later steps see the earlier steps' writes, so a test can create the order it then reads. A step that
fails (an expected `CONFLICT`, say) is undone on its own, and the test goes on.

## Read tests and write tests

A test that calls one of the definition's write operations is a **write test**; every other test is a **read test**.
The runner works this out from the tools each test calls, so there are no folders or tags to keep up to date. The
output and the JUnit report show which is which.

Read tests are the common case, and run on the read-only account a server normally uses:

```sh
java -jar persidom-mcp-server.jar --definition my-server --test --writes none
```

`--writes none` runs the read tests and reports every write test as skipped, naming the writes it calls, before it
reaches the database. The server offers no write tools in that run, as when it is served with `--writes none`.

Write tests need an account that may write, even though nothing is kept. Without `--writes none`, a write test whose
account may not make a change (the database answers `PERMISSION_DENIED`) is also reported as skipped, with the
reason, rather than failed. To skip a test on purpose, give it `skip: <reason>`.

Keys the database generates from a sequence or identity column are used up by rolled-back creates, as by any
rolled-back insert, so a generated id can skip numbers. Assert on keys from earlier steps (`${order.item.id}`), not
on fixed numbers.

## Run the tests

```sh
java -jar persidom-mcp-server.jar --definition my-server --test
java -jar persidom-mcp-server.jar --definition my-server --test two-editors-one-playlist
java -jar persidom-mcp-server.jar --definition my-server --test --test-report target/persidom-tests
java -jar persidom-mcp-server.jar --definition my-server --test --writes none
```

`--test` runs every test in `tests/`, or the ones named (by file name, without `.yaml`), against the database in the
descriptor. It prints pass, fail or skip for each test, with the first failed assertion and the JSON the step
returned, and exits 1 when a test fails:

```text
Running 2 tests of chinook-music-store (1 read, 1 write) from my-server/tests; each is rolled back
  PASS  read  best-selling-rock-artists (95 ms)
  FAIL  write two-editors-one-playlist (16 ms): step 3, add_playlist_track: expected error CONFLICT, but the call succeeded
        it returned:
        { ... }
2 tests: 1 passed, 1 failed, 0 skipped (0.782s)
```

`--test-report <dir>` also writes JUnit XML (`TEST-persidom-<server>.xml`), which CI systems show as test results,
with read and write tests grouped as `persidom.<server>.read` and `persidom.<server>.write`.
A definition with no `tests/` folder has nothing to run, and `--test` exits 0.

Point the tests at a test database, through the descriptor's `${env:...}` settings: rolled back or not, a test runs
real statements, and nothing can tell a production database apart. Test calls are written to the
[audit log](audit.md) like any call, with `"test": true`.

The [build file](your-repository.md#4-test-and-package-with-maven) that `repo build-file` writes runs `--test` in
`mvn verify`, after `--validate`, with the report in `target/persidom-tests/`.

## Not served, not packaged

`tests/` is left out of the [definition fingerprint](audit.md#the-definition-fingerprint) and out of every
[package](packaging.md): tests never change what agents see, and a package carries only what it serves.

## Writing good tests

Assert on what stays true as rows change: the shape of a result, keys and reference data, the presence of an error,
and counts as `minCount` rather than exact totals. Exact numbers suit a fixed test database (as in the samples), rows
the test creates itself, or entities with history read `asOf` a fixed time ([Row history](history-and-as-of.md)).

The samples have tests to copy from: [`samples/chinook/music-store/tests`](../samples/chinook/music-store/tests) (a
report, playlist writes and a `CONFLICT`, an invoice, refused writes) and
[`samples/order-desk/tests`](../samples/order-desk/tests) (an order and its lines, shipping, a stale version and a
closed order).

## Not yet

These are on the [roadmap](../design/roadmap.md#definition-tests-spec-server-definition-37):

- The design-time skill writing a test for each query, report and write you accept, and running `--test` after each
  step (T3).
- A CI template that runs the tests on every pull request (T4).
- Every sample scenario as a test (T5), and fixture data for tests (T6).
- Golden files that keep a whole result, on request.
