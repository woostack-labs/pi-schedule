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
- Use Conventional Commit PR titles, such as `fix: clear stuck pending fires`. They appear in the
  release notes as written.
- Explain user-facing changes, compatibility and migration in the PR description.
