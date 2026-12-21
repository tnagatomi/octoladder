# Releasing

Operators reference the action by tag, so every release needs three things
on GitHub:

| Ref            | Example  | Who uses it                                    |
| -------------- | -------- | ---------------------------------------------- |
| `vX.Y.Z` tag   | `v1.7.0` | Operators pinning a commit SHA (`# v1.7.0` comment, the README default) or the version |
| `vX` major tag | `v1`     | Operators following `tnagatomi/octoladder@v1`  |
| GitHub Release | `v1.7.0` | Changelog for everyone                         |

Pushing the `vX.Y.Z` tag is the only manual step:
[`.github/workflows/release.yml`](../.github/workflows/release.yml) creates
the Release and moves the major tag.

## Versioning

Semantic versioning, judged from the operator's side:

- **Patch** (`v1.6.1`): bug fixes, no change to inputs, outputs or files.
- **Minor** (`v1.7.0`): new features or optional inputs; existing workflows keep working.
- **Major** (`v2.0.0`): anything that makes an operator change their workflow,
  config, or `data/state.json` by hand (removed/renamed inputs, new required
  inputs, a new Node runtime that drops older runners, incompatible state).

## Steps

1. Make sure everything for the release is merged into `main`, and that
   `dist/` was rebuilt with `npm run build:dist` (CI's `check-dist` enforces this).
2. Tag the head of `main` and push the tag:

   ```sh
   git switch main && git pull
   git tag -a v1.7.0 -m "v1.7.0"
   git push origin v1.7.0
   ```

3. Watch the **Release** workflow in the Actions tab. It:
   - fails if the tag is not on `main`, or if `dist/` does not match `src/`;
   - creates the GitHub Release with notes generated from the merged PRs
     (grouped by [`.github/release.yml`](../.github/release.yml); label a PR
     `skip-changelog` to leave it out);
   - moves `v1` to the new commit, only when the tag is the highest `v1.x.y`.
4. Optionally edit the Release on GitHub to add a short summary or upgrade
   notes above the generated list. For a major release, always write the
   upgrade steps there.
5. Update the README's workflow example to the new commit SHA and version
   comment (`uses: tnagatomi/octoladder@<sha> # v1.7.0`) in a small PR.
   A commit can't contain its own SHA, so this always lands after the tag.

## Starting a new major version

Nothing extra is needed: pushing `v2.0.0` creates `v2`. Leave `v1` where it
is so existing operators are not broken, and update the README's `uses:`
examples to `@v2`.

## If a step fails

- **Tag not on `main` / `dist` out of sync**: delete the tag
  (`git push origin :refs/tags/v1.7.0 && git tag -d v1.7.0`), fix `main`,
  and tag again.
- **Moving the major tag fails** (for example, GitHub refuses the update
  with the workflow token): move it by hand with your own credentials:

  ```sh
  git fetch --tags
  git tag -f v1 v1.7.0^{commit}
  git push -f origin v1
  ```

- **Release missing**: `gh release create v1.7.0 --verify-tag --title v1.7.0 --generate-notes`.
  Re-running the workflow is also safe: an existing Release is left alone.
