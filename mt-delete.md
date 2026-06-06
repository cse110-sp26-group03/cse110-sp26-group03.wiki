## What it does

`mt delete` permanently deletes an issue from Manta. The issue is removed from both `.manta/manta.jsonl` (an `issue.deleted` event is appended) and `.manta/manta.db` (the row is removed from SQLite).
 
In the interactive terminal, Manta will ask for confirmation before deleting.

> **Warning:** Deletion is permanent and cannot be undone.

---

## Usage

```
mt delete <id>
```

> **Note:** `mt delete` only accepts an ID. No other flags are accepted.

---

## Examples

**Delete an issue using the full ID:**
```bash
mt delete manta-h3kp
```

**Delete an issue using the short ID:**
```bash
mt delete h3kp
```

---

## Expected output

**Confirmed:**
```
Delete issue manta-h3kp? [y/N] y
Deleted issue manta-h3kp
```

**Cancelled:**
```
Delete issue manta-h3kp? [y/N] N
Deletion cancelled.
```

---

## Notes

- Both the full ID (`manta-h3kp`) and the short suffix (`h3kp`) are accepted.
- The confirmation prompt only appears on an interactive terminal. In CI or piped environments, the deletion proceeds automatically.
- Deletion is permanent. The issue cannot be recovered after deletion.
- If the issue ID does not exist, Manta will print an error and exit without prompting:

  ```
  Cannot delete issue "manta-h3kp": no issue with that ID exists.
  ```
- To hide an issue without deleting it, use `mt close` instead.