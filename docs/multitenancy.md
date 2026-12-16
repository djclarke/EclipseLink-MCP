# Multitenancy: data that belongs to tenants

A **multitenant** database holds the data of several customers, companies or organizations, called **tenants**, in
the same database, and each tenant must see only its own rows. A software company that runs one order system for
many client businesses is the usual example: Acme's orders and Globex's orders sit side by side, and Acme's users
must never see Globex's.

Most databases are not multitenant. If yours is not, you can skip this page: every entity is simply shared, and you
set nothing.

This page is the user guide. The precise rules are in
[server definition 2.9](../design/server-definition.md#29-multitenancy) and requirements FR-58 to FR-61. EclipseLink MCP uses
EclipseLink's own multitenancy support, so the [EclipseLink documentation](#eclipselink-documentation) at the end of
this page describes the same mappings in more depth.

## Tenant entities and shared entities

Multitenancy is set **per entity**. In a multitenant model there are two sorts of entity:

- **Tenant entities**, whose rows each belong to one tenant: customers, orders, order lines, invoices.
- **Shared entities**, whose rows every tenant sees: a product catalogue, countries, currencies, shipping methods.

An agent never sees a tenant. The server runs every call for one tenant, and EclipseLink adds that tenant to every
SQL statement on a tenant entity: queries, `find_entity`, relationship loads, named queries, named reports, inserts,
updates and deletes. A row of another tenant behaves exactly as if it did not exist: it is never returned, a
`find_entity` for its key is `NOT_FOUND`, and a write to it is `NOT_FOUND`. A row an agent creates belongs to the
call's tenant.

## How tenants are kept apart in the schema

A database keeps its tenants apart in one of a few ways. You tell the server which one, with `edit multitenant`.
Almost every database uses one way for all of its tenant tables.

### A tenant column in shared tables (single table)

All tenants share one table, and a column says which tenant owns each row:

```sql
CREATE TABLE ORDERS (
    ID          BIGINT PRIMARY KEY,
    TENANT_ID   VARCHAR(40) NOT NULL,     -- 'acme', 'globex', ...
    CUSTOMER_ID BIGINT NOT NULL REFERENCES CUSTOMER(ID),
    STATUS      VARCHAR(20) NOT NULL,
    ...
);
CREATE INDEX ORDERS_TENANT ON ORDERS (TENANT_ID);
```

| ID | TENANT_ID | CUSTOMER_ID | STATUS |
|---|---|---|---|
| 1001 | acme | 1 | SHIPPED |
| 1003 | globex | 2 | SHIPPED |
| 1006 | globex | 5 | OPEN |

```
edit multitenant Customer,Order,OrderLine single-table TENANT_ID
```

EclipseLink adds `TENANT_ID = ?` (bound to the call's tenant) to every statement, and sets the column on insert. The
tenant column is not an attribute: `edit` removes the attribute that mapped it, so it does not appear in JSON, JSON
Schema, `describe_entity`, filters or write inputs. Use a character column (`VARCHAR`), and index it, usually as the
first column of the indexes your queries use. This is EclipseLink's `SINGLE_TABLE` multitenancy.

### A table per tenant (by schema, prefix or suffix)

Each tenant has its own copy of the tables, told apart by name:

| Layout | Tables for tenant `ACME` | `edit` |
|---|---|---|
| A schema per tenant | `ACME.CUSTOMER`, `ACME.ORDERS`, `ACME.ORDER_LINE` | `edit multitenant Customer,Order,OrderLine table-per-tenant schema` |
| A table name prefix | `ACME_CUSTOMER`, `ACME_ORDERS` | `edit multitenant Customer,Order,OrderLine table-per-tenant prefix` |
| A table name suffix | `CUSTOMER_ACME`, `ORDERS_ACME` | `edit multitenant Customer,Order,OrderLine table-per-tenant suffix` |

Shared tables stay where they are (for example `PUBLIC.PRODUCT`), and tenant tables may refer to them. EclipseLink
works out each statement's table names from the tenant. Since the tenant becomes part of a table or schema name, it
must be a plain identifier: a letter, then letters, digits and `_`. This is EclipseLink's `TABLE_PER_TENANT`
multitenancy.

### A database per tenant

If each tenant has a database of its own, no mapping is needed: run one deployment per tenant database, each with its
own connection ([connections](connections-and-monitoring.md)). The model is not multitenant.

### Oracle Virtual Private Database (not built yet)

Oracle Database can also keep tenants apart with a Virtual Private Database (VPD) policy: the database itself adds the
tenant condition to every statement, so even SQL that does not come through EclipseLink sees only one tenant's rows.
EclipseLink supports it, and EclipseLink MCP can, but it has not been built yet: the first releases support only
features that work on every database. It is on the [roadmap](../design/roadmap.md#oracle-specific-features-spec-server-definition-29)
(O1) with the other Oracle-specific features. If you need it, [open an issue](https://github.com/djclarke/EclipseLink-MCP/issues) saying so; requests decide which
comes first. A model that already has a VPD mapping is refused at startup, with a message, rather than half-supported.

## What `edit multitenant` writes

`edit` writes EclipseLink's `<multitenant>` element into the entity's mapping in `model/eclipselink-orm.xml`, and
checks it against the database before saving. For a tenant column:

```xml
<entity class="Order" access="VIRTUAL">
    <multitenant type="SINGLE_TABLE">
        <tenant-discriminator-column name="TENANT_ID" context-property="eclipselink.tenant-id"/>
    </multitenant>
    <table name="ORDERS"/>
    ...
```

For a schema per tenant:

```xml
<multitenant type="TABLE_PER_TENANT">
    <tenant-table-discriminator type="SCHEMA" context-property="eclipselink.tenant-id"/>
</multitenant>
```

`eclipselink.tenant-id` is the property through which the server gives EclipseLink the call's tenant. To make an
entity shared again, run `edit multitenant Order none`.

## Where the tenant comes from

A definition with any tenant entity must say where each call's tenant comes from, in the descriptor
(`eclipselink-mcp.yaml`):

```yaml
tenancy:
  tenant: ${env:TENANT_ID}      # one tenant for the whole process
```

A local (stdio) server, such as one started by a desktop MCP client, serves **one tenant per process**: every call uses this
tenant. Each user, or each tenant's configuration, sets `TENANT_ID` before the server starts.

!!! warning "In a local server the tenant is a convenience, not a security boundary"
    Whoever starts the process chooses the tenant, so a user who can edit their MCP client's configuration can pick
    any tenant. The database account the server connects with is still what limits what can be read. A user who must
    never see another tenant's data needs a database account that cannot read it.

Reading the tenant from each caller's OAuth token (`tenancy: { claim: tenant_id }`), so that one hosted server serves
many tenants safely, is planned ([roadmap](../design/roadmap.md) K4) and not built yet. The server refuses `claim` until then.

The server refuses to start if a model has tenant entities and no `tenancy`, or sets `tenancy` with no tenant
entities. `edit` only warns, so you can make the entities multitenant first and add `tenancy` next, but it is easier
to add `tenancy` first: then `edit` checks each change against a real tenant's rows or tables.

## Rules

The server checks these when it starts, and `edit` checks them before it saves a change.

| Rule | Why | The message, and the fix |
|---|---|---|
| A shared entity may not refer to a tenant entity | A shared row would lead an agent to other tenants' rows | `Customer is shared by every tenant, but Customer.orders leads to Order, whose rows belong to one tenant`. Remove the relationship (usually a collection added with `add-inverse`), unlink it, or make the entity multitenant too |
| In a multitenant model, shared entities are read-only | One tenant's agent would change rows every tenant sees | `Product is shared by every tenant, so it cannot be writable`. Make it `reference` or `external` ([entity kinds](entity-kinds.md)) |
| A tenant entity is never `reference` | The cache is shared by every caller | `Order is multitenant, so it cannot be a reference entity`. Make it `external` or `writable` |
| An entity locked through another has the same multitenancy | Its rows change with its lock holder's | `OrderLine is locked through Order, so it must have the same multitenancy` |
| The tenant column is never an attribute | Agents never see or set a tenant | `edit multitenant` removes the attribute; a hand-written one is refused at startup |
| A table per tenant needs `tenancy.tenant` | EclipseLink maps those entities to one tenant's tables | `... use a table per tenant, so the descriptor must name the tenant` |
| The tenant's column or tables must exist | Found at startup, not on an agent's first call | `Order (table per tenant, by schema): cannot read table INITECH.ORDERS as tenant 'INITECH'` |

Tenant entities may refer to shared entities freely: an order line refers to a shared product, a customer to a shared
country.

## Worked example: an order desk with tenants

The [order desk sample](../samples/order-desk/README.md) has customers, orders, order lines and products. To make it
multitenant with a tenant column, with the product catalogue shared:

1. Add the column to the tenant tables, and fill it:

    ```sql
    ALTER TABLE CUSTOMER   ADD TENANT_ID VARCHAR(40);
    ALTER TABLE ORDERS     ADD TENANT_ID VARCHAR(40);
    ALTER TABLE ORDER_LINE ADD TENANT_ID VARCHAR(40);
    -- set each row's tenant, then make the columns NOT NULL
    ```

2. Add `tenancy` to `eclipselink-mcp.yaml`:

    ```yaml
    tenancy:
      tenant: ${env:TENANT_ID}
    ```

3. Mark the tenant entities, in one edit, with `TENANT_ID` set for the check:

    ```
    export TENANT_ID=acme
    java -jar eclipselink-mcp-server.jar edit --definition samples/order-desk \
        multitenant Customer,Order,OrderLine single-table TENANT_ID
    ```

    `Product` stays shared, and is `external` (read-only), as a shared entity in a multitenant model must be.

4. Start one server per tenant, each with its own `TENANT_ID`. Acme's agent lists only Acme's customers and orders,
   sees the whole product catalogue, and gets `NOT_FOUND` for a Globex order id. An order it creates gets
   `TENANT_ID = 'acme'`.

The tests in `MultitenancyTest` run exactly this, and the same with a schema per tenant, and check that one tenant
never sees, finds, reports on or writes another tenant's rows.

## Not supported yet

- **The tenant from each caller's token** (`tenancy.claim`), for hosted HTTP servers ([roadmap](../design/roadmap.md) K4).
- **Row history on tenant entities** ([history](history-and-as-of.md)): `edit` and startup refuse the combination.
- **A tenant column that is part of the primary key or of a relationship's join columns.**
- **Integer tenant columns:** the tenant is passed as a string.
- **Oracle VPD** (roadmap O1, on request).

## EclipseLink documentation

EclipseLink MCP writes the same mappings that EclipseLink documents for Java applications; the annotations there
(`@Multitenant`, `@TenantDiscriminatorColumn`, `@TenantTableDiscriminator`) are the `<multitenant>`,
`<tenant-discriminator-column>` and `<tenant-table-discriminator>` elements above.

- [About tenant isolation](https://eclipse.dev/eclipselink/documentation/3.0/concepts/data_access008.htm), in
  *Understanding EclipseLink*: the concepts.
- [Tenant isolation using EclipseLink](https://eclipse.dev/eclipselink/documentation/3.0/solutions/multitenancy.htm),
  in the *Solutions Guide*: the chapter, with
  [single-table multitenancy](https://eclipse.dev/eclipselink/documentation/3.0/solutions/multitenancy002.htm) and
  [table-per-tenant multitenancy](https://eclipse.dev/eclipselink/documentation/3.0/solutions/multitenancy003.htm).
- The [EclipseLink 4.0 Solutions Guide](https://eclipse.dev/eclipselink/documentation/4.0/solutions/solutions.html)
  and the [JPA Extensions Reference (PDF)](https://www.eclipse.org/eclipselink/documentation/4.0/jpa/extensions/jpa-extensions.pdf),
  which describe `@Multitenant` and its options.
