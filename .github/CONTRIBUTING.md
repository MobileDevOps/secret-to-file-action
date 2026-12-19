# Contributing to Secret to File

Thank you for your interest in contributing! Please follow the [code of conduct](CODE_OF_CONDUCT.md).

## Development setup

You need the Node.js version from `.nvmrc`.

1. Fork and clone the repository
2. Create a branch: `git checkout -b feat/my-feature`
3. Install the dependencies: `npm ci`
4. Run lint, type check, tests and build: `npm run all`

`npm run format` fixes the formatting.

## The `dist` folder

GitHub runs the action from the committed bundles in `dist/`, not from `src/`. After a change in `src/` or a dependency update, run `npm run build` and commit the result. The CI fails if `dist/` is out of date. This also applies to Dependabot pull requests.

## Pull requests

1. Make sure `npm run all` passes
2. Add your change to `CHANGELOG.md` under `[Unreleased]`
3. Open a pull request against `main` with a descriptive title

Renaming an input or output, or making a check stricter, is a breaking change. Please open an issue first.

Use [Conventional Commits](https://www.conventionalcommits.org) for commit messages, for example `feat:`, `fix:`, `docs:` or `chore:`.

## Releases

Maintainers create a release like this:

1. Move the `[Unreleased]` entries in `CHANGELOG.md` to the new version and set the same version in `package.json` and `package-lock.json`
2. Create a GitHub release with a new tag, for example `v2.1.0`
3. Move the major tag, so that users of `@v2` get the release: `git tag -f v2 v2.1.0 && git push -f origin v2`
