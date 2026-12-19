# Writes and optimistic locking

A server is **read-only by default**. You can let agents make specific changes, one business scenario at a time:
"ship an open order", "add a line to an open order", "update a customer's contact details". There are no generic
create, update or delete tools. Each write is a named operation you design and review, and every write is checked
with optimistic locking so no agent overwrites a change it hasn't seen.

The precise rules are in [server definition 2.7](../design/server-definition.md#27-named-write-operations-writesyaml) and
[4.9](../design/server-definition.md#49-optimistic-locking). The `samples/order-desk` definition is a complete example.

## Turning writes on

Three things must all be true before agents see a write tool:

1. **The entity is `writable`.** `edit set-kind Order writable` marks it as a table this server may change, which
   also keeps it out of any cache. See [Entity kinds](entity-kinds.md#making-an-entity-writable-takes-two-steps).
2. **The descriptor allows the action** on that entity, under `tools.writes` (below).
3. **A write file in `model/`** defines the operation, and its entity and `action` are allowed.

```yaml
tools:
  writes:
    Order: [create, update]
    OrderLine: [create]
    Customer: [create, update]
```

Actions are `create`, `update` and `delete`. An entity that allows `update` or `delete` must have an optimistic
lock, or the server won't start. A create-only entity needs none, because a new row has nothing to conflict with.

Operation files whose entity or action isn't allowed are still checked at startup, so a switched-off operation
can't quietly break. Beyond that:

- `--writes none` on the command line serves the definition read-only, whatever it allows. Use it for a deployment
  that should only read.
- A desktop bundle asks at install instead, with an *Allow changes* setting that is off by default
  ([packaging](packaging.md)).
- Over HTTP, callers also need the write scope on their token ([Remote HTTP with OAuth](remote-http-oauth.md#who-can-read-and-who-can-write)).
- The database account still decides what can change. Give a write deployment an account with only the grants its
  operations need.

## Writing an operation

Each named write is one YAML file in the `model/` folder, next to its entity's mapping file, named
`<Entity>.<label>_write.yaml`. The file name gives the entity the write starts from (its root); the label is just
for you, and the tool name is the `name` inside. `model/Order.update_write.yaml`:

```yaml
name: update_order                  # the tool name
title: Change an order's status
description: Ship or cancel an open order. Only the status changes.
action: update                      # create | update | delete
set:                                # what the caller supplies
  status: { required: true, allowed: [SHIPPED, CANCELLED] }
  shippedAt: { description: "When it shipped, ISO-8601 with its offset" }
condition:                          # the row must match, or the call fails with PRECONDITION_FAILED
  { path: status, op: eq, value: OPEN }
```

| Key | What it does |
|---|---|
| `set` | Attributes the caller passes. For a to-one relationship, the caller passes the target's key. `required`, `allowed`, `min` and `max` constrain values. On create, an attribute whose column is `NOT NULL` is required unless a `copy` fills it or it says `required: false`. On update, an attribute left out is unchanged, and `null` clears it, except for a `NOT NULL` column |
| `fixed` | Values the server sets on every call. `$today` and `$now` take the server's clock |
| `copy` | Values copied from a related row when the write is made, such as a line's price from its product, so later price changes don't touch the line |
| `items` | Create only. Child rows created in the same call, such as an order's lines. `sum` sets a parent total from them |
| `recompute` | Create only. Recomputes the lock holder's attributes, such as an order's total when a line is added |
| `condition` | A filter the row must meet, checked in the same transaction |
| `locking: none` | A last resort for a table with no lock of any kind. The tool says "last write wins" |

A `NOT NULL` column (mapped `nullable="false"`, which `init` writes) needs a value in every row, so a create's input
schema lists it under `required` without saying so in the YAML, and an update that passes `null` for it is refused
before anything is written. Write `required: false` only when the database fills the value itself, such as with a
trigger. To require a value the database allows to be empty, there are two ways. `required: true` in one
write's `set` requires it for that tool only, and existing rows may still be empty. [`edit required
<Entity>.<attr>`](building-a-definition.md#refine-it-edit) makes it required across the model, for reads and every
write, and needs every row to have a value first.

Versions can never be set by a caller, and keys can't be changed. On create, a key the database or EclipseLink
generates is left out, and any other key (a code, a composite key) is a required input. Which applies to each
entity is its key generation: see [keys on create](building-a-definition.md#keys-on-create). Good patterns:

- **One `update_<entity>`** listing every attribute agents may change, all optional, so a call changes only what
  it passes.
- **One operation per state change** with a `condition` (`ship_order` only while `OPEN`), or a status-only update
  with `allowed` values.
- **A parent with its children in one call** (`create_order` with `items: lines`), so the whole order is one
  transaction.
- **A delete takes the parent's owned rows with it.** Deleting an order deletes its lines when `Order.lines` is
  owned, and never its customer or products ([ownership](building-a-definition.md#ownership-what-a-delete-takes-with-it)).
  The lines must be writable too; a line locked through its order already is. If the collection isn't owned, the
  database refuses to delete an order that still has lines (`CONSTRAINT_VIOLATION`).
- **Rows with a place keep it.** When the parent's collection is
  [ordered](building-a-definition.md#order-collections-whose-rows-have-a-place), its rows' position attribute
  (0 for the first) can go under `set` with no other keys: on create it says where the row goes (left out, at the
  end), and on update it moves the row (`move_playlist_track` with `position: { required: true }`). A create or
  delete always keeps the positions in step, and the server renumbers the other rows in the same transaction. A
  position past the end is `INVALID_PARAMETER`, and nothing changes. Positions can't be `fixed` or copied.

Preview an operation with `call`. For write tools it's a dry run that rolls back:

```sh
java -jar persidom-mcp-server.jar call --definition samples/order-desk update_order \
  '{"id":1002,"version":1,"status":"CANCELLED"}'
```

## Choosing a lock

Every entity a write updates or deletes needs a lock. Choose the first that fits:

| Lock | When | Set with | The caller sends |
|---|---|---|---|
| **Version column** | The table has an integer version column | `init` finds common names. Otherwise `edit set-version Order version` | `version`, as read |
| **Through a parent** | A child row belongs to a parent with a version, such as an order line and its order | `edit lock-through OrderLine order` | `orderVersion`, the parent's version. Every write to a line increments its order's version |
| **Changed attributes** | No version column and no parent, such as a legacy table the DBA can't change | `edit lock-changed Customer` | `expected`: the value it read for each attribute it changes |
| `locking: none` | Nothing else is possible | In the operation file | Nothing. Last write wins |

The skill follows the same order. Changed-attributes locking only catches writers that change the same columns,
and can't be used on attributes that don't compare exactly (floating point, large objects, binary). When that
matters, add a version column.

The AdventureWorks sample's `update_address` is a worked example on PostgreSQL: `person.address` has no version
column and the sample leaves it as published. Two agents that read the same address can correct different
columns and both succeed; one that changes a column someone else changed since its read gets `CONFLICT` (scenario 6
in its [SCENARIOS.md](https://github.com/djclarke/Persidom-MCP/blob/main/samples/adventureworks/SCENARIOS.md)).
The call looks like this, with `expected` holding the value read of each attribute it sets:

```json
{"id": 621, "addressLine2": "Dock 4", "expected": {"addressLine2": null}}
```

## How a write runs

Versions travel in the JSON, so the server keeps no session between calls:

1. Every read returns each entity's version (or its parent's, for a child locked through it).
2. The agent passes that version to the write tool.
3. In one transaction, the server reads the row fresh from the database, compares versions, checks the
   `condition`, applies the change, and commits. The database update also matches on the old version, so a change
   made by another server instance, or another application, between the read and the commit is caught too.
4. The result carries the new version, in `item`, or in `locked` for a parent, so the agent can make the next
   change without reading again.

```json
{ "operation": "add_order_line", "action": "create", "entity": "OrderLine",
  "item": { "id": 1000, "quantity": 2, "price": "25.00", "order": { "id": 1002 }, "product": { "id": 1 } },
  "locked": { "entity": "Order", "id": 1002, "version": 3 } }
```

### Every call is all or nothing

One write call is one EclipseLink unit of work and one local database transaction, on one connection. Everything
the call changes is in it:

- the root row and any `items` children (`create_order` writes the order and all of its lines),
- the parent's version increment and `recompute` totals, for a child locked through its parent (`add_order_line`),
- [row history](history-and-as-of.md) rows and the [change record](audit.md#change-records), when they are on.

The rows are flushed so the database checks every constraint and version, the change record is inserted on the same
connection, and only then is the transaction committed. If anything fails on the way (a line the database refuses,
another writer's change caught when the parent is written, a history or change record insert), the whole
transaction rolls back and the call reports the error: no order without its lines, no line without its order's
version increment, no change without its history. There are no distributed (XA) transactions, so history and change
records must be in the same database as the data.

The [audit line](audit.md#audit-lines) is the exception: it records every call, refused ones included, so it is
written to stderr after the transaction ends, outside it.

## When a write conflicts

A `CONFLICT` means someone else changed the row since the agent read it. **Nothing was changed, and the agent must
not retry blindly.** The error tells it what to do, in words and with the exact call to make:

```json
{ "error": { "code": "CONFLICT",
    "message": "Order 1002 has changed since you read it (version 1, you sent 7). Nothing was changed. Do not retry straight away. First call find_entity with {...,\"refresh\":true} to get the current Order 1002 with all of its lines, then compare it with the change you meant to make and decide which case applies: (1) duplicate ... (2) conflict ... (3) still applies: retry with version 1. If you are not sure which, ask the user before retrying.",
    "details": { "entity": "Order", "id": 1002, "expectedVersion": 7, "currentVersion": 1,
                 "refresh": { "tool": "find_entity",
                              "arguments": { "entity": "Order", "id": 1002, "select": ["...", "lines"], "refresh": true } } } } }
```

The agent should:

1. **Re-read with a forced refresh.** Call the `details.refresh` tool with its arguments. It reads past any cache,
   and for a parent it includes the children (an order with all its lines), so the agent sees everything another
   writer could have changed.
2. **Compare** the current state with the change it meant to make, and decide with the user:
   - **Duplicate:** the change is already there, perhaps made by another user. Don't repeat it.
   - **Conflict:** the new state makes the change wrong or doubtful. Tell the user what is different and ask.
   - **Still applies:** retry with the new version.
3. **Never retry a logical conflict.** When the row no longer meets the operation's condition, such as adding a line
   to an order someone just shipped, the message says so and `details.conditionHolds` is `false`.

Under changed-attributes locking, `details.attributes` names the attributes that changed instead of versions
(names only: the agent reads the values with the refresh call), and "still applies" means retrying with `expected`
set to the values it has just read.

## Errors

| Code | Meaning | What to do |
|---|---|---|
| `CONFLICT` | The row changed since it was read | Re-read with `refresh`, then decide with the user (above) |
| `PRECONDITION_FAILED` | The row doesn't meet the condition, such as shipping an order that isn't open | Tell the user. Don't retry |
| `NOT_FOUND` | No row with that key, or a related key in the input doesn't exist | Check the key |
| `ALREADY_EXISTS` | A create whose key already exists | |
| `INVALID_PARAMETER` | A value outside its type, `allowed` list or bounds | Fix the value |
| `CONSTRAINT_VIOLATION` | The database refused it: not null, unique, foreign key or check | Fix the data |
| `PERMISSION_DENIED` | The database account lacks the grant, or is read-only | Ask the DBA |

## Keeping evidence

For any entity agents can change, the skill recommends turning on [row history](history-and-as-of.md) and
[change records](audit.md#change-records). Both are written in the same transaction as the change, so a change is
never committed without its record.

## Not built yet

- Sequence tables with column names other than `SEQ_NAME` and `SEQ_COUNT`, and a check that a database sequence's
  next value is above the existing keys (the check covers sequence tables only).
- Keys of the database's own UUID type (PostgreSQL `uuid`): the type contract maps character columns only, so a
  UUID key must be a character column.
- A subset form of `--writes` (`--writes Order:update`).
- Timestamp or multi-column versions. Only integer versions are supported.
