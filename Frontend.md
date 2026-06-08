The frontend is the `mt` command-line layer — everything between the user typing a command and the storage layer being read or written. It lives in `src/cli/`, `src/validation/`, and `src/help/`, written in plain JavaScript with no CLI framework (in-house parser, validator, and display — [ADR-001](#key-decisions)).

## The pipeline

`src/cli/index.js` wires the stages together. There are two paths:

- **Write** (`create`, `update`, `close`, `delete`): `parse → validate → create_event → syncFromLog → applyEvent → print`
- **Read** (`view`): `parse → validate → FETCH → DISPLAY`

Each stage **throws on failure**; `index.js` wraps each in a `try/catch`, prints the message to stderr, and exits `1`. (Earlier ADRs proposed a `{ ok, message }` return shape — never adopted; the code throws.)

## Files

| File | Role |
|---|---|
| `cli/index.js` | Entry point. Runs the pipeline, branches per command. Calls `syncFromLog()` once before any write — and before the `view`/`migrate`/`delete` branches, so they read a fresh cache. |
| `cli/parser.js` | In-house parser. Raw `argv` → `{ cmd, flags }`. Stage-1 structural checks; resolves shorthands; folds the positional arg into a flag; fills parser defaults. |
| `validation/validation.js` | Stage-2 semantic validation. Data-driven via `possible_flags` + `validations` lookup tables ([ADR-007](#key-decisions)); throws on the first bad value. |
| `cli/event.js` | Builds the storage event from `{ cmd, flags }`. Stamps `timestamp` and `actor` (`get_actor()` reads `$USER`/`$USERNAME`, fallback `local-user` — [ADR-008](#key-decisions)). |
| `cli/display.js` | Renders `view`: array → paginated table, object → detail view ([ADR-009](#key-decisions)). Alt-screen buffer on a TTY (ESC exits); prints once when piped. |
| `help/help.js` | `mt help`: overview text, or opens `…/wiki/mt-<command>` in the browser. |
| `cli/init.js` | `mt init`: creates `.manta/`, adds the `.gitattributes` merge rule, writes `AGENT.md` ([ADR-010](#key-decisions)). |
| `cli/clear.js` | `mt clear`: truncates the JSONL log (TTY-confirmed). |
| `cli/migrate.js` | `mt migrate`: imports a Beads JSONL export, then rebuilds the cache. |

`src/storage/fetch.js` (read-only queries for `view`) is the boundary to the backend — see the **[[Backend]]** page.

## Key object structures

### The parsed object (`parser.js` → `validate.js` / `event.js`)

Always `{ cmd, flags }` — a flat keyed `flags` (the old array form and the `args` array were dropped in [ADR-007](#key-decisions)).

```js
// mt create "Fix login bug" --priority p1 --type bug
{
  cmd: "create",
  flags: {
    title: "Fix login bug",   // positional arg folded into the title flag
    priority: "p1",
    type: "bug",
    status: "open",           // parser default
  },
}
```

Positional args become flags (`title`/`id`/`path`/`help_cmd`); shorthands resolve to long names; `--all` is stored as `""`.

### Event objects (`event.js` → `store.js`)

Three shapes ([ADR-004](#key-decisions)), all carrying `type`, `timestamp`, `actor`, `issueId`:

```js
// issue.created — full issue; store.js assigns the real ID
{ type: "issue.created", timestamp: "...", actor: "ikey", issueId: null,
  issue: { title: "...", description: "", status: "open", priority: "p1",
           issueType: "bug", assignee: null,
           createdAt: "...", createdBy: "ikey", updatedAt: "...", updatedBy: "ikey" } }

// issue.updated — only changed fields (close hardcodes status: "closed")
{ type: "issue.updated", timestamp: "...", actor: "ikey", issueId: "manta-h3kp",
  changes: { status: "in_progress", updatedAt: "...", updatedBy: "ikey" } }

// issue.deleted — id only
{ type: "issue.deleted", timestamp: "...", actor: "ikey", issueId: "manta-h3kp" }
```

> The read path doesn't use events: `fetch.js` returns SQLite rows with **PascalCase** keys (`ID`, `Title`, `Status`, …), which `display.js` reads directly.

## Key decisions

- **[ADR-001]** In-house CLI parser (plain JS, zero deps) and the parse→validate→event→store pipeline.
- **[ADR-002]** In-house validation helpers; Stage 1 (parser, structural) vs Stage 2 (validator, semantic).
- **[ADR-004]** The three event shapes; close is an update with `status: "closed"`.
- **[ADR-007]** Data-driven validation via lookup tables; flat `{ cmd, flags }` parse object.
- **[ADR-008]** Identity from the OS username.
- **[ADR-009]** `view` = FETCH (read-only, PascalCase rows) + DISPLAY (list vs detail by return shape).
- **[ADR-010]** `mt init` automates the `.gitattributes merge=union` setup.

> Deprecated: ADR-005 and ADR-006 (the `{ ok, … }` parse/error shapes). The code uses `{ cmd, flags }` and throw/catch.
