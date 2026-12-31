# Contributing to nexline

## Branches
- `Main`: it holds final releases only. Only Franz merges on it
- `develop`: it is where finish works are kept. I merge my PRs here
- Short lived branches are created to work on a specific task.

## Branch names
Use a prefix followed by lowercase words joined with dashes:
- `feature/...` for somrthing new
- `fix/...` for a fix
- `docs/...`for documentation
- `chore/...` for maintenance

Examples:
- `fix/sync-live-frontend`
- `docs/pr-template`
- `chore/secrets-cleanup`

## Commits
Start each message with a type, then a short description. One change per commit
- `feat: add request form`
- `fix: stop form sending empty reports`
- `docs: write README`
- `chore: add gitignore`
- `refacror: move styles into style.css`

## Pull requests
- Always open the PR into `develop`, never into `main`.
- Fill in the PR template
- Keep PRs small, so they are east to review

## Staying up to date
If `develop` has moved on while I work on a branch,I bring it in:
```
git switch develop
git pull
git switch my-branch
git merge develop
```
## Never
- Push straight to `main` or `develop`.
- Commit secrets, passwords or real people's data.
- Reuse a branch that has already been merged.