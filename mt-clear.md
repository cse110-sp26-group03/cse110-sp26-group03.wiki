# `mt clear`

## What it does

Erases **every** issue from the log by truncating the JSONL file to zero bytes.

`mt clear` empties `.manta/manta.jsonl` (the source of truth) and then rebuilds the SQLite cache to match, leaving you with no issues. The file itself is preserved — only its contents are removed. On an interactive terminal, Manta asks you to confirm before clearing.

If no path is given, it operates on the default log at `.manta/manta.jsonl`. You can pass a different path as a positional argument.

> **Warning:** This permanently deletes all issue history. There is no undo. Do not run this unless you really mean to wipe the log.

---

## Usage

```
mt clear [path/to/manta.jsonl]
```

`mt clear` takes an optional positional path and **no flags**. Passing a flag is an error.

| Argument | Required | Default | Description |
|---|---|---|---|
| `path` | No | `.manta/manta.jsonl` | Path to the JSONL log to clear |

---

## Examples

**Clear the default log:**
```bash
mt clear
```

**Clear a specific log file:**
```bash
mt clear .manta/manta.jsonl
```

---

## Expected output

**Confirmed (the log had contents):**
```
Clear the entire log? [y/N] y
Log cleared.
Synced successfully.
```
Clearing also rebuilds (empties) the SQLite cache to match the now-empty log, which is why a sync line follows.

**Cancelled at the prompt:**
```
Clear the entire log? [y/N] N
Clear cancelled.
```

**Log was already empty:**
```
Log is already empty.
Already up to date; no new events to sync.
```

**No log file at the given path:**
```
No log file was found at <path>
```

---

## Notes

- The confirmation prompt only appears on an interactive terminal (a TTY). With piped or non-interactive input (tests, CI, scripts) there is nobody to answer, so the clear proceeds without prompting — be careful when scripting it.
- The prompt is only shown once Manta has confirmed the file exists and has content, so you are never asked to confirm a no-op.
- Only the file's contents are removed; the file itself stays in place.
- After clearing, the SQLite cache is emptied to match the log, so `mt view` will show no issues.
- `mt clear` takes a positional path, not a `--path` flag. Passing any flag fails with `'mt clear' does not take any flags.`
