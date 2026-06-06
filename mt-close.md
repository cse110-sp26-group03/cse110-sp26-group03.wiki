## What it does

`mt close` marks the status of an existing issue to `closed`. It is equivalent to running `mt update manta-xxxx --status closed` but requires no flags, just the issue ID.
 
Manta automatically stamps `updatedAt` and `updatedBy` on the close event. The change is saved to both `.manta/manta.jsonl` (as an `issue.updated` event with `status: closed`) and `.manta/manta.db`.

---

## Usage

```
mt close <id>
```

> **Note:** `mt close` only accepts an ID. No other flags are accepted.

---

## Examples

**Close an issue using the full ID:**
```bash
mt close manta-h3kp
```

**Close an issue using the short ID:**
```bash
mt close h3kp
```

---

## Expected output

```
Closed issue manta-h3kp
```

---

## Notes

- Both the full ID (`manta-h3kp`) and the short suffix (`h3kp`) are accepted.
- Closing an issue does not delete it. The issue remains in the tracker with `status: closed`.
- Closed issues are hidden from `mt view` by default. Use `mt view --all` or `mt view --status closed` to see them.
- `updatedAt` and `updatedBy` are stamped automatically.
- To reopen a closed issue, use `mt update manta-xxxx --status open`.