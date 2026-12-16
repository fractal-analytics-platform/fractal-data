# Development

## Pre-commit

In your local folder, create a file `.git/hooks/pre-commit` with the following content

```bash
#!/bin/bash
npm run pre-commit
RESULT=$?
[ $RESULT -ne 0 ] && exit 1
exit 0
```

and make this file executable (`chmod +x .git/hooks/pre-commit`).

In this way, `npm run pre-commit` will run before every commit. This script is defined in `package.json`, and points to [`lint-staged`](https://github.com/okonet/lint-staged). The configuration is written in `.lintstagedrc.json`, and it lists the checks to perform on each kind of file (e.g. `eslint` and then `prettier`).

## Release

Steps to release a new fractal-data version:

- Update `CHANGELOG.md` on main branch, replacing the "Unreleased" temporary title with the desidered version number
- Commit the changes
- Execute npm version <major|minor|patch>
- Execute git push origin main
- Execute git push origin <new-version-tag>
- Update the GitHub release page with the information from `CHANGELOG.md`

> NOTE: Pushing a new version tag (like v0.6.3) triggers a dedicated [GitHub action](https://github.com/fractal-analytics-platform/fractal-data/blob/main/.github/workflows/github_release.yaml), which also creates build artifacts and attaches them to the GitHub release.
