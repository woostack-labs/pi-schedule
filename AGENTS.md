# Contributing

## Run and check

```sh
npm ci --ignore-scripts
npm run check          # lint, formatting, types and tests
npm run test:package   # pack, install in a temporary directory and load in the pinned Pi
```

`npm run lint:fix` and `npm run format` fix most lint and formatting failures. To try your checkout
in Pi without installing it, run `pi -e /absolute/path/to/pi-schedule/index.ts`.

## Pull requests

- Do not edit `CHANGELOG.md` in ordinary PRs. Notes are written in release PRs, and past entries
  stay unchanged. See [the release guide](docs/releases.md).
- Use Conventional Commit PR titles: `type(optional-scope)!: description`. Allowed types:
  `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `build`, `ci`, `chore`, `revert`, `style`.
  Examples: `feat(schedule): add pause action`, `fix: clear stuck pending fires`,
  `feat!: change fired message format`.
- Explain user-facing changes, compatibility and migration in the PR description. Mark breaking
  changes with `!` and include `BREAKING CHANGE:` guidance in the commit body when merging.
- Maintainers squash, and confirm the final commit title and body: a valid PR title alone does not
  guarantee a conventional commit on `main`.
