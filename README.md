# db-schema-designer

A Claude Code skill that acts as a senior database architect — designing and optimizing SQL and NoSQL database schemas with full artifact generation.

## What It Does

Invoke this skill whenever you need to:

- Design a new database schema from scratch
- Optimize or normalize an existing schema
- Generate migration files (UP + DOWN)
- Create ERD diagrams (Mermaid)
- Generate seed/test data
- Write schema documentation

Covers **PostgreSQL**, **MySQL**, **SQLite**, and **MongoDB**.

## Triggers

This skill loads automatically when you mention things like:

- "I need a database for X"
- "Help me design tables for Y"
- "My queries are slow"
- "Create a schema for..."
- "Generate migration files"
- "Design an ERD for..."

## Generated Artifacts

All output is organized under a `database/` directory:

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

## Key Features

### Auto-detects Migration Strategy

| Signal | Strategy Used |
|--------|---------------|
| `knexfile.js` / `knex` in package.json | Knex JS migrations |
| `prisma/schema.prisma` | Prisma migrations |
| `alembic.ini` / Python project | Alembic |
| `flyway.conf` | Flyway SQL migrations |
| `liquibase.properties` | Liquibase |
| No framework detected | Raw numbered `.up.sql` / `.down.sql` |

### Schema Design Principles

- Normalizes to **3NF by default** (discusses denormalization trade-offs when needed)
- Adds standard columns (`id`, `created_at`, `updated_at`) on every entity table
- Designs relationships explicitly: 1:N, N:M (junction tables), and 1:1
- Indexes every FK column, plus columns used in `WHERE`, `JOIN`, `ORDER BY`

### Migration Files

Every migration is wrapped in a transaction. DOWN files fully reverse their UP counterpart — no partial rollbacks.

```sql
-- 001_create_users.up.sql
BEGIN;
CREATE TABLE users ( ... );
CREATE INDEX idx_users_email ON users(email);
COMMIT;

-- 001_create_users.down.sql
BEGIN;
DROP TABLE IF EXISTS users CASCADE;
COMMIT;
```

### Schema Optimization Mode

When you provide an existing schema, the skill will:

1. Analyze for normalization violations, missing indexes, and missing constraints
2. Show a before/after diff for key changes
3. List all enhancements made (normalization, indexes, constraints, naming)

### MongoDB Support

For NoSQL projects, generates equivalent artifacts using Mongoose schemas / JSON Schema validators, `migrate-mongo` migration scripts, and JS seed files — with explicit discussion of embedding vs. referencing trade-offs.

## Installation

```bash
claude skill install db-schema-designer
```

Or copy `SKILL.md` into your project's `.claude/skills/` directory.

## Usage Examples

```
"Design a database schema for an e-commerce app with users, products, and orders"

"Optimize this existing schema: [paste schema]"

"Generate migration files for adding a reviews table to my PostgreSQL database"

"Create an ERD for a blog platform with posts, comments, tags, and authors"
```

## Quality Checklist

Every generated schema is verified against:

- All FK columns are indexed
- Every table has `created_at` / `updated_at`
- DOWN migrations fully reverse their UP counterpart
- Seed data respects insertion order (parents before children)
- ERD matches the actual schema
- No circular dependencies in DDL order
- Transactions wrap every migration file
