## Manta (`mt`)

Manta is a git-native issue tracker that lives inside your repo. Issues are stored as a plain event log under `.manta/` and committed alongside your code, so your whole team shares the same issues through normal `git pull` / `git push` — no separate server or account needed.

Every command is run through the `mt` CLI:

```
mt <command> [arguments] [flags]
```

New here? Jump to the [Quick Start](#quick-start), then skim the [Command Cheatsheet](#command-cheatsheet). Click any command name for its full page.

---

## Quick Start

```bash
mt init                       # set up Manta in this repo (run once)
git config pull.rebase false  # one-time git setting init reminds you about

mt create "My first issue"    # create an issue → prints its ID, e.g. manta-h3kp
mt view                       # see all your issues
mt update h3kp --status in_progress
mt close h3kp                 # done!
```

That's the whole loop: **create → view → update → close**.

---

## Command Cheatsheet

| Command | Type | What it does | Example |
| --- | --- | --- | --- |
| [`mt init`](mt-init) | setup | Set up Manta in the current repo (run once) | `mt init` |
| [`mt create`](mt-create) | write | Create a new issue | `mt create "Fix login bug" --priority p1 --type bug` |
| [`mt view`](mt-view) | read | List issues, or show one in detail | `mt view --status open` |
| [`mt update`](mt-update) | write | Change one or more fields on an issue | `mt update h3kp --status in_progress` |
| [`mt close`](mt-close) | write | Mark an issue as closed | `mt close h3kp` |
| [`mt delete`](mt-delete) | write | Permanently delete an issue (asks to confirm) | `mt delete h3kp` |
| [`mt sync`](mt-sync) | utility | Refresh the local cache from the log (after a `git pull`) | `mt sync` |
| [`mt migrate`](mt-migrate) | utility | Import issues from a Beads JSONL export | `mt migrate ./beads.jsonl` |
| [`mt clear`](mt-clear) | utility | Erase **every** issue from the log (asks to confirm) | `mt clear` |
| [`mt version`](mt-version) | info | Print the installed Manta version | `mt version` |
| [`mt help`](mt-help) | info | Show help, or open a command's wiki page | `mt help create` |

---

## Good to know

- **Issue IDs look like `manta-h3kp`.** Anywhere an ID is expected, you can use the full ID or just the short suffix (`h3kp`) — Manta adds the `manta-` prefix for you.
- **Most flags have a short alias, and both use two dashes.** For example `--priority` and `--p` are the same flag. `--type` and `--all` have no short form. (See any command page for its flag table.)
- **Quotes around values are optional.** `mt create Fix the bug` and `mt create "Fix the bug"` do the same thing — but quoting is clearer when a value has spaces.
- **Your data lives in `.manta/`:**
  - `manta.jsonl` — the append-only event log. This is the source of truth and is committed to git.
  - `manta.db` — a local SQLite cache for fast reads. It's gitignored and rebuilt automatically, so it's safe to delete.
- **After a `git pull`,** your teammates' new issues land in the log automatically. Read and write commands sync the cache for you, so `mt view` is always current — run [`mt sync`](mt-sync) only if you want to refresh without making a change.
- **Need a refresher in the terminal?** Run `mt help` for the full command list, or `mt help <command>` to open that command's page here in the wiki.
