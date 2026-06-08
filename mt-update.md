## What it does

Updates one or more fields on an existing issue.

`mt update` modifies the fields of an existing issue identified by its ID. You must provide at least one field to change alongside the ID. Only the fields you pass are updated and everything else stays the same. Manta automatically stamps `updatedAt` and `updatedBy` on every update.

The change is saved to both `.manta/manta.jsonl` (as an `issue.updated` event) and `.manta/manta.db` (the local SQLite cache).

---

## Usage
 
```
mt update <id> [--title <text>] [--desc <text>] [--priority <p>] [--status <s>] [--type <t>] [--assignee <name>]
```
 
### Flags
 
| Flag | Short | Description |
|---|---|---|
| `--title` | `--t` | New title (max 50 chars) |
| `--desc` | `--d` | New description (max 512 chars) |
| `--priority` | `--p` | New priority: `p0`–`p9` |
| `--status` | `--s` | New status: `open`, `in_progress`, `blocked`, `closed` |
| `--type` | — | New type: `bug`, `feature`, `task`, `docs`, `store` |
| `--assignee` | `--a` | New assignee (letters only) |

> **Note:** At least one flag is required in addition to the ID.

---

## Examples

**Update the status of an issue:**
```bash
mt update manta-h3kp --status in_progress
```
 
**Update multiple fields at once:**
```bash
mt update manta-h3kp --priority p0 --assignee steve
```
 
**Using the short ID:**
```bash
mt update h3kp --status in_progress
```
 
**Using shorthand flags:**
```bash
mt update manta-h3kp --s in_progress --p p1
```

---

## Expected output

```
Updated issue manta-h3kp with status=in_progress, priority=p1, updatedAt=2026-06-05T18:51:00.000Z, updatedBy=steve
```

---

## Notes

- Both the full ID (`manta-h3kp`) and the short suffix (`h3kp`) are accepted.
- `updatedAt` and `updatedBy` are always stamped automatically and you do not need to pass them.
- Only the fields you provide are changed. All other fields remain exactly as they were.
- To close an issue, you can pass `--status closed` or use `mt close` as a shortcut.