## What it does

Shows how to use Manta.

With no argument, `mt help` prints an overview: the usage line, every command grouped by purpose, and a note on flag aliases. With a command name, it opens that command's wiki page in your default browser (and prints the URL as a fallback in case the browser can't be launched).

---

## Usage

```
mt help [command]
```

`mt help` takes an optional command name and **no flags**. The command name, if given, must be a real Manta command.

| Argument | Required | Description |
|---|---|---|
| `command` | No | A command to open the wiki page for (e.g. `view`, `create`, `sync`) |

---

## Examples

**Show the general overview:**
```bash
mt help
```

**Open the wiki page for a specific command:**
```bash
mt help view
mt help create
mt help migrate
```

---

## Expected output

**`mt help` (overview):**
```
Manta (mt) — a git-native issue tracker that lives in your repo.

Usage:
  mt <command> [arguments] [flags]

Issue commands:
  create <title>           Create a new issue
                           flags: --title/--t, --desc/--d, --priority/--p, --status/--s, --type, --assignee/--a
  update <id>              Change one or more fields (same flags as create)
  close  <id>              Mark an issue as closed
  delete <id>              Permanently delete an issue (asks to confirm)
  view   [id]              List issues, or show one in detail
                           filters: --status/--s, --priority/--p, --type, --assignee/--a, --createdBy/--cb, --all

Repo commands:
  init                     Set up Manta in the current repo (.manta/ + git merge rule)
  sync                     Rebuild the local cache from the shared log (run after a git pull)
  migrate <path_to_jsonl>  Import issues from a Beads JSONL export
  clear  [path_to_jsonl]   Erase every issue from the log (asks to confirm)

Other:
  version                  Print the installed Manta version
  help [command]           Show this help, or open the wiki page for a command

Flags have a long form and most have a short alias — e.g. --priority and --p
are the same flag. Both use --. --type and --all have no short form.

Run 'mt help <command>' to open its documentation in the wiki.
```

**`mt help view` (opens the wiki page):**
```
Opening the wiki page for 'mt view' in your browser.
If it doesn't open, visit: https://github.com/cse110-sp26-group03/cse110-sp26-group03/wiki/mt-view
```

**Unknown command:**
```
Unknown command 'foo'.

Run 'mt help' for general help, or 'mt help <cmd>' where <cmd> is one of the following:
create, update, close, delete, version, view, sync, init, migrate, clear, help
```

---

## Notes

- `mt help <command>` opens `https://.../wiki/mt-<command>` in your default browser (`start` on Windows, `open` on macOS, `xdg-open` elsewhere). The browser launches as a detached process, so `mt` exits immediately. If no browser can be opened, the printed URL is the fallback.
- The command name is validated against the known command list, so `mt help notacommand` errors out instead of opening a dead link.
- `mt help` takes only a command name — no flags. You can request help for one command at a time.
- `mt --help` is not supported; use the `mt help` subcommand.
