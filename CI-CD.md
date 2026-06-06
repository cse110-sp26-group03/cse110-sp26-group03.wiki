## CI 

### prettier

### e2e and unit tests

### linter, etc

## CD

### Versioning

Manta's versioning is automated via the semantic-release-bot. 

Upon committing to the repository, regardless of your branch, commit messages following the Conventional Commits format will be read, analyzed, and remembered as part of the semantic-release workflow until the changes are pushed or merged into `main`. 

The commit types are as follows:

| Type | Purpose | Version Bump |
|---|---|---|
| `feat` | New feature | Minor |
| `fix` | Bug fix | Patch |
| `docs` | Documentation | None | 
| `test` | Tests | None |
| `style` | Styling/UI-only changes | None |
| `refactor` | Code cleanup without behavior changes | None |
| `chore` | Tooling/configuration | None |

When a commit message contains a type that warrants a version bump, it will be updated in the style of Semantic Versioning (MAJOR.MINOR.PATCH).

Upon pushes/merges to `main`, the versioning will be bumped in GitHub Tags, `package.json`, and in `CHANGELOG.md`. Types not warranting version bumps will not update the version, but will be added to the changelog upon a push/merge that bumps the version.

In any case, you may need to understand how the GitHub App communicates with semantic-release-bot. 

Holistically, GitHub generates a secret token which is passed between the App and semantic-release-bot that allows the app to bypass the ruleset in `main` and to push changelog and version updates straight to `main` on the bot's behalf.

### automatic publishes 

any layout, just ideas. make sure to go over each as if you're onboarding a new dev.