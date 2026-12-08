# AGENTS.md

Rules an AI agent (or a new contributor) follows in this repo.

[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): `type(scope)!: description` — `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. One commit per concern; stage files explicitly — never `git add .`.

Git-flow: work on `<kind>/<code>[-slug]` branches cut from the default branch and merged back through a pull request. Kinds: `feature bugfix hotfix release support chore docs refactor test ci perf`. This repo has no `develop` branch.

## Public repository

This repository is public.

- Never commit secrets, tokens, internal hostnames or infrastructure details.
- Never reference private repositories or internal planning, and never add staff contact data.
- README and docs speak to users of the product only.
- Write issues, pull requests and commits so they stand alone.
