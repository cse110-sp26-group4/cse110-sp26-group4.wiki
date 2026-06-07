# Issue State Machine

Every issue moves through a strict set of statuses. The state machine is enforced in `issuesService.js`; commands that attempt an invalid transition receive a user error (exit code 1).

---

## Status Values

| Stored value | CLI flag value | Meaning |
|---|---|---|
| `Open` | `open` | Available for an agent to claim |
| `In-Progress` | `in-progress` | An agent is actively working on it |
| `In-Review` | `in-review` | Agent submitted; awaiting human approval |
| `Closed` | `closed` | Approved and complete |

Stored values use Pascal-case. CLI flags accept lowercase, case-insensitively.

---

## Transition Diagram

```
         baton claim
Open ──────────────────────────────▶ In-Progress
  ▲                                       │
  │  baton unclaim                        │  baton submit
  └───────────────────────────────────────┘
                                          ▼
                                       In-Review ──────▶ Closed
                                          │               (baton approve)
                                          │
                                          │  baton reject
                                          ▼
                                       In-Progress  (attempt_num++)
```

Or as a simple table of allowed transitions:

| From | To | Command |
|------|----|---------|
| `Open` | `In-Progress` | `baton claim <id>` |
| `In-Progress` | `Open` | `baton unclaim <id>` |
| `In-Progress` | `In-Review` | `baton submit <id>` |
| `In-Review` | `Closed` | `baton approve <id>` (human only) |
| `In-Review` | `In-Progress` | `baton reject <id> --reason <text>` (human only) |

`baton update --status` also accepts these transitions but is restricted to humans (agents cannot use the `--status` flag directly).

---

## Rules

- **Agents cannot approve, reject, delete, change priority, or set status directly.** `agentRestrictions.js` blocks the `approve`, `reject`, `delete`, and `priority` commands entirely for agents, and blocks the `--status`, `--token-limit`, and `--assignee` flags on `baton update`. Agents must use the designated transition commands (`claim`, `submit`, `unclaim`) instead.
- **`claim` works from any non-`Closed` status.** An agent can claim an issue that is `Open` or already `In-Progress` (e.g. re-claiming after a prior unclaim). Claiming a `Closed` issue is rejected with a user error.
- **`attempt_num` increments on every claim.** Each time `baton claim` is run, the `attempt_num` counter on the issue row is incremented. On rejection the issue returns to `In-Progress` and the next `claim` will increment it again, giving supervisors visibility into how many times an agent has attempted the task.
- **`token_limit` is advisory.** If set, it represents the maximum tokens the assigned agent should spend. Baton does not enforce this — it is surfaced to the agent via `baton view` for the agent to self-regulate.
- **Deletion is allowed from any status.** `baton delete` (human only) can remove an issue regardless of its current status. A `deletion` activity entry is always written first so the audit trail is preserved.

---

## Where Enforcement Lives

State-machine validation is split across two files:

- **`source/services/agentRestrictions.js`** — called by `cli.js` before every command. Blocks agents from commands and flags they are not permitted to use.
- **`source/services/issuesService.js`** — individual service functions (`submitForReview`, `claimIssue`, etc.) validate the current status before applying a transition and throw a structured error if it is invalid. `cli.js` formats these as user-facing messages with exit code 1.

When adding new transitions, update:
1. The `CHECK` constraint in the Drizzle schema (`source/models/schema.js`) and run `npx drizzle-kit generate`.
2. The transition validation logic in `issuesService.js`.
3. The restriction lists in `agentRestrictions.js` if the new command should be human-only.
4. This document.
