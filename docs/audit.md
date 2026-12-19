# Audit log and change records

Every server keeps two kinds of evidence of what agents did:

| Record | What it holds | Where it goes | On by default |
|---|---|---|---|
| **Audit line** | One JSON line per tool call, reads included: who, which tool, outcome, timing, and arguments with values masked | stderr | Yes |
| **Change record** | One row per successful write: who, which tool, which row, versions, and the attributes changed | A table in the same database, in the write's transaction | No |

Together with [row history](history-and-as-of.md), these let an auditor answer who changed what, when, through which
tool, and what it was before. The precise rules are in [server definition 5.5](../design/server-definition.md#55-health-logging-and-monitoring)
and [2.10](../design/server-definition.md#210-change-history-and-change-records).

## Audit lines

```json
{"time":"2026-12-11T15:01:50.969Z","event":"tool_call","requestId":"1a1c2668-132f-4d30-88f1-b383dc49bcdf",
 "caller":"analyst","client":"mcp-demo","tool":"report_sales_by_region","kind":"read","outcome":"ok",
 "ms":57,"rows":3,"arguments":{"fromDate":"***","toDate":"***"},
 "definition":"sha256:c8a153f2b33365264ef10b27686167d332f96899bed63246edeb001eb871a7b0"}
```

(Shown on several lines here. Each record is one line.)

| Field | Meaning |
|---|---|
| `requestId` | From the transport, or assigned. Slow-query log lines carry the same id |
| `caller` | The token's subject over HTTP, or `audit.caller` on stdio (default: the OS user) |
| `client`, `tenant` | The token's client id, when known |
| `tool`, `kind` | The tool, and `read`, `create`, `update` or `delete` |
| `outcome` | `ok`, or the error code (`CONFLICT`, `BUSY`, ...) |
| `ms`, `waitMs` | Time taken, and time spent waiting for a database connection (only when there was a wait) |
| `rows` | Items or report rows returned, or 1 for a single item or a write |
| `arguments` | The call's arguments, with values masked (below) |
| `test` | `true` for a call made by a [definition test](testing-a-definition.md), which was rolled back |
| `change` | For a successful write: action, entity, key, versions before and after, and attribute names |
| `definition` | The definition's fingerprint |

Failed calls and calls to unknown tools are logged too. Requests the server refuses before any tool runs (a missing or
invalid token, or a missing scope, over HTTP) are not audit lines yet; they go to the server log. The token itself is never logged. To turn audit lines off,
set `logging.audit: false` in the descriptor.

Lines go to stderr, because stdout carries MCP messages on stdio. A container platform, or the MCP client's own log,
collects them. Other sinks are an [open question](../design/open-questions.md#q12-audit-sink).

## What an audit line may show

By default, every argument value is masked as `"***"`. Entity names, attribute paths, filter operators, `select`,
`orderBy`, page sizes and lock versions are kept, so the line shows what was asked without the data used to ask it.
Generated SQL is never logged, because it would carry the same values.

Values that may be shown:

- keys, and to-one relationships (whose value is the related row's key);
- attributes you mark `values`.

Report and query parameters and paging cursors are always masked. Mark attributes with `edit audit`:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/sales audit Order.status values
java -jar persidom-mcp-server.jar edit --definition defs/sales audit Customer.email confidential
java -jar persidom-mcp-server.jar edit --definition defs/sales audit Order.status none
```

| Mark | Audit lines | Change records |
|---|---|---|
| `values` | Show the value | Keep the old and new value |
| none (default) | Mask it, unless it's a key | Name the attribute only |
| `confidential` | Always mask it, even as a key | Name the attribute only, never a value |

Mark `values` on attributes whose values help an audit and aren't sensitive, such as a status or a quantity. Mark
`confidential` on personal or secret data, such as email addresses, phone numbers or salaries.

## Change records

Change records are the database's own list of every change agents made. Turn them on by naming a table in the
descriptor:

```yaml
audit:
  changes: audit.mcp_change       # table for change records, in the same database
  caller: ${env:USER}             # who a stdio call is recorded as. HTTP uses the token's subject
```

The server checks at startup that the table exists and can be read. If it doesn't, startup fails and prints the
`CREATE TABLE` and `GRANT` statements for the DBA, in H2 or PostgreSQL syntax.

| Column | Value |
|---|---|
| `id` | Increasing, so an exporter can resume from the last one it copied |
| `changed_at` | The server's clock at the write |
| `request_id`, `caller`, `tenant` | From the call. `request_id` matches the audit line |
| `tool`, `action`, `entity`, `entity_key` | `ship_order`, `update`, `Order`, and the key as JSON |
| `version_before`, `version_after` | The lock holder's versions. Null under changed-attributes locking |
| `attributes` | Names of the attributes changed, sorted, comma separated |
| `attribute_values` | Old and new values, only for attributes marked `values`: `{"status":{"old":"OPEN","new":"SHIPPED"}}` |
| `definition` | The definition's fingerprint |

- **Same transaction.** The record is written on the write's own connection, so a change is never committed
  without its record, and a failed or dry-run write leaves none.
- **Same database.** The table can be in another schema, but not another database. Distributed (XA) transactions
  are not supported. To keep evidence elsewhere, copy rows out after commit: the table is only ever inserted into,
  with an increasing `id`.
- **Names, not values.** Values are in the row history, where database grants protect them. To see what changed,
  an auditor joins a change record to its history rows by entity, key and version. The
  [Chinook sample](../samples/chinook/README.md#what-you-get) has the query.
- **Protect it.** Give the server's account only `SELECT` and `INSERT` on the table, never `DELETE`. Startup warns
  when it could alter the trail.

## The definition fingerprint

Every audit line and change record carries `definition`: `sha256:` and a hash of every file in the definition
folder (leaving out `drivers/`, [`tests/`](testing-a-definition.md), hidden files and JARs). It ties each call to the exact model, tools and write
operations that served it, so an auditor can check out that version of the definition from git.

## Compliance

For how these records map to SOC 2 and other standards, see the compliance overview on the
[project wiki](https://github.com/djclarke/Persidom-MCP/wiki).
