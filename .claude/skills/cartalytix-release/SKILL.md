---
name: cartalytix-release
description: Use when preparing, publishing or verifying a Cartalytix version or GitHub release.
---

# Prepare and verify one release

Read the Release section in README and `.github/workflows/release.yml`. Determine requested scope (prepare, publish or verify) and version. For an unspecified version recommend a SemVer increment based on changes since the last published tag and clarify. Check working tree, remote, current branch, fresh remote main and existing local and remote tags. Protect unrelated changes. Verify-only work does not mutate anything.

1. Normal work targets `develop`. Prepare on the agreed base and publish stable releases from verified remote `main` per README. For divergent local branches, isolate preparation from the verified remote base. Compare feature commits, final files and tests to catch squashes or reversions. If feature work is missing, identify it. Never silently merge, reset divergent branches or publish a feature branch.
2. Set X.Y.Z in `backend/pyproject.toml`, run `uv lock` and `uv lock --check` from backend, verify the cartalytix entry in uv.lock. From frontend run `npm version X.Y.Z --no-git-tag-version --ignore-scripts` using the actual version. Check package.json and both root versions in package-lock.json. Inspect the diff for unexpected dependency changes.
3. Run both sides of `cartalytix-test`. Check the dependency scan for this revision separately when required. For version-only changes verify metadata and locks directly. If a commit is requested, follow `cartalytix-commit` and use `chore(release): prepare vX.Y.Z`. The separate tag is `vX.Y.Z`. Preparation alone leaves publication untouched.
4. For authorized publication, complete the agreed integration and push of the release commit, verify checks and resolve the remote branch SHA again. Require the exact tested commit. Compare local and remote `vX.Y.Z` tags by peeled commit. Stop on conflict. For a matching remote tag inspect the existing run. Otherwise reuse a matching local tag or create it at the tested SHA and push just that tag. Never move a tag.
5. Follow the Release workflow for that tag and SHA through version verification, CI, backend and frontend GHCR builds (version and latest), then the GitHub release with generated notes. Verify both image digests and revision labels, tag SHA and notes. Link the run and release. On partial failure check each image independently. Retry only authorized failed or cancelled jobs on the original SHA after checking that no newer latest would be overwritten. Deployment is separate.
