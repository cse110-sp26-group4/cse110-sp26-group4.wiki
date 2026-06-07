# CI/CD Pipeline

Baton has three GitHub Actions workflows: **CI** (quality gates on every PR and push), **Release** (automatic versioning and npm publishing on merge to `main`), and **JSDoc** (documentation deployment to GitHub Pages on merge to `main`).

---

## GitHub Actions Workflows

Workflow files live in `.github/workflows/`.

### CI Workflow (`ci.yml`)

Runs on every pull request and every push to `main`. Has three parallel jobs:

**`lint`**
1. Checkout — `actions/checkout@v4`
2. Setup Node 20 — `actions/setup-node@v4`
3. Install — `npm ci`
4. Lint — `npm run lint` (ESLint 9 flat config)

**`test`** (Unit tests)
1. Checkout — `actions/checkout@v4`
2. Setup Node 20
3. Install — `npm ci`
4. Test — `npm test` (`node:test`, all `*.test.js` files)

**`check-docs`** (Validate docs)
1. Checkout — `actions/checkout@v4`
2. Setup Node 20
3. Install — `npm ci`
4. Build JSDoc (`npm run build-docs`) and fail if the output contains any errors — catches broken JSDoc syntax before merge.

A PR cannot be merged if any of these jobs fail.

### Release Workflow (`release.yml`)

Runs on every push to `main`. Steps:

1. **Checkout** with `fetch-depth: 0` (full history — required for semantic-release to read all tags).
2. **Setup Node 22**
3. **Install** — `npm ci`
4. **semantic-release** — determines next version, creates GitHub Release, publishes to npm.

Uses `secrets.SEMANTIC_RELEASE_TOKEN` (a PAT) rather than the default `GITHUB_TOKEN` so that the release commit can trigger subsequent workflows.

### JSDoc Workflow (`jsdoc.yml`)

Runs on every push to `main`. Builds and deploys the documentation site to GitHub Pages.

**`build`** job:
1. Checkout — `actions/checkout@v4`
2. Setup Node 22
3. Install — `npm ci`
4. Build docs — `npm run build-docs`
5. Assemble the deployment artifact: copies `docs/index.html`, `docs/styles.css`, `docs/assets/`, and `docs/jsdoc/` into `docs/dist/`, adds `.nojekyll`.
6. Upload artifact — `actions/upload-pages-artifact@v3`

**`deploy`** job (depends on `build`):
1. Deploy to GitHub Pages — `actions/deploy-pages@v4`

Only one deployment runs at a time (`concurrency: group: "pages"`, `cancel-in-progress: true`).

---

## Semantic Release

Configured in `.releaserc.json`. The config is unchanged from the standard setup:

```json
{
  "branches": ["main"],
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    ["@semantic-release/changelog", { "changelogFile": "CHANGELOG.md" }],
    ["@semantic-release/npm", { "npmPublish": true }],
    "@semantic-release/github",
    ["@semantic-release/git", {
      "assets": ["CHANGELOG.md", "package.json", "package-lock.json"],
      "message": "chore(release): ${nextRelease.version} [skip ci]\n\n${nextRelease.notes}"
    }]
  ]
}
```

### How version bumps are determined

| Commit type | Version bump |
|---|---|
| `fix:` | Patch (e.g. 1.2.0 → 1.2.1) |
| `feat:` | Minor (e.g. 1.2.1 → 1.3.0) |
| `BREAKING CHANGE:` footer | Major (e.g. 1.3.0 → 2.0.0) |
| `chore:`, `docs:`, `test:`, `refactor:` | No release |

### What semantic-release does on a release

1. Analyzes commits since the last tag to determine the next version.
2. Generates release notes.
3. Updates `CHANGELOG.md`.
4. Bumps `version` in `package.json` and `package-lock.json`.
5. Creates a GitHub Release with the tag `vX.Y.Z`.
6. Publishes to npm as `baton-issue-tracker`.
7. Commits `CHANGELOG.md` + updated `package*.json` back to `main` with `[skip ci]` to avoid an infinite loop.

---

## Commit Lint (Husky)

`commitlint` runs as a Husky `commit-msg` hook and enforces the **Conventional Commits** format via `@commitlint/config-conventional`:

```
<type>[optional scope]: <short description>

[optional body]

[optional footer(s)]
```

Valid types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `revert`.

Configuration is in `commitlint.config.js`.

If your commit message is rejected, rewrite it:

```bash
git commit --amend -m "fix: correct status transition for rejection"
```

---

## Required Secrets

| Secret | Purpose |
|---|---|
| `SEMANTIC_RELEASE_TOKEN` | PAT used by the release workflow for checkout and GitHub API calls — replaces the default `GITHUB_TOKEN` so the release commit can trigger other workflows |
| `NPM_TOKEN` | Authenticates `semantic-release` to publish to npm |

---

## JSDoc Generation (local)

```bash
npm run build-docs
```

Runs `jsdoc --pedantic -r source -d docs/jsdoc` and outputs HTML to `docs/jsdoc/`. Do not commit the generated output — it is built and deployed automatically by the JSDoc workflow on every push to `main`.
