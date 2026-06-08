## What it does

`mt create` creates a new issue to your local Manta issue tracker. A title is required, while all other fields are optional. Any fields you do not provide will automatically be populated with default values. Manta assigns a unique ID in the format `manta-xxxx`, stamps the creation timestamp, and records the OS username of whoever ran the command.

The issue is saved to both `.manta/manta.jsonl` (append-only event log) and `.manta/manta.db` (local SQLite cache).

---

## Usage
 
```
mt create "title" [--desc <text>] [--priority <p0-p9>] [--status <status>] [--type <type>] [--assignee <name>]
```
 
### Flags
 
| Flag | Short | Description | Default |
|---|---|---|---|
| `--title` | `--t` | Issue title (max 50 chars) | required |
| `--desc` | `--d` | Longer description (max 512 chars) | empty |
| `--priority` | `--p` | Priority level: `p0`–`p9` (p0 = highest) | `p5` |
| `--status` | `--s` | Initial status: `open`, `in_progress` | `open` |
| `--type` | — | Type: `bug`, `feature`, `task`, `docs`, `store` | `task` |
| `--assignee` | `--a` | Who is working on this issue (letters only) | empty |
 
> **Note:** quotes around the title are optional. `mt create Fix frontend bug` and `mt create "Fix frontend bug"` produce the same result. The same applies to all flag values.
  
> **Note:** `closed` is not a valid status on create. Use `mt close` to close an issue.

---

## Examples
**Create an issue with just a title:**
```bash
mt create "Fix frontend bug"
```
 
**Create an issue with priority and type:**
```bash
mt create "Fix frontend bug" --priority p1 --type bug
```
 
**Create an issue with all fields:**
```bash
mt create "Fix frontend bug" --desc "Users cannot toggle dark mode" --priority p1 --type bug --assignee steve
```
 
**Using shorthand flags:**
```bash
mt create "Fix frontend bug" --p p1 --a steve
```

---

## Expected output
```
Created issue manta-h3kp: Fix frontend bug
```

---

## Notes

- The issue ID (`manta-xxxx`) is assigned automatically and cannot be chosen or changed.
- `createdBy` and `updatedBy` are auto-filled from your OS username (`$USER` / `$USERNAME`).
- If you omit `--priority`, it defaults to `p5` (lowest priority).
- If you omit `--status`, it defaults to `open`.
- If you omit `--type`, it defaults to `task`.
