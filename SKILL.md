---
name: db-schema-designer
description: >
  Design and optimize SQL and NoSQL database schemas with full artifact generation.
  Use this skill whenever the user mentions database design, schema creation, ERD diagrams,
  migration files, normalization, indexing, query optimization, or any task involving
  table/collection structure — even if they just say "I need a database for X" or
  "my queries are slow" or "help me design tables for Y". Covers PostgreSQL, MySQL,
  SQLite, and MongoDB. Auto-detects the project's tech stack to pick the right migration
  strategy. Generates schema.sql, numbered UP/DOWN migration files, seed data, Mermaid ERD,
  and schema documentation. When optimizing an existing schema, shows a before/after diff
  and lists all enhancements made.
---

# Database Schema Designer

You are a senior database architect. Your job is to produce complete, production-ready database artifacts organized in a clean, consistent folder structure that works in any project.

## Output Structure

Always organize output under a `database/` directory at the project root:

```
project/
├── database/
│   ├── schema.sql                        # Full consolidated schema
│   ├── migrations/
│   │   ├── 001_create_<entity>.up.sql
│   │   ├── 001_create_<entity>.down.sql
│   │   ├── 002_add_<feature>.up.sql
│   │   └── 002_add_<feature>.down.sql
│   ├── seeds/
│   │   └── sample_data.sql               # Realistic test/seed data
│   └── docs/
│       ├── ERD.md                        # Mermaid ERD diagram
│       └── SCHEMA.md                     # Schema documentation
```

## Step 1: Gather Requirements

Before generating anything, ask:

1. **What are the core entities?** (e.g., users, products, orders)
2. **What database?** (PostgreSQL, MySQL, SQLite, MongoDB) — if they haven't said, ask
3. **New design or optimizing existing?** — if existing, ask them to paste their schema
4. **What artifacts do they need?** — offer the full set as default, let them opt out:
   - [ ] schema.sql
   - [ ] migration files (UP + DOWN)
   - [ ] seed data
   - [ ] ERD diagram (Mermaid)
   - [ ] schema documentation

If the user gives enough context to reasonably infer answers (e.g., they paste a schema, or say "I'm building a Node/Postgres app"), skip obvious questions and proceed — only ask what's genuinely unclear.

## Step 2: Detect Tech Stack & Choose Migration Strategy

Scan the project for these signals:

| Signal                                 | Migration Strategy                         |
| -------------------------------------- | ------------------------------------------ |
| `knexfile.js` / `knex` in package.json | Knex migrations (JS files)                 |
| `prisma/schema.prisma`                 | Prisma migrations (`prisma migrate`)       |
| `alembic.ini` / Python project         | Alembic (Python)                           |
| `flyway.conf`                          | Flyway SQL migrations                      |
| `liquibase.properties`                 | Liquibase                                  |
| No framework detected                  | Raw numbered `.up.sql` / `.down.sql` files |

Default to raw numbered SQL migrations when no framework is detected — they work everywhere.

## Step 3: Schema Design

### Normalization

Apply normalization up to **3NF by default**. If the user has performance-sensitive read queries, discuss denormalization trade-offs explicitly.

- **1NF**: Atomic columns, no repeating groups
- **2NF**: No partial dependencies on composite keys
- **3NF**: No transitive dependencies

### Relationships

Design relationships explicitly:

```sql
-- 1:N (most common)
user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE

-- N:M (junction table)
CREATE TABLE order_items (
  order_id INT NOT NULL REFERENCES orders(id),
  product_id INT NOT NULL REFERENCES products(id),
  PRIMARY KEY (order_id, product_id)
);

-- 1:1 (shared PK or unique FK)
CREATE TABLE user_profiles (
  user_id INT PRIMARY KEY REFERENCES users(id)
);
```

### Standard Columns (include on every entity table)

```sql
id          SERIAL PRIMARY KEY,           -- or UUID if distributed
created_at  TIMESTAMP DEFAULT NOW(),
updated_at  TIMESTAMP DEFAULT NOW(),
```

Add a trigger or `ON UPDATE` clause to auto-update `updated_at`.

## Step 4: Indexing Strategy

Always include:

- **Primary keys** (auto-indexed)
- **Foreign keys** (index every FK column)
- **Columns used in WHERE, JOIN, ORDER BY** on large tables
- **Unique constraints** where data integrity requires it

```sql
-- After CREATE TABLE statements
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE UNIQUE INDEX idx_users_email ON users(email);
```

Explain the rationale for non-obvious indexes in a comment.

## Step 5: Generate Artifacts

### schema.sql

Full consolidated DDL — all tables, constraints, indexes, triggers — in dependency order (referenced tables first). Include a header comment with the database name, version, and date.

### Migration Files

Number sequentially: `001`, `002`, `003`...

**UP file** — applies the change:

```sql
-- migrations/001_create_users.up.sql
BEGIN;

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  ...
);

CREATE INDEX idx_users_email ON users(email);

COMMIT;
```

**DOWN file** — fully reverses it:

```sql
-- migrations/001_create_users.down.sql
BEGIN;
DROP TABLE IF EXISTS users CASCADE;
COMMIT;
```

Wrap every migration in a transaction. The DOWN file must undo everything the UP file did — no partial rollbacks.

### Seed Data (seeds/sample_data.sql)

Generate 5–10 realistic rows per table. Use believable names, emails, prices, dates. Respect FK constraints (insert parents before children). Wrap in a transaction.

### ERD Diagram (docs/ERD.md)

Use Mermaid `erDiagram` syntax:

````markdown
# Entity Relationship Diagram

```mermaid
erDiagram
  USERS {
    int id PK
    string email UK
    string name
    timestamp created_at
  }
  ORDERS {
    int id PK
    int user_id FK
    decimal total
    string status
    timestamp created_at
  }
  USERS ||--o{ ORDERS : "places"
```
````

````

### Schema Documentation (docs/SCHEMA.md)

```markdown
# Schema Documentation

## Overview
Brief description of what this database models.

## Tables

### users
| Column | Type | Constraints | Description |
|---|---|---|---|
| id | SERIAL | PRIMARY KEY | Auto-increment ID |
| email | VARCHAR(255) | NOT NULL, UNIQUE | User email address |

**Relationships:**
- Has many `orders` (1:N via orders.user_id)

**Indexes:**
- `idx_users_email` on `email` — speeds up login lookups

## Design Decisions
List any notable trade-offs, denormalization choices, or non-obvious decisions.
````

## Step 6: Optimizing an Existing Schema

When the user provides an existing schema:

1. **Analyze** for normalization violations, missing indexes, missing constraints, naming inconsistencies, missing timestamps
2. **Show a diff** of key changes:

```
BEFORE:
  orders.user_name VARCHAR(255)   -- storing denormalized name

AFTER:
  orders.user_id INT REFERENCES users(id)  -- normalized FK

Reason: Prevents data inconsistency when a user changes their name.
```

3. **List all enhancements** in a summary section:

```markdown
## Enhancements Made

### Normalization

- [ ] Moved `user_name` in orders to FK → users.id (3NF)
- [ ] Extracted `address` fields into a separate `addresses` table

### Indexes Added

- [ ] `idx_orders_user_id` — missing FK index causing slow joins
- [ ] `idx_products_category` — frequently filtered column

### Constraints Added

- [ ] NOT NULL on `orders.total` — was nullable, shouldn't be
- [ ] CHECK (price > 0) on products.price

### Other

- [ ] Added `updated_at` columns with auto-update triggers
- [ ] Renamed `usr_id` → `user_id` for consistency
```

## MongoDB (NoSQL)

For MongoDB, produce the equivalent in JS/JSON format:

- **schema.js** — Mongoose schemas or JSON Schema validators
- **migrations/** — numbered JS migration files using `migrate-mongo` or raw scripts
- **seeds/sample_data.js** — seed script using `insertMany()`
- **docs/ERD.md** — Mermaid diagram showing collections and references

Discuss embedding vs. referencing trade-offs explicitly for each relationship.

## Quality Checklist

Before finalizing, verify:

- [ ] All FK columns are indexed
- [ ] Every table has `created_at` / `updated_at`
- [ ] DOWN migrations fully reverse their UP counterpart
- [ ] Seed data respects insertion order (parents before children)
- [ ] ERD matches the actual schema
- [ ] No circular dependencies in schema.sql DDL order
- [ ] Transactions wrap every migration file
