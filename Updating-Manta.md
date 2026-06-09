# How to update Manta to new releases

Manta is published to npm as [`manta-it`](https://www.npmjs.com/package/manta-it). Updating is a single command -- the same one you used to install it.

## Check your current version

```bash
mt version
```

## Update to the latest release

```bash
bun install -g manta-it
```


Run `mt version` again to confirm the new version is active.

## What changes between releases

Manta uses [semantic versioning](https://semver.org/):

- **Patch** (1.x.**y**) -- bug fixes
- **Minor** (1.**x**.0) -- new commands or flags, backwards compatible
- **Major** (**x**.0.0) -- incompatible API changes

See exactly what changed in the [CHANGELOG](../CHANGELOG.md) or on the [GitHub Releases page](https://github.com/cse110-sp26-group03/cse110-sp26-group03/releases).

