# Installation & Setup

Manta is a locally stored issue tracker that syncs with your team through GitHub. Here's how to set it up:

## Requirements

- **Bun** - Manta runs on [Bun](https://bun.sh), not Node. Install it with:

  ```bash
  curl -fsSL https://bun.sh/install | bash
  ```

  Restart your shell, then verify:

  ```bash
  bun --version
  ```

## Installation

**Option 1 - Install from npm (recommended):**

```bash
bun install -g manta-it
```

**Option 2 - Install from source:**

```bash
git clone https://github.com/cse110-sp26-group03/cse110-sp26-group03.git
cd cse110-sp26-group03
bun install
bun link
```

Both options make the `mt` command available anywhere on your machine.

## First-time setup

Once installed, navigate to your project directory and run any `mt` command - Manta will automatically create a `.manta/` folder there to store your issues:

- `.manta/manta.jsonl` - the durable event log (source of truth)
- `.manta/manta.db` - a local SQLite cache for fast queries

**Commit `.manta/manta.jsonl` to your repo** so your team can sync issues via `git pull`. The `.db` file is local only and does not need to be committed.

### Verify it works

```bash
mt version
```

Available commands: `create`, `update`, `close`, `delete`, `view`, `sync`, `migrate`, `clear`. For full usage and flags, see the [User Guide](User-Guide).

## Troubleshooting

**`mt view` looks out of date after a `git pull`**
Run `mt sync` to rebuild the local cache from the event log. Any write command (`create`, `update`, `close`, `delete`) also triggers a sync automatically.

**`mt` command not found**
Make sure Bun's bin directory is on your PATH. Re-run the Bun installer or add `~/.bun/bin` to your shell's PATH manually.
