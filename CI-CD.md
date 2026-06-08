## CI 

Our repo goes through a series of tests, linters, stylers, and documentation steps before getting merged into main. With over 10 collaborators making changes to a repo, our first priority was making sure that bugged code is not being pushed, the code is styled the same across files, and that everything is documented.

### Prettier
We are using prettier to style all our JS code at every push and pull request to main. See ```.prettierrc``` for our prettier settings.

### E2E and Unit Tests
We wrote an extensive set of tests across our frontend and backend scripts, all in the tests/ directory. On every push and pull request to main, our entire test suite gets called to ensure all tests still pass before committing changes to main.

### Linter
We are using ESLint as our codebase linter. On every push and pull request to main, our linter gets called to ensure no bugs are in the JS code. Configuration for ESLint cant be found at ```eslint.config.js```

### JSDoc
We are using JSDoc to annotate our JS files and automatically generate HTML documentation websites to make it as easy as possible for our devs and new devs to understand our codebase. Configurations can be found in ```jsdoc.json```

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

### semantic-release-bot

semantic-release-bot is a Github App (a bot account) that handles automatically updating the npm publish, versioning, and changelog. 

The workflow is as follows:

1. Workflow triggers on merge to main, commit messages analyzed
2. detects `feat`, `fix`, or `<type>!` (breaking change), calculates new version
3. uses `NPM_TOKEN` to publish new version to npm
4. commit back version bump + changelog entry using `RELEASE_APP_ID` & `RELEASE_APP_PRIVATE_KEY` _(note: app bypass rules allow direct commit to main w/o PR)_
5. create GitHub release 
