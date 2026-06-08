# `mt migrate`

## What it does

Imports issues from a [Beads](https://github.com/steveyegge/beads) JSONL export into Manta.

`mt migrate` reads a Beads JSONL file, translates each issue into a Manta `issue.created` event, and appends it to `.manta/manta.jsonl`. The original Beads ID suffix is preserved (a `beads-xxxx` issue becomes `manta-xxxx`), so you can keep referring to your issues by the same name. After importing, Manta rebuilds the SQLite cache so the migrated issues show up in `mt view`.

Issues whose ID already exists in Manta are skipped, so the command is safe to re-run.

---

## Usage

```
mt migrate <path/to/beads.jsonl>
```

`mt migrate` takes a required positional path and **no flags**. Passing a flag is an error.

| Argument | Required | Description |
|---|---|---|
| `path` | Yes | Path to the Beads JSONL export file |

### How fields are translated

| Beads field | Manta field | Notes |
|---|---|---|
| `id` | issue ID | `beads-` prefix replaced with `manta-`, suffix kept |
| `title` | title | Defaults to `(untitled)` if missing |
| `description` | description | Always set to empty (Beads exports don't include one) |
| `status` | status | Passthrough for `open`, `in_progress`, `blocked`, `closed`; otherwise `open` |
| `priority` | priority | Integer → `p<n>` (e.g. `1` → `p1`); defaults to `p5` if missing |
| `issue_type` | type | Passthrough for known types; otherwise `task` |
| `owner` | assignee | — |
| `created_by` | createdBy / updatedBy | Defaults to `beads-import` if missing |
| `created_at` / `updated_at` | createdAt / updatedAt | Copied as-is; default to now if missing |

Other Beads fields (`started_at`, dependency/comment counts, `_type`, etc.) are dropped. Lines in the export whose `_type` isn't `"issue"` are ignored.

---

## Examples

```bash
mt migrate ./beads-export.jsonl
mt migrate .manta/beads.jsonl
```

---

## Expected output

```
Migration complete:
  Migrated: 12
  Skipped (already exist): 3
  Failed: 0
```

If a Beads export file isn't found at the path:
```
Cannot migrate: Beads log not found at "<path>".
```

A line that can't be migrated is reported and counted under `Failed`, but the rest of the import continues:
```
  Failed to migrate "beads-h53": <reason>
```

---

## Notes

- **Migrated** counts newly imported issues, **Skipped** counts issues whose ID already existed in Manta, and **Failed** counts issues that errored during import. The run continues past individual failures.
- IDs are preserved by suffix only: the `beads-` prefix becomes `manta-`, so `beads-h53` imports as `manta-h53`. Migrated IDs may therefore be shorter than Manta's usual 4-character suffix — that's fine, all commands work with them.
- Re-running `mt migrate` on the same export is safe: already-imported issues are skipped, not duplicated.
- `mt migrate` takes a positional path, not a `--path` flag. Passing any flag fails with `'mt migrate' does not take any flags.`
- After importing, the SQLite cache is rebuilt automatically, so migrated issues appear in `mt view` right away.
