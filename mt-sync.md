## What it does

Rebuilds the local SQLite cache (`.manta/manta.db`) from the JSONL event log (`.manta/manta.jsonl`).

The JSONL log is Manta's source of truth and is committed to git; the SQLite database is just a local cache for fast reads. `mt sync` replays the log into that cache so it reflects the latest committed state. The main use is **after a `git pull`**: when teammates' events arrive in the log, `mt sync` picks them up so `mt view` shows the current set of issues.

Syncing is cheap when nothing has changed. Manta stores a checkpoint hash of the log; if the log's current hash matches the checkpoint, the replay is skipped entirely. When the hashes differ (new events, or a pull that merged events into the log), Manta wipes the cache and replays the whole log from scratch, then stores the new checkpoint.

You rarely need to run this by hand: every write command (`create`, `update`, `close`, `delete`) and `mt view` already sync before they run. `mt sync` is the lightweight way to refresh the cache without writing an event.

---

## Usage

```
mt sync
```

`mt sync` takes no positional arguments and no flags. Passing anything is an error.

---

## Examples

```bash
mt sync
```

A typical workflow after pulling teammates' changes:

```bash
git pull
mt sync
mt view
```

---

## Expected output

**When the log changed (a replay happened):**
```
Synced successfully.
```

**When the log was already up to date (replay skipped):**
```
Already up to date; no new events to sync.
```

**When no JSONL log exists yet (nothing to sync):**
```
No JSONL file found; no updates were made.
```

**When given unexpected arguments:**
```
Unexpected argument(s) detected - 'mt sync' should be called with no arguments.
```

---

## Notes

- The JSONL log is the source of truth; the SQLite cache is rebuilt from it and is safe to delete (it will be regenerated on the next command).
- A sync is automatically run by every write command and by `mt view`, so `mt view` is never stale — running `mt sync` first is optional, not required.
- Replay is skipped when the log's hash matches the stored checkpoint, so running `mt sync` repeatedly is cheap.
- A full rebuild (rather than an append) is done on any external change, because a `git pull` can interleave a teammate's events into the middle of the log, not just append at the end.
