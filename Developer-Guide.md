Hi new dev! **Please read through the entire Developer Guide as well as look through the repository before you get started.**

Manta is a local SQLite-powered issue tracker for AI assisted SWE workflows. The core idea is that the CLI takes commands which store issues to a local SQLite database and logs those actions in a JSONL. This is the only file which is synced with GitHub, to allow for multi-person collaboration. See [[Architecture]] for more details. 

## Responsibility Distribution 

_subject to change_

### Frontend
- takes, parses, validates all commands 
- **fetches** from SQLite
- initializing, updating, uninstalling manta

### Backend
- **stores** to and **modifies** SQLite 
- modifies JSONL, github syncing (replay)
- migration from beads

### CI/CD (DevOps)
- linter, styling, CI tests
- unit, e2e testing
- npm releases, changelog

## How to Contribute

**REVIEW ENTIRE CONTRIBUTION GUIDE `CONTRIBUTING.md` FOR FORMATTING AND TEMPLATES**

Please review the entire contribution guide, but here are a few key conventions that **must** be adhered to:

1. Commits _must_ follow the format of `type: short description` where `<type>!`, `feat`, `fix` will automatically trigger a release. See the contribution guide for other allowed types. 
2. Branches must follow the naming convention of `type/short-description`. All commits must be made through a branch and PR'd to main. _no direct commits to main!_
3. All code must be commented and annotated with JSDocs and appropriate comments/documentation as needed. Use other files as reference.
4. All ADRs must follow the template in `CONTRIBUTING.md` and be descriptive.
5. We use GitHub Issues to track team responsibilities. Follow the template found in `CONTRIBUTING.md` when creating issues. Make sure to mark issues as closed when completed and delete branches after merging. 

### All changes must go through the following workflow:

Related Issue (create one if DNE) -> Create Working Branch -> Make Commits Following Guidelines -> PR -> Pass ALL CI Tests -> Human Review + Approval -> Merge -> CD Passes (check Actions, CHANGELOG + npm release if applicable) -> Delete Branch

**READ THE REST OF THE DEV GUIDE BEFORE STARTING!!!**

## Team Culture

We value communication and collaboration, and want to hear from everyone on the team. If there is anything you are confused, concerned, or curious about, bring it up in any team meeting or in Slack, or even directly reach out to someone for help! We are here to work together to make something we can all feel proud of. ⭐ 

