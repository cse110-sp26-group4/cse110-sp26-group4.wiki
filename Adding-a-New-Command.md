# Adding a New Command

This guide walks through adding a brand-new `baton <command>` from scratch. Use it as a checklist.

We'll use a hypothetical `baton tag` command as the running example (the real `baton assign` already exists and is a good reference).

---

## 1. Create the command file

Create `source/commands/tag.js`:

```js
// source/commands/tag.js

import { hasFlag, renderOutput, renderError } from '../util.js';

const DECIMAL_BASE = 10;

export const HELP = `Usage:
  baton tag <id> <label> [--json]

Options:
  --json      Output as JSON (for AI agents)
  -h, --help  Show this help

Examples:
  baton tag 5 backend
  baton tag 5 backend --json
`;

/**
 * Tags an issue with a label.
 * @param {string[]} args - The command line arguments.
 * @returns {Promise<number>} Exit code: 0 success, 1 user error.
 */
export async function run(args = []) {
  const isJson = hasFlag(args, '--json');
  const [idStr, label] = args.filter(arg => !arg.startsWith('-'));

  if (!idStr || !label) {
    return renderError(isJson, 'Usage: baton tag <id> <label> [--json]', 'MISSING_ARGS');
  }

  const id = parseInt(idStr, DECIMAL_BASE);
  if (isNaN(id)) {
    return renderError(isJson, `Invalid issue ID "${idStr}". Must be an integer.`, 'INVALID_ID');
  }

  try {
    const issue = tagIssue(id, label);
    renderOutput(isJson, { issue }, `Issue #${id} tagged as "${label}".`);
    return 0;
  } catch (err) {
    return renderError(isJson, err.message, 'TAG_FAILED');
  }
}
```

Key rules:
- Export a single `run(args)` function — `args` is a raw `string[]` slice from `process.argv`.
- Export a `HELP` string — `cli.js` prints it when the user passes `--help` to your command.
- **Do not accept or use a `db` parameter.** Commands call services; services call `getDB()` internally. The DB is injected via `setTestDB()` in tests, not passed through the call chain.
- Use `renderOutput` / `renderError` from `util.js` for all output so `--json` is handled consistently.
- Return an integer exit code from `run()` (0 = success, 1 = user error). `cli.js` calls `process.exit()` with this value.

---

## 2. Add service logic

Add new database operations to the appropriate service file:

- `source/services/issuesService.js` — issue and activity operations
- `source/services/agentsService.js` — agent/user lookup operations
- `source/services/authService.js` — authentication/identity operations

Services call `getDB()` (from `source/db/index.js`) to obtain the Drizzle instance. Use the Drizzle ORM query builder rather than raw SQL strings, and always write an activity log entry for mutations.

```js
// In source/services/issuesService.js
import { getDB } from '../db/index.js';
import { issuesTable } from '../models/schema.js';
import { eq } from 'drizzle-orm';
import { logActivity } from './issuesService.js'; // existing helper
import { Action } from '../models/activityLog.js';

/**
 * Tags an issue with a label.
 * @param {number} issueId
 * @param {string} label
 * @returns {object} The updated issue row.
 */
export function tagIssue(issueId, label) {
  const db = getDB();
  const issue = findById(db, issueId); // throws if not found

  db.update(issuesTable)
    .set({ tag: label })
    .where(eq(issuesTable.id, issueId))
    .run();

  logActivity(db, issueId, Action.EDIT, `Tagged as "${label}".`);
  return findById(db, issueId);
}
```

If the operation needs a new column, update the schema and generate a migration (see step 4).

---

## 3. Register the command in `cli.js`

Open `source/cli.js` and add the import, the `modules` entry, and the `handlers` entry:

```js
// 1. Import
import * as tagCmd from './commands/tag.js';

// 2. In the `modules` object (for --help routing)
const modules = {
  // ... existing entries ...
  tag: tagCmd,
};

// 3. In the `handlers` object (for dispatch)
const handlers = {
  // ... existing entries ...
  tag: () => tagCmd.run(args),
};
```

Also add the command to the `HELP` string under the appropriate section so it appears in `baton --help`.

---

## 4. Add schema changes if needed

If the command requires a new column, enum value, or table:

1. Edit `source/models/schema.js` (Drizzle table definitions).
2. If adding new enum values (action types, statuses, etc.), update the relevant model file in `source/models/`.
3. Generate a migration:

```bash
npx drizzle-kit generate
```

4. Commit the generated SQL file from `drizzle/`.

---

## 5. Write tests

Create `tests/tagCommand.test.js`. Follow the same setup pattern used by every other test file: create an in-memory Drizzle DB via `makeDb()` (copy the helper from an existing test), inject it with `setTestDB()`, set an active actor with `setCurrentActor()`, then call service functions directly.

```js
import { describe, it, beforeEach } from 'node:test';
import assert from 'node:assert/strict';
import fs from 'node:fs';
import path from 'node:path';
import Database from 'better-sqlite3';
import { drizzle } from 'drizzle-orm/better-sqlite3';
import { migrate } from 'drizzle-orm/better-sqlite3/migrator';
import * as schema from '../source/models/schema.js';
import { setTestDB } from '../source/db/index.js';
import { setCurrentActor } from '../source/services/context.js';
import { registerAgent } from '../source/services/agentsService.js';
import { createIssue } from '../source/services/issuesService.js';
import { tagIssue } from '../source/services/issuesService.js';

function makeDb() {
  const sqlite = new Database(':memory:');
  const db = drizzle(sqlite, { schema });
  migrate(db, { migrationsFolder: path.join(process.cwd(), 'drizzle') });
  sqlite.exec(`
    CREATE TRIGGER IF NOT EXISTS set_default_issue_title
    AFTER INSERT ON issues FOR EACH ROW
    WHEN NEW.title = 'PENDING' OR NEW.title IS NULL
    BEGIN UPDATE issues SET title = 'Issue #' || NEW.id WHERE id = NEW.id; END;
  `);
  sqlite.exec(`
    CREATE TRIGGER IF NOT EXISTS update_last_updated
    AFTER UPDATE ON issues FOR EACH ROW
    WHEN NEW.last_updated IS OLD.last_updated
    BEGIN UPDATE issues SET last_updated = CURRENT_TIMESTAMP WHERE id = OLD.id; END;
  `);
  return { sqlite, db };
}

describe('tagIssue', () => {
  beforeEach(() => {
    const { db } = makeDb();
    setTestDB(db);
    const actor = registerAgent('test-human', 'human');
    setCurrentActor(actor);
  });

  it('tags an issue and returns the updated row', () => {
    const issue = createIssue({ title: 'Fix login' });
    const updated = tagIssue(issue.id, 'backend');
    assert.equal(updated.tag, 'backend');
  });

  it('throws if the issue does not exist', () => {
    assert.throws(() => tagIssue(9999, 'backend'), /not found/i);
  });
});
```

Run `npm test` to confirm they pass, and `npm run lint` to check style.

---

## 6. Update documentation

- **`docs/cli/commands-reference.md`** — add a full reference section for the new command with syntax, all flags, and JSON output examples.

---

## 7. Open a PR

Follow the branch naming convention: `feat/<name>/tag-command`. Use a `feat:` commit prefix so semantic-release bumps the minor version on merge.

```
feat(commands): add baton tag command
```

---

## Checklist

- [ ] `source/commands/<name>.js` — exports `run(args)` and `HELP`
- [ ] Service function(s) added to `source/services/`
- [ ] Command registered in `source/cli.js` (import, `modules`, `handlers`, `HELP` string)
- [ ] Schema updated + migration generated and committed (if applicable)
- [ ] Tests added to `tests/<name>Command.test.js` and passing (`npm test`)
- [ ] Lint passes (`npm run lint`)
- [ ] `docs/cli/commands-reference.md` updated
