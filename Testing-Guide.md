# Testing Guide

Baton uses **`node:test`** (Node's built-in test runner, available since Node 18) with real in-memory SQLite databases. There are no mocking libraries and no Jest.

---

## Running Tests

```bash
# Run all tests
npm test

# Run a specific file
node --test tests/issuesService.test.js

# Run with verbose output
node --test --test-reporter=spec
```

Tests are discovered automatically because `package.json` sets `"test": "node --test"`, which scans for files matching `**/*.test.{js,mjs,cjs}`.

---

## Test Structure

All tests live directly in `tests/` — there is no `unit/` or `e2e/` subdirectory split. Files that exercise a single service or command are named after it (`issuesService.test.js`, `claimCommand.test.js`). Files that exercise a full user workflow are prefixed `e2e.` (`e2e.create.test.js`, `e2e.humanWorkflow.test.js`).

```
tests/
├── issuesService.test.js       # Service-layer tests
├── agentsService.test.js
├── agentsCommand.test.js
├── claimCommand.test.js
├── deleteCommand.test.js
├── initCommand.test.js
├── readCommands.test.js
├── rejectCommand.test.js
├── statusCommand.test.js
├── submitCommand.test.js
├── unclaimCommand.test.js
├── whoamiCommand.test.js
├── util.test.js
├── agentExecution.test.js      # Agent restriction enforcement
├── e2e.create.test.js          # Full CLI subprocess tests
├── e2e.humanWorkflow.test.js
├── e2e.init.test.js
├── e2e.restrictAgent.test.js
├── runBaton.test.js            # Shared subprocess helper
└── sandbox.test.js             # Shared sandbox fixture
```

---

## Two Testing Patterns

### 1. Service / command unit tests (in-memory DB + `setTestDB`)

Service-level tests create an in-memory Drizzle database, apply migrations, manually recreate the two runtime SQL triggers, inject the instance with `setTestDB()`, then import and call service functions directly.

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
import { createIssue, getIssue } from '../source/services/issuesService.js';

function makeDb() {
  const sqlite = new Database(':memory:');
  const db = drizzle(sqlite, { schema });
  migrate(db, { migrationsFolder: path.join(process.cwd(), 'drizzle') });

  // The two runtime triggers are not in migrations — recreate them here.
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

describe('createIssue', () => {
  beforeEach(() => {
    const { db } = makeDb();
    setTestDB(db); // inject before any service call
    const actor = registerAgent('test-agent', 'agent');
    setCurrentActor(actor);
  });

  it('inserts a row and returns the new issue', () => {
    const issue = createIssue({ title: 'Fix login bug', priority: 'High' });
    assert.equal(issue.title, 'Fix login bug');
    assert.ok(issue.id > 0);
  });
});
```

Key points:
- Call `setTestDB(db)` **before** importing or calling any service function that internally calls `getDB()`.
- Set an active actor with `setCurrentActor()` for any operation that logs activity.
- Each `beforeEach` creates a fresh DB, so tests are fully isolated with no cleanup step.

### 2. End-to-end tests (subprocess + sandbox fixture)

E2E tests use a shared **sandbox** helper (`tests/sandbox.test.js`) that creates a temporary directory, writes a minimal specs file, and wraps `baton` invocations as subprocesses. This exercises the full path including CLI argument parsing, auth, and SQLite file creation.

```js
import { describe, it, beforeEach } from 'node:test';
import assert from 'node:assert/strict';
import { useSandbox } from './sandbox.test.js';

describe('E2E: baton create', () => {
  const sb = useSandbox();

  beforeEach(async () => {
    await sb.runBaton(['init', '--specs', sb.specsPath]);
    await sb.runBaton(['register', '--name', sb.humanName, '--type', 'human']);
  });

  it('defaults title to "Issue #<id>" if --title is not given', async () => {
    const result = await sb.runBaton(['create', '--description', 'desc', '--json']);
    assert.equal(result.exitCode, 0);
    const data = sb.parseJSON(result);
    assert.match(data.issue.title, /^Issue #\d+$/);
  });
});
```

The sandbox provides:
- `sb.runBaton(args)` — runs as the registered human actor (via `BATON_AGENT` env var).
- `sb.runAsAgent(args)` — runs as the registered agent actor.
- `sb.parseJSON(result)` — parses stdout as JSON and throws on failure.
- Automatic `beforeEach`/`afterEach` hooks that create and clean up the temp directory.

---

## Common Test Patterns

### Testing state-machine enforcement

```js
it('submit throws if issue is not In-Progress', async () => {
  const issue = createIssue({ title: 'X' }); // status: Open
  assert.throws(
    () => submitForReview(issue.id),
    /Only issues in "In-Progress" can be submitted/i
  );
});
```

### Testing agent restrictions

```js
it('agents cannot approve', async () => {
  const result = await sb.runAsAgent(['approve', '1']);
  assert.equal(result.exitCode, 1);
  assert.match(result.stderr, /restricted to human/i);
});
```

---

## Coverage

`node:test` does not emit coverage by default. To generate a V8 coverage report:

```bash
node --test --experimental-test-coverage
```
