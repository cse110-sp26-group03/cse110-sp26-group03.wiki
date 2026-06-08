## How to Use Manta with an AI Agent (claude, copilot, etc)

Manta is designed to work naturally alongside AI agents like Claude Code, Cursor, Copilot, and etc. Since all issue data lives locally in your repo under `.manta/`, an agent can read and act on issues without any extra setup or integration.
 
Think of Manta as a tool that helps you manage issues without having to remember every command yourself. Just tell your agent what you need explicitly and it will run the right `mt` command for you.

---

## How it works

The workflow is simple:

1. **Tell your agent what you need:** you can ask it to create, update, view, or close issues
2. **The agent runs the right Manta command:** for example, telling your agent "create me an issue called 'Fix frontend bug' with priority p1 and assignee Katie" will have it run:
   ```bash
   mt create "Fix frontend bug" --priority p1 --assignee Katie
   ```
3. **The agent works on the issue:** updating status along the way using `mt update`
4. **The agent closes the issue** when the work is done using `mt close`
5. **You review the work** before merging

No accounts, external services, or extra configuration are required. Everything the agent needs is already in Manta's repo.

---

## Before you start

Make sure Manta is set up in your repo:

```bash
mt init
```

This creates the `.manta/` folder and configures git to handle JSONL merges correctly. Run it once per repo.

---

## Recommended workflow

### 1. Ask your agent to create issues

You can ask your agent to create issues on your behalf:

> "Create me an issue called 'My Issue 1' with priority 5 and assignee Katie"

The agent will run:

```bash
mt create "My Issue 1" --priority p5 --assignee Katie"
```

Or you can create issues yourself directly:

```bash
mt create "Add e2e tests" --priority p1 --type task --desc "Add end-to-end tests for core CLI commands: create, update, close, delete, and view"
```

A good issue has:
- A clear, specific title
- A description that explains what needs to be done and why
- A priority so the agent knows what to work on first
- A type so the agent understands the nature of the work

### 2. Start the agent session

At the start of a session, have your agent run:

```bash
mt view
```

This gives the agent an instant snapshot of all open issues sorted by priority. The agent should always do this first before starting any work.

### 3. The agent picks up an issue

The agent should mark an issue as in progress before starting work, so you can see what's being worked on:

```bash
mt update manta-xxxx --status in_progress
```

### 4. The agent works on the issue

While working, the agent can update the issue description to leave notes:

```bash
mt update manta-xxxx --desc "Added e2e tests for create and update. Working on close, delete, and view"
```

If the agent gets blocked, it should update the status rather than proceeding with assumptions:

```bash
mt update manta-xxxx --status blocked --desc "blocked: need clarification on whether e2e tests should cover error cases"
```

### 5. The agent closes the issue

When the work is done:

```bash
mt close manta-xxxx
```

### 6. You review and sync

After the agent session, run `mt view` to check the current state of issues. If you pulled from git, run:

```bash
mt sync
```

This rebuilds your local SQLite cache to reflect any changes your teammates pushed.

---

## Viewing issues

```bash
mt view                        # all open issues
mt view manta-xxxx             # full detail of one issue
mt view --status in_progress   # filter by status
mt view --priority p1          # filter by priority
mt view --assignee kngo        # filter by assignee
mt view --all                  # include closed issues
```

Use left/right arrow keys to navigate pages. Press ESC to exit.

---

## Tips for working with agents

**Agents can create issues on your instruction.** Just tell your agent what you need. For example, "create me an issue called 'My Issue 1' with priority 5 and assignee Katie" will run the correct `mt create` command for you. Manta is a tool to help you manage issues without having to remember every command yourself.

**Write descriptive issues.** Agents work best when issues have a clear title, a description that explains the context, and a defined scope. Vague issues lead to agents making assumptions.

**One issue at a time.** Unless you explicitly tell your agent to work on multiple issues, it should only work on one at a time to avoid conflicts.

**Review before closing.** If the issue involved significant code changes, review the agent's work before running `mt close`. You can always reopen an issue with `mt update manta-xxxx --status open`.

**Use caution when deleting issues.** Deletion is permanent. Only run `mt delete` yourself when you're sure the issue is no longer needed, or explicitly ask your agent to delete a specific issue.

Your issue history lives in git. Since `.manta/manta.jsonl` is committed alongside your code, every create, update, and close is tracked just like any other change. Your agent always has the full context of what has been done.

---

## Where the data lives

```
.manta/
├── manta.jsonl    ← every event ever recorded, committed to git
└── manta.db       ← local SQLite cache for fast queries, gitignored
```

Your agent can read `.manta/manta.jsonl` directly to inspect the raw event history if needed. Each line is a JSON object describing one event (create, update, or delete).

---

## Related pages

- [mt init](mt-init) — set up Manta in your repo for the first time
- [mt create](mt-create) — create a new issue
- [mt update](mt-update) — update an existing issue
- [mt close](mt-close) — close an issue
- [mt delete](mt-delete) — delete an issue
- [mt view](mt-view) — list or view issues
- [mt sync](mt-sync) — sync your local cache after a git pull
