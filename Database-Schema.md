# Database Schema

Baton stores all data in a local SQLite database at `.baton/baton.db` inside the project root. The database is created and migrated automatically on `baton init`. Schema is managed with **Drizzle ORM**; migration files live in `drizzle/`.

---

## `agents` Table

Stores every registered agent or human user.

```sql
CREATE TABLE IF NOT EXISTS agents (
    id   INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
    name TEXT    NOT NULL UNIQUE,
    type TEXT    NOT NULL
             CHECK (type IN ('agent', 'human'))
);
```

### Column Reference

| Column | Type | Required | Default | Notes |
|--------|------|----------|---------|-------|
| id | INTEGER | auto | — | Auto-incrementing primary key |
| name | TEXT | yes | — | Unique display name |
| type | TEXT (enum) | yes | — | `agent` or `human` |

---

## `issues` Table

Stores every issue in the tracker.

```sql
CREATE TABLE IF NOT EXISTS issues (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    created_at   TEXT      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    last_updated TEXT      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    attempt_num  INTEGER   NOT NULL DEFAULT 0,
    title        TEXT      NOT NULL DEFAULT 'PENDING',
    status       TEXT      NOT NULL DEFAULT 'Open'
                   CHECK (status IN ('Open', 'In-Progress', 'In-Review', 'Closed')),
    priority     TEXT      DEFAULT 'Low'
                   CHECK (priority IN ('Low', 'Medium', 'High')),
    token_limit  INTEGER,
    description  TEXT,
    assignee_id  INTEGER   REFERENCES agents(id)
);

-- Auto-format title if omitted on creation
CREATE TRIGGER IF NOT EXISTS set_default_issue_title
AFTER INSERT ON issues
FOR EACH ROW
WHEN NEW.title = 'PENDING' OR NEW.title IS NULL
BEGIN
    UPDATE issues SET title = 'Issue #' || NEW.id WHERE id = NEW.id;
END;

-- Auto-update last_updated on every write
CREATE TRIGGER IF NOT EXISTS update_last_updated
AFTER UPDATE ON issues
FOR EACH ROW
WHEN NEW.last_updated IS OLD.last_updated
BEGIN
    UPDATE issues SET last_updated = CURRENT_TIMESTAMP WHERE id = OLD.id;
END;
```

> **Note:** Both triggers are created at runtime in `source/db/index.js`, not in Drizzle migration files, because Drizzle does not manage triggers.

### Column Reference

| Column | Type | Required | Default | Notes |
|--------|------|----------|---------|-------|
| id | INTEGER | auto | — | Auto-incrementing primary key |
| created_at | TEXT | auto | now | Set at creation, never changed |
| last_updated | TEXT | auto | now | Updated by trigger on every write |
| attempt_num | INTEGER | auto | 0 | Incremented each time an agent claims the issue |
| title | TEXT | yes | Issue #\<id\> | Set by trigger if omitted |
| status | TEXT (enum) | yes | `Open` | `Open` → `In-Progress` → `In-Review` → `Closed` |
| priority | TEXT (enum) | no | `Low` | `Low` / `Medium` / `High` |
| token_limit | INTEGER | no | NULL | Max tokens an agent may spend; must be positive |
| description | TEXT | no | NULL | Full issue description |
| assignee_id | INTEGER (FK) | no | NULL | Foreign key → `agents.id`; the currently assigned agent |

---

## `activity` Table

Append-only audit log. One row per action taken on any issue.

```sql
CREATE TABLE IF NOT EXISTS activity (
    log_id     INTEGER PRIMARY KEY AUTOINCREMENT,
    issue_id   INTEGER,
    actor_id   INTEGER REFERENCES agents(id),
    created_at TEXT    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    action     TEXT    NOT NULL
                 CHECK (action IN (
                   'state_change', 'priority_change', 'edit',
                   'read', 'creation', 'deletion', 'rejection'
                 )),
    details    TEXT
);
```

### Column Reference

| Column | Type | Required | Default | Notes |
|--------|------|----------|---------|-------|
| log_id | INTEGER | auto | — | Auto-incrementing primary key |
| issue_id | INTEGER | yes | — | References the issue; row persists even after issue is deleted |
| actor_id | INTEGER (FK) | no | NULL | Foreign key → `agents.id`; who performed the action |
| created_at | TEXT | auto | now | When the action occurred |
| action | TEXT (enum) | yes | — | See action values below |
| details | TEXT | no | NULL | Human-readable description of the change |

### Action Values

| Value | When recorded |
|-------|---------------|
| `creation` | Issue is created |
| `state_change` | Issue status transitions (e.g. `Open` → `In-Progress`) |
| `priority_change` | Issue priority is changed |
| `edit` | Any other field is updated |
| `read` | Issue is viewed |
| `rejection` | Issue is rejected (sent back to `In-Progress`) |
| `deletion` | Issue is deleted (logged before the row is removed) |

---

## Deletion Logic

Because the activity log must remain intact after an issue is deleted:

1. Insert a `deletion` entry into `activity` with `details` = `"<title> was deleted by supervisor."`.
2. `DELETE FROM issues WHERE id = <id>`.

The `activity` rows remain queryable via `issue_id` even though the `issues` row is gone.

---

## Migrations

Drizzle Kit manages schema migrations. The config is in `drizzle.config.js`. Migration SQL files are committed in `drizzle/` and are applied automatically at startup by `source/db/index.js`.

To generate a new migration after changing the Drizzle schema in `source/models/schema.js`:

```bash
npx drizzle-kit generate
```
