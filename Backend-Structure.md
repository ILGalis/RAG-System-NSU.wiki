# Database Schema

## 1. Overview

PostgreSQL stores users and course/workspace spaces. SQLAlchemy models describe the tables, and Alembic revisions track schema changes.

## 2. Tables

### `users`

Stores user records.

| Field | Purpose |
|---|---|
| `id` | User identifier. |
| `password_hash` | Password hash field; the generated migration changes this column to `NOT NULL`. |
| Other columns | Refer to the current SQLAlchemy `User` model for the complete field list. |

### `rag_spaces`

Represents a course or workspace space.

| Field | Purpose |
|---|---|
| `id` | Space identifier. |
| `name` | Space name. |
| `owner_id` | References the owning user. |
| `access_mode` | Access mode constrained by the model to `private` or `public`. |
| `created_at` | Creation timestamp. |

The `owner_id` foreign key references `users.id`.

### `space_members` — generated migration

The generated Alembic revision creates this table.

| Field | Purpose |
|---|---|
| `id` | Membership identifier. |
| `space_id` | References `rag_spaces.id`. |
| `user_id` | References `users.id`. |
| `role` | Membership role; defaults to `student`. |
| `joined_at` | Membership creation timestamp. |

Allowed roles in the generated migration: `owner`, `teacher`, `student`.

The migration adds a unique constraint on `(space_id, user_id)` and indexes on `space_id` and `user_id`.

## 3. Relationships

- A user can own multiple spaces through `rag_spaces.owner_id`.
- `space_members` connects users with spaces.
- The generated migration configures cascading deletion for the membership foreign keys.

## 4. Migration Status

- Revision: `9e077a7672be`
- Message: `init users and spaces`

Autogenerate detected:
1. Creation of `space_members`.
2. Indexes for `space_members.space_id` and `space_members.user_id`.
3. A change making `users.password_hash` non-nullable.

The local database already contained `users` and `rag_spaces`, while `alembic_version` was empty when checked. Therefore, the revision had been generated but was not registered as applied at that point.

Before applying or stamping the revision, reconcile the existing database schema with the migration. Do not mark the revision applied until `space_members` and the `password_hash` constraint are verified.

## 5. Useful Commands

```powershell
docker exec -it nsu-rag-postgres psql -U nsu_rag -d nsu_rag -c "\dt"
docker exec -it nsu-rag-postgres psql -U nsu_rag -d nsu_rag -c "SELECT * FROM alembic_version;"
alembic current
alembic history
```

