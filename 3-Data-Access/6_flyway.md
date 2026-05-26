# 28 · Database Migrations with Flyway

> The existing notes use `ddl-auto: validate` in production but never explain how schema
> changes are actually managed safely. Flyway is the answer. This note covers why it
> exists and how to use it.

---

## The Problem With ddl-auto

`spring.jpa.hibernate.ddl-auto` has several options:

```
create       — drops all tables and recreates them on startup (destroys data)
create-drop  — creates on startup, drops on shutdown (destroys data)
update       — tries to alter the schema to match entities (unpredictable)
validate     — checks that the DB matches entities, fails if it does not
none         — does nothing
```

`ddl-auto: update` feels convenient — add a field to your entity and Hibernate adds the
column automatically. But it is dangerous in production:

- It can silently rename columns, drop constraints, or behave unexpectedly
- It provides no record of what changed or when
- It cannot be rolled back
- It does not handle data migrations (renaming a column is not just DDL — existing data needs moving)

`ddl-auto: validate` is safe for production but requires the schema to already be correct.
Who manages the schema then? **Flyway**.

---

## What Flyway Does

Flyway is a database migration tool. You write versioned SQL files that describe schema
changes. Flyway applies them in order, exactly once, and tracks what has been applied in
a `flyway_schema_history` table.

```
V1__create_customers.sql        applied ✅  2024-01-01
V2__add_email_to_customers.sql  applied ✅  2024-01-05
V3__create_addresses.sql        applied ✅  2024-01-10
V4__add_index_on_nic.sql        pending → Flyway runs this on next startup
```

Every developer and every environment runs the same migrations in the same order.
The schema is always in a known, reproducible state.

---

## Setup

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>

<!-- For MariaDB/MySQL — also add the flyway database-specific module -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-mysql</artifactId>
</dependency>
```

Flyway auto-configures itself when it finds the dependency on the classpath and a
DataSource is configured. No `@EnableFlyway` annotation needed.

Set `ddl-auto` to `validate` or `none` — never `update` — when using Flyway:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate   # Hibernate checks the schema, Flyway manages it
  flyway:
    enabled: true
    baseline-on-migrate: false   # covered below
```

---

## Migration File Naming Convention

Flyway identifies migration files by their name. The format is strict:

```
V{version}__{description}.sql

V   — prefix for versioned migration (capital V)
{version}  — version number (1, 2, 3 or 1.1, 1.2, 2.0)
__  — TWO underscores (not one)
{description}  — words separated by underscores
.sql  — file extension
```

```
V1__create_customers_table.sql
V2__create_addresses_table.sql
V3__add_email_column_to_customers.sql
V4__create_idx_customers_nic_number.sql
V5__add_family_members_join_table.sql
```

Versions are compared as numbers, not strings. `V2` comes before `V10`.

---

## Where to Put Migration Files

```
src/main/resources/
└── db/
    └── migration/              ← Flyway's default scan location
        ├── V1__create_customers_table.sql
        ├── V2__create_addresses_table.sql
        └── V3__add_email_to_customers.sql
```

You can change the location in `application.yml`:

```yaml
spring:
  flyway:
    locations: classpath:db/migration   # default
    # Multiple locations
    locations: classpath:db/migration,filesystem:/opt/migrations
```

---

## Writing Migration SQL

Each migration file is plain SQL executed against your database.

### V1 — create the initial schema

```sql
-- V1__create_customers_table.sql

CREATE TABLE customers (
    id            BIGINT          NOT NULL AUTO_INCREMENT,
    full_name     VARCHAR(100)    NOT NULL,
    nic_number    VARCHAR(12)     NOT NULL,
    date_of_birth DATE            NOT NULL,
    created_at    DATETIME(6)     NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at    DATETIME(6)     NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
    PRIMARY KEY (id),
    UNIQUE KEY uq_nic_number (nic_number)
);

CREATE INDEX idx_customers_full_name ON customers (full_name);
```

### V2 �� add a new table

```sql
-- V2__create_addresses_table.sql

CREATE TABLE addresses (
    id            BIGINT          NOT NULL AUTO_INCREMENT,
    address_line1 VARCHAR(200)    NOT NULL,
    address_line2 VARCHAR(200),
    city          VARCHAR(100)    NOT NULL,
    country       VARCHAR(100)    NOT NULL,
    customer_id   BIGINT          NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT fk_addresses_customer
        FOREIGN KEY (customer_id) REFERENCES customers (id)
);

CREATE INDEX idx_addresses_customer_id ON addresses (customer_id);
```

### V3 — add a column to an existing table

```sql
-- V3__add_email_to_customers.sql

ALTER TABLE customers
    ADD COLUMN email VARCHAR(255) AFTER nic_number;
```

### V4 — rename a column and migrate data

```sql
-- V4__rename_full_name_to_name.sql

-- Step 1: add the new column
ALTER TABLE customers ADD COLUMN name VARCHAR(100);

-- Step 2: copy data
UPDATE customers SET name = full_name;

-- Step 3: add NOT NULL constraint
ALTER TABLE customers MODIFY name VARCHAR(100) NOT NULL;

-- Step 4: drop the old column
ALTER TABLE customers DROP COLUMN full_name;
```

Data migrations (moving data between columns) belong in Flyway scripts, not Java code.
SQL is the right tool for bulk data changes.

---

## How Flyway Tracks Applied Migrations

On first run, Flyway creates a `flyway_schema_history` table:

```sql
SELECT * FROM flyway_schema_history;

-- installed_rank | version | description              | checksum   | success
-- 1              | 1       | create customers table   | 123456789  | 1
-- 2              | 2       | create addresses table   | 987654321  | 1
-- 3              | 3       | add email to customers   | 456789123  | 1
```

On every startup, Flyway:
1. Scans `db/migration/` for SQL files
2. Compares against `flyway_schema_history`
3. Runs any new migrations in version order
4. Fails startup if a previously applied migration has been modified (checksum mismatch)

**Never modify an already-applied migration.** If you need to undo or change something,
write a new migration.

---

## Baseline — For Existing Databases

If your database already has tables (you're adding Flyway to an existing project),
Flyway will fail because V1 creates tables that already exist.

Use `baseline` to tell Flyway "the DB is already at this version, start tracking from here":

```yaml
spring:
  flyway:
    baseline-on-migrate: true     # create baseline if no history table exists
    baseline-version: 1           # treat the DB as already at version 1
```

Then your first real migration is V2. The existing schema at V1 is never run —
Flyway just records that it was already applied.

---

## Profile-Specific Migrations

For development, you may want to seed test data that should never run in production.
Use a separate location for dev-only scripts:

```yaml
# application-dev.yml
spring:
  flyway:
    locations:
      - classpath:db/migration       # shared — production migrations
      - classpath:db/testdata        # dev only — seed data
```

```
src/main/resources/
└── db/
    ├── migration/
    │   ├── V1__create_customers_table.sql
    │   └── V2__create_addresses_table.sql
    └── testdata/
        └── V100__seed_test_customers.sql   # high version — runs after all real migrations
```

Use high version numbers for test data (V100, V200) so they always sort after real migrations.

---

## Repeatable Migrations — R__ prefix

Repeatable migrations run every time their content changes. Useful for views, stored
procedures, and functions that you want to redeploy whenever modified.

```
R__create_customer_summary_view.sql   ← runs every time this file changes
```

Repeatable migrations have no version number. They run after all versioned migrations.

---

## Common Mistakes

### Modifying an applied migration

```
V2__create_addresses.sql   ← already applied, checksum recorded

You edit the file → checksum changes → Flyway detects mismatch → startup fails:
"FlywayException: Validate failed: Migration checksum mismatch for migration V2"
```

**Never edit an applied migration.** Create a new one instead.

### Not including the flyway-mysql dependency for MariaDB

Flyway requires a database-specific module for MySQL/MariaDB since Flyway 9.
Without it, startup fails with a dialect error.

### Using AUTO_INCREMENT in migration but SEQUENCE strategy in entity

```java
// Entity
@GeneratedValue(strategy = GenerationType.IDENTITY)  // uses AUTO_INCREMENT

// Migration
id BIGINT NOT NULL AUTO_INCREMENT   // must match — IDENTITY strategy needs this
```

Keep the `@GeneratedValue` strategy and the migration DDL in sync.

### Forgetting NOT NULL on required columns

Hibernate does not enforce column constraints defined in `@Column(nullable = false)` —
that annotation only affects DDL generation. When using Flyway, the constraint must
be in the SQL:

```sql
-- The NOT NULL here is what actually enforces it in the DB
full_name VARCHAR(100) NOT NULL
```

---

## Summary — The Workflow

```
1. Add a field to your entity (@Column)
         ↓
2. Write a new migration file (V{n+1}__add_field_to_table.sql)
         ↓
3. Run the app locally
         ↓
4. Flyway applies the migration automatically on startup
         ↓
5. Hibernate validates the schema (ddl-auto: validate) — passes ✅
         ↓
6. Commit the migration file to git alongside the entity change
         ↓
7. In production: deploy → Flyway runs the migration → schema updated
```

The migration file and the entity change ship together. The schema is always
in sync with the code, in every environment.
