# Releasing

Pushing a `v*` tag runs [`release.yml`](https://github.com/woostack-labs/pi-schedule/blob/main/.github/workflows/release.yml).
It checks and packs the tagged commit, waits for approval, publishes to npm, and creates the
GitHub release from that version's `CHANGELOG.md` section.

## npm trusted publisher

On npmjs.com, **`@howarewoo/pi-schedule` → Settings → Trusted publishing** must name exactly this
GitHub Actions publisher, or publishing fails:

| Owner           | Repository    | Workflow      | Environment |
| --------------- | ------------- | ------------- | ----------- |
| `woostack-labs` | `pi-schedule` | `release.yml` | `npm`       |

**Owner step before the next release:** set this, and allow `npm publish` if npm asks which
actions to permit. On 9 December it had not been done since the repository moved to
`woostack-labs`. After the first release published this way, turn off token publishing on npm and
revoke unused tokens. Then delete this paragraph.

`npm whoami` does not test this setup. Publishing uses no npm token, and the workflow refuses one.

The GitHub `npm` environment must keep its required approval and its `v*` tag restriction. If it is
renamed or deleted, the next run creates a new one with no approval.

## Choose a version

- Before 1.0, use a patch for fixes and a minor for features or breaking changes. From 1.0 on,
  follow semantic versioning. Prerelease versions are rejected.
- Breaking means a change to what people rely on: the `schedule` tool arguments, the `/schedule`
  syntax, the fired message format (`customType: "pi-schedule"`) or saved session entries
  (`pi-schedule-state`).
- Before naming a newer tested Pi version in the README, try the tool, the command, session restore
  and delivery on it.

## Release

1. On a branch from current `main`, with full history and tags, set the version and draft the notes:

   ```sh
   npm version 0.2.0 --no-git-tag-version
   npm run changelog:generate -- --from v0.1.0   # the previous release tag
   ```

2. Edit the new `CHANGELOG.md` section for users: what changed, what breaks and how to migrate.
   Notes under `Unreleased` are copied into it, so clear them there. Leave older sections alone.
3. Open a pull request. CI runs every release check. Merge it after review.
4. Tag the merged commit. This starts a real release, so never push a tag as a test.

   ```sh
   git tag -a v0.2.0 -m "Release v0.2.0" <merged commit>
   git push origin v0.2.0
   ```

5. In the workflow run, confirm the commit is the one you reviewed, then approve the `npm`
   deployment. Passing checks do not replace that review.
6. Check the npm version and the GitHub release, then install it in a clean Pi and run `/schedule`.

## Recover from a bad release

Never move a release tag, reuse a published version, or bypass a failed integrity check.

- **Failed before npm:** if the cause is outside the repository, fix it and rerun the workflow. A
  rerun uses the code and workflow in the tag, so a fix that needs a commit needs a new version.
- **On npm, but no GitHub release:** rerun the workflow, or start **Release** by hand on the same
  tag. It skips npm when the published package is identical, and keeps an existing GitHub release.
- **Artifacts expired (after 7 days):** rerun all jobs, not only the failed ones.
- **The published package is wrong:** release a fixed version, then warn people off the bad one with
  `npm deprecate @howarewoo/pi-schedule@<version> "<reason>"`. Don't unpublish. People can
  [roll back](../README.md#update-or-roll-back) in the meantime.
