## What it does

Sets up Manta in the current repository. Run it once per repo.

`mt init` does three things:

1. **Creates the `.manta/` directory** (if it isn't there already).
2. **Adds a merge rule to `.gitattributes`** — the line `.manta/manta.jsonl merge=union`. This tells git to *union-merge* the event log, so when you and a teammate both add issues, a `git pull` appends both sets of events instead of producing a merge conflict.
3. **Writes `AGENT.md`** to the project root — the guide that tells AI agents how to use Manta — but only if no `AGENT.md` already exists, so it never overwrites yours.

It then reminds you to run one manual git step (see below). After init, `.manta/` holds your data: `manta.jsonl` (the append-only event log, committed to git) and `manta.db` (the local SQLite cache, gitignored and rebuilt on demand).

---

## Usage

```
mt init
```

`mt init` takes no positional arguments and no flags. Passing anything is an error.

---

## Examples

```bash
mt init
```

A typical first-time setup in a repo:

```bash
mt init
git config pull.rebase false
```

---

## Expected output

**First run (fresh repo):**
```
Manta initialized.
Run this once in your repo to enable merge support:
  git config pull.rebase false
```

**Run again after already initializing:**
```
Manta is already initialized in this repository.
```

**When given unexpected arguments:**
```
Unexpected argument(s) detected - 'mt init' should be called with no arguments.
```

---

## Notes

- **You must run `git config pull.rebase false` yourself.** `mt init` only prints the reminder — it does not run it. This is needed so the `merge=union` rule actually applies on `git pull` (rebasing would replay commits one at a time and bypass the union merge).
- **What marks a repo as initialized is the `.gitattributes` line, not the `.manta/` folder.** The `.manta/` directory is created automatically the first time any `mt` command touches storage, so its presence doesn't mean init has run. That's why re-running `mt init` is detected via `.gitattributes` and is safe — it's a no-op once the merge rule is present.
- `AGENT.md` is only written if one doesn't already exist, so a customized `AGENT.md` won't be clobbered by re-running init.
- If `.gitattributes` already exists, the merge rule is appended (with a newline added first if the file didn't end in one) rather than replacing the file.
- `mt init` does not create `manta.jsonl` — the log file appears on your first write (e.g. `mt create`). The SQLite cache `manta.db` is created automatically when storage is first accessed.
