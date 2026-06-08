# `mt view`

## What it does

Lists issues, or shows the full detail of a single issue.

`mt view` is Manta's read command. With no arguments it prints a paginated table of all open issues. Pass an issue ID to see the full detail of that one issue, or pass filter flags to narrow the list down by field. By default, closed issues are hidden — use `--all` or `--status closed` to include them.

Both the list and detail views open in the terminal's alternate screen when run in a TTY: use the left/right arrow keys to move between pages, and press **ESC** to return to your shell.

Before reading, `mt view` automatically syncs the local SQLite cache (`.manta/manta.db`) from the JSONL event log, just like the write commands do. This means it always reflects the latest committed issues — including teammates' changes pulled in via `git pull` — so you never need to run `mt sync` manually first. The sync is cheap when nothing has changed (the log hash matches the stored checkpoint, so replay is skipped).

---

## Usage

```
mt view [<id>] [--status <s>] [--priority <p>] [--type <t>] [--assignee <name>] [--createdBy <user>] [--all]
```

### Flags

| Flag | Short | Filters by |
|---|---|---|
| `--status <value>` | `--s` | `open`, `in_progress`, `blocked`, `closed` |
| `--priority <value>` | `--p` | `p0`–`p9` |
| `--type <value>` | — | `bug`, `feature`, `task`, `docs`, `store` |
| `--assignee <value>` | `--a` | assignee name |
| `--createdBy <value>` | `--cb` | OS username of the creator |
| `--all` | — | includes closed issues (takes no value) |

> **Note:** `--createdBy` (alias `--cb`) is exclusive to `mt view`. Passing it to create, update, close, or delete is rejected by the parser.

> **Note:** You cannot filter by `--title` or `--desc`. Doing so returns an error.

---

## Examples

**List all open issues:**
```bash
mt view
```

**View a single issue (full ID or short suffix):**
```bash
mt view manta-t4pd
mt view t4pd
```

**Filter by a single field:**
```bash
mt view --status in_progress
mt view --priority p1
```

**Filter by multiple fields at once:**
```bash
mt view --type bug --assignee ikey
```

**Show all issues, including closed ones:**
```bash
mt view --all
```

**Show only closed issues:**
```bash
mt view --status closed
```

**Using shorthand flags:**
```bash
mt view --s in_progress --p p1
```

---

## Expected output

**List view** (`mt view`):
```
ID      TITLE                                    STATUS      PRIORITY  TYPE    ASSIGNEE    CREATED BY
------------------------------------------------------------------------------------------------------
g1xy    issue 1                                  open        p0        task    -           ikey
z1t9    issue 3                                  open        p1        bug     ikey        ikey
n1vm    issue 2                                  open        p1        task    -           ikey

                                       < prev.    next >
                                          Page 1 of 2

Press ESC to exit
***

```

**Detail view** (`mt view manta-t4pd`):
```
issue 6                                                                manta-t4pd
----------------------------------------------------------------------------------
<no description>

----------------------------------------------------------------------------------
Priority: p5                                    Status: open
Assignee: -                                     Type: task
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Created by: ikey @ 2026-06-05 18:51 PDT
Updated by: ikey @ 2026-06-05 18:51 PDT

Press ESC to exit
```

---

## Notes

- Both the full ID (`manta-t4pd`) and the short suffix (`t4pd`) are accepted when viewing a single issue.
- Closed issues are excluded by default. Use `--all` or `--status closed` to see them.
- The list and detail views use the terminal's alternate screen in a TTY. Use the arrow keys to page through the list, and press **ESC** to exit.
- `mt view` syncs the SQLite cache from the JSONL log before reading, so it always reflects the latest committed issues (including changes pulled in via `git pull`) — you do not need to run `mt sync` first.
- You can filter by `status`, `priority`, `type`, `assignee`, and `createdBy`, but not by `title` or `description`.
