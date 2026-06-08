The frontend is the `mt` command-line layer: everything between the user typing a command and the storage layer being asked to read or write. It lives in `src/cli/`, `src/validation/`, and `src/help/`. It is written in plain JavaScript with no CLI framework — the parser, validator, and display code are all in-house (see [ADR-001](#key-decisions-adrs)).

## The pipeline

Every command flows through `src/cli/index.js`, which wires the stages together. There are two paths.

**Write commands** (`create`, `update`, `close`, `delete`):

```
argv → parse → validate → create_event → syncFromLog → applyEvent → print
```

**Read command** (`view`):

```
argv → parse → validate → FETCH → DISPLAY
```

Each stage is a pure-ish step that **throws on failure**. `index.js` wraps each stage in a `try/catch`, prints the error message to stderr, and exits with code `1`. On success it prints a confirmation line and exits `0`. (Repo commands — `init`, `sync`, `migrate`, `clear`, `help`, `version` — branch off early inside `index.js`; see the file notes below.)

> **Note:** Earlier ADRs (001, 002, 006) proposed a `{ ok, message }` return shape passed back stage to stage. That was never adopted — the code uses `throw new Error(...)` with a single `try/catch` per stage in `index.js`. ADR-005 and ADR-006 are marked **Deprecated** for this reason.

---

## Files

### `src/cli/index.js`

The entry point and orchestrator. Strips `argv`, then runs the stages in order, branching to the right handler per command:

- Runs `parse()` then `validate()` for every command.
- Early-exits for `help` (prints help / opens wiki) and `clear` (prompts, truncates the log).
- Calls `syncFromLog()` **once, unconditionally**, before any write. Because this runs before the `view`, `init`, `migrate`, and `delete` branches, those commands also see a freshly-synced cache. `sync` and `clear` print the sync result and exit here.
- For `view`: calls `FETCH` → `DISPLAY` and exits.
- For `migrate`: dynamically imports `migrate.js`, prints the migration summary.
- For writes: confirms destructive `delete` on a TTY, then `create_event` → `applyEvent` → prints the result line.

> **Note:** ADR-009 states "`mt view` does not call `syncFromLog`." That is now out of date — `syncFromLog()` runs at the top of the shared path before the `view` branch, so `mt view` always reads a current cache and is **not** stale after a `git pull`.

### `src/cli/parser.js`

Ike's in-house parser. Turns raw `argv` into a parse object `{ cmd, flags }` (see [Key object structures](#key-object-structures)). Responsibilities (Stage 1, structural):

- Extract the command (first token) and validate it against the known command list.
- Pull the **positional argument** (everything between the command and the first `--flag`) into the right flag: `title` for `create`, `id` for `update`/`close`/`delete`/`view`, `path` for `migrate`/`clear`, `help_cmd` for `help`.
- Resolve **flag shorthands** to their long names (`t → title`, `d → desc`, `p → priority`, `s → status`, `a → assignee`, `cb → createdBy`). Every flag must begin with `--`; the shorthands are `--t`, `--p`, etc.
- Pair each flag with its value (tokens up to the next `--flag`). `--all` is valueless.
- Structural checks: unknown command, unknown flag, invalid flag format, duplicate flag, missing value, command-takes-no-flags, `--createdBy` only on `view`, and per-command flag-count limits (`close`/`delete` take exactly an id; `update` needs at least one field).
- Fill parser-side defaults: `priority` → `p5` and `status` → `open` on `create`; prefix bare IDs with `manta-`.

Values are lowercased **except** `title`, `desc`, `assignee`, and `createdBy`, which preserve their original case.

### `src/validation/validation.js`

Stage 2, semantic validation. After the parser confirms the *shape* is valid, `validate()` confirms each flag *value* is valid. It is **data-driven** ([ADR-007](#key-decisions-adrs)): two lookup tables drive everything.

- `possible_flags` maps each command to the flags it accepts.
- `validations` maps each flag to a check function (`value → null | errorString`).
- `validate()` iterates the command's allowed flags, runs each check, and throws on the first failure. Absent optional flags are `undefined` and skipped.

Rules enforced: ID format (`manta-...`), title ≤ 50 chars, description ≤ 512 chars, priority `p0`–`p9`, status in the allowed set, type in `bug/feature/task/docs/store`, assignee letters-only, `createdBy` alphanumeric/underscore and `view`-only. Commands not in `possible_flags` (e.g. `version`, `init`, `sync`, `help`) skip validation entirely.

### `src/cli/event.js`

Translates a validated `{ cmd, flags }` into a storage **event object** (the three shapes from [ADR-004](#key-decisions-adrs)). `create_event()` dispatches by command:

- `create` → `issue.created` (full issue, `issueId: null` — `store.js` assigns the real ID).
- `update` → `issue.updated` with a `changes` object holding only the fields the user passed.
- `close` → an `issue.updated` event with `changes` hardcoded to `status: "closed"`.
- `delete` → `issue.deleted` (just the `issueId`).

Every event is stamped with a fresh ISO `timestamp` and an `actor`. The actor comes from `get_actor()`, which reads `process.env.USER` (Unix) or `process.env.USERNAME` (Windows), falling back to `"local-user"` ([ADR-008](#key-decisions-adrs)). `event.js` stamps `actor`, `createdBy`, and `updatedBy`.

### `src/cli/display.js`

The terminal rendering layer for `view` ([ADR-009](#key-decisions-adrs)). `DISPLAY(parse_obj, result)` picks a formatter from the **shape** of what `FETCH` returned:

- An **array** → `display_list()`: a paginated table (5 rows per page), with left/right arrows to change pages. Columns are dropped and the title column flexes to fit the terminal width.
- A single **object** → `display_issue()`: the full detail view (title + ID header, description, two-column metadata, timestamps).

Both modes use the **alternate screen buffer** when stdout is a TTY (clear-and-redraw on resize; **ESC** or Ctrl+C exits). When output is piped (non-TTY), it prints once with no interactivity. An empty list prints `No issues found.`

### `src/help/help.js`

Implements `mt help`. With no argument it prints the general overview (`generalHelpText()`). With a command name it prints the wiki URL `…/wiki/mt-<command>` and tries to open it in the default browser (`start`/`open`/`xdg-open`), detached, with the printed URL as a fallback.

### `src/cli/init.js`

Implements `mt init`. Creates `.manta/`, appends `.manta/manta.jsonl merge=union` to `.gitattributes`, and writes `AGENT.md` (only if absent). The **`.gitattributes` line is the init marker** — `.manta/` itself is created automatically whenever storage is first imported, so it can't be used to detect prior initialization ([ADR-010](#key-decisions-adrs)).

### `src/cli/clear.js`

Implements `mt clear`. Truncates the JSONL log to zero bytes (the file is preserved). Takes an optional confirmation callback that `index.js` only invokes on a TTY once the file is known to exist and have content, so it never prompts for a no-op. Returns `true` (cleared), `false` (already empty), or `null` (declined).

### `src/cli/migrate.js`

Implements `mt migrate`. Reads a Beads JSONL export, translates each issue into an `issue.created` event (preserving the ID suffix, `beads-` → `manta-`), appends them to the log, and calls `syncFromLog()` to rebuild the cache. Skips IDs that already exist, so it is safe to re-run.

> `src/storage/fetch.js` is the read-only SQLite query module that `view` calls between validate and display. It is the boundary to the backend/storage layer — see the **Backend** page.

---

## Key object structures

### The parsed object

`parser.js` returns this to `index.js`, and `validate.js` and `event.js` both consume it. It is always `{ cmd, flags }` — a flat, keyed `flags` object (the older array-of-`{flag, args}` format and the separate `args` array were dropped in [ADR-007](#key-decisions-adrs)).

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

| Field | Notes |
|---|---|
| `cmd` | The command name: `create`, `update`, `close`, `delete`, `view`, `migrate`, `clear`, `help`, `version`, `sync`, `init` |
| `flags` | Keyed `name → value`. Positional args become flags (`title`/`id`/`path`/`help_cmd`); shorthands are resolved to long names; `--all` is stored as `""` |

### Event objects

`event.js` produces one of three shapes for the storage layer ([ADR-004](#key-decisions-adrs)). All three carry `type`, `timestamp`, `actor`, and `issueId`.

```js
// issue.created — full issue; store.js assigns the real ID
{
  type: "issue.created",
  timestamp: "2026-06-05T02:22:57.707Z",
  actor: "ikey",
  issueId: null,
  issue: {
    title: "Fix login bug", description: "", status: "open",
    priority: "p1", issueType: "bug", assignee: null,
    createdAt: "...", createdBy: "ikey", updatedAt: "...", updatedBy: "ikey",
  },
}

// issue.updated — only the changed fields (close hardcodes status: "closed")
{
  type: "issue.updated",
  timestamp: "...", actor: "ikey", issueId: "manta-h3kp",
  changes: { status: "in_progress", updatedAt: "...", updatedBy: "ikey" },
}

// issue.deleted — id only
{
  type: "issue.deleted",
  timestamp: "...", actor: "ikey", issueId: "manta-h3kp",
}
```

| Field | Present on | Notes |
|---|---|---|
| `issue` | `issue.created` | The full issue, minus the ID |
| `changes` | `issue.updated` | Only the fields being modified, plus `updatedAt`/`updatedBy` |
| (none) | `issue.deleted` | Carries only `issueId` |

### The FETCH row (read path)

`view` doesn't use event objects. `fetch.js` returns rows straight from the SQLite `issues` table, whose columns are **PascalCase** — different from the camelCase event schema. `display.js` reads these keys directly.

```js
{
  ID: "manta-h3kp", Title: "Fix login bug", Description: "",
  Status: "open", Priority: "p1", IssueType: "bug", Assignee: null,
  CreatedAt: "...", CreatedBy: "ikey", UpdatedAt: "...", UpdatedBy: "ikey",
}
```

---

## Key decisions (ADRs)

- **[ADR-001] In-house CLI parser.** Plain JS, zero dependencies, owned in-repo, instead of a library like Commander.js. Establishes the parse → validate → create_event → applyEvent → print pipeline.
- **[ADR-002] In-house validation.** Small check helpers instead of a schema library like Zod. Splits checks into Stage 1 (parser: structural) and Stage 2 (validator: semantic).
- **[ADR-004] Event object schema.** The three event shapes (`issue.created` / `issue.updated` / `issue.deleted`) that `event.js` builds and `store.js` consumes. Close is an update with `status: "closed"`.
- **[ADR-007] Data-driven flag validation.** One `validate()` driven by `possible_flags` + `validations` lookup tables; the parse object becomes a flat `{ cmd, flags }` with no `args` array.
- **[ADR-008] User identity.** `actor`/`createdBy`/`updatedBy` come from the OS username (`$USER` / `$USERNAME`, fallback `local-user`) — zero setup, cross-platform.
- **[ADR-009] view = FETCH + DISPLAY.** The read path: `fetch.js` (read-only queries, PascalCase rows) and `display.js` (list vs detail chosen by return shape; alt-screen TTY rendering).
- **[ADR-010] `mt init`.** Automates the `.gitattributes merge=union` setup; the `.gitattributes` line is the initialization marker.

> **Deprecated:** ADR-005 (parsed object as `{ ok, command, args, flags }`) and ADR-006 (`{ ok, message }` error channel). The implemented frontend uses `{ cmd, flags }` and `throw`/`catch` instead.
