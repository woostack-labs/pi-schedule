# Releasing

Pushing a `v*` tag runs [`release.yml`](https://github.com/woostack-labs/pi-schedule/blob/main/.github/workflows/release.yml).
It checks and packs the tagged commit, waits for approval, publishes to npm, and creates the
GitHub release from that version's `CHANGELOG.md` section, followed by GitHub's list of merged pull
requests.

## npm trusted publisher

On npmjs.com, **`@howarewoo/pi-schedule` → Settings → Trusted publishing** must name exactly this
GitHub Actions publisher, or publishing fails:

| Owner           | Repository    | Workflow      | Environment |
| --------------- | ------------- | ------------- | ----------- |
| `woostack-labs` | `pi-schedule` | `release.yml` | `npm`       |

**Owner steps before the next release** (delete each once done):

- Set this publisher, which had not been done on 9 December, and allow `npm publish` if npm asks.
  After the first release published this way, turn off token publishing on npm and revoke unused
  tokens.
- Add release maintainers back to the bypass list of the
  [`v*` tag ruleset](https://github.com/woostack-labs/pi-schedule/rules/27772683). It is empty, so
  GitHub rejects the tag push in step 4 for everyone.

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

1. On a branch from current `main`, set the version and list what was merged since the last release:

   ```sh
   npm version 0.2.0 --no-git-tag-version
   gh api repos/woostack-labs/pi-schedule/releases/generate-notes -f tag_name=v0.2.0 \
     -f target_commitish=main -f previous_tag_name=v0.1.0 --jq .body
   ```

2. Add a `## [0.2.0]` section to `CHANGELOG.md` by hand: what changed for users, which Pi versions
   work, and any steps to take. Don't list commits or pull requests. Move anything under
   `Unreleased` into it, and leave older sections alone.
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
