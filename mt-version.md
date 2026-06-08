## What it does

Prints the installed version of Manta.

`mt version` reads the `version` field from Manta's `package.json` and prints it. It's a quick way to confirm which release you're running. The version follows [SemVer](https://semver.org/) and is managed by the changelog pipeline (see ADR versioning-001).

---

## Usage

```
mt version
```

`mt version` takes no positional arguments and no flags. Passing anything is an error.

> **Note:** `mt --version` is not supported. Use the `mt version` subcommand.

---

## Examples

```bash
mt version
```

---

## Expected output

```
1.9.0
```

**When given unexpected arguments:**
```
Unexpected argument(s) detected - 'mt version' should be called with no arguments.
```

---

## Notes

- The version is read from `package.json` at runtime, so it always matches the installed build.
- `mt version` is a subcommand, not a flag — `mt --version` and `mt -v` are not recognized.
- The exact number shown depends on the version you have installed; `1.9.0` above is just an example.
