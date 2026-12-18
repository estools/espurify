# Release Process

This package is released through a hardened, tokenless pipeline:
[release-please](https://github.com/googleapis/release-please) for versioning,
[npm trusted publishing](https://docs.npmjs.com/trusted-publishers/) (OIDC) for authentication, and
[staged publishing](https://docs.npmjs.com/staged-publishing/) for the final approval gate.
**No long-lived npm tokens exist locally or in CI.** Never run `npm publish` locally.

## Day-to-day development

- Use Conventional Commits. When releasable commits (`fix:`, `feat:`, breaking changes)
  land on `main`, release-please automatically creates or updates a release PR
  titled `chore(main): release X.Y.Z`.
- The version is derived from commits: `fix:` → patch, `feat:` → minor,
  `feat!:` / `BREAKING CHANGE:` → major. To force a specific version, add a
  `Release-As: x.y.z` footer to a commit (an empty commit works):

  ```bash
  git commit --allow-empty -m "chore: release" -m "Release-As: 3.2.1"
  ```

## Releasing

1. **Review and merge the release PR** (version bump + CHANGELOG).
   Note: CI does not run on release PRs (a GITHUB_TOKEN limitation) — this is
   acceptable because the publish job lints and tests everything before publishing.
2. **Approve the `npm` environment deployment** (Actions → the waiting Release run → Review deployments).
3. The publish job checks out the release tag, runs `npm test`, lists the
   package contents (`npm pack --dry-run`) and runs `npm stage publish`. release-please creates the GitHub Release and tag.
   The package is now *staged* on npm — not yet public.
4. **Inspect and approve the staged package** (requires 2FA):

   ```bash
   npm stage list espurify
   npm stage view <stage-id>
   npm stage download <stage-id>   # optional: inspect the tarball
   npm stage approve <stage-id>
   ```

   npm scans the staged package first; approval is rejected until the scan
   has finished (`npm stage view` shows the status), so wait and retry.
   CLI access requires `npm login` first (a 2-hour session; long-lived tokens
   no longer exist). Alternatively, approve on npmjs.com → Staged Packages.
5. **Verify**: the provenance section appears on the npm package page, and
   `npm audit signatures` reports a verified attestation in a consumer project.

## Changing workflows

Actions are referenced by tag in the workflows, and the commits that actually
run are pinned in `.github/workflows/actions.lock`
([workflow lockfile](https://github.com/github/gh-actions-lock)). The
repository policy "Require lockfile" refuses to start a workflow that uses an
action missing from the lockfile.

- After adding a workflow or changing any `uses:` line, regenerate the lockfile
  and commit it together with the workflow change:

  ```bash
  gh actions-lock            # update .github/workflows/actions.lock
  git diff                   # always read the diff of workflows and actions.lock
  gh actions-lock --verify
  ```

- Dependabot updates the workflow and the lockfile in the same PR.
- Never delete or hand-edit the lockfile to silence an error.

## Precautions

- **Do not sign in to npm with a recovery code before a release.** npm blocks
  publishing (including staged approval) for 72 hours after a recovery-code
  sign-in. Keep a second security key or passkey registered instead.

## Recovery

- **Publish job failed after the GitHub Release was created**: fix the workflow
  on `main`, then re-run via Actions → Release → Run workflow (`workflow_dispatch`)
  with the release tag (e.g. `v3.2.1`) as input. Re-running the failed job would
  reuse the old workflow definition, so use the manual dispatch instead.
  The dispatch uses the workflow from `main` but builds and publishes the code
  at the given tag, so a fix that must be in the package itself needs a new
  release instead.
- **Bad staged package**: `npm stage reject <stage-id>`. The GitHub Release and
  tag already exist and are immutable — accept the version gap and release the
  next number.
- **Published by mistake**: `npm deprecate` the version and release a fixed one.
  Do not count on `npm unpublish`: npm refuses it for packages that other
  packages depend on, which is the case for espurify.

## Configuration map

| Where | What |
|-------|------|
| `.github/workflows/release.yml` | release-please job + publish job (environment `npm`, OIDC, `npm stage publish`). Uses Node.js 26 and its bundled npm (no reinstall), with caching disabled |
| `.github/workflows/actions.lock` / `.github/workflows/actions-lock.yml` | workflow lockfile pinning every action to a commit, and the CI job that verifies it |
| `release-please-config.json` / `.release-please-manifest.json` | release-please manifest-mode configuration (`include-component-in-tag: false` keeps `vX.Y.Z` tags) |
| npm package settings | Trusted Publisher: repo `estools/espurify`, workflow `release.yml`, environment `npm`, allowed action `npm stage publish` only. Publishing access: 2FA required, tokens disallowed |
| GitHub repo settings | Environment `npm` (required reviewer, deployment branch `main`), immutable releases enabled, read-only default workflow permissions, Actions policy "Require lockfile" active, squash merge with PR title and description as the commit message |
