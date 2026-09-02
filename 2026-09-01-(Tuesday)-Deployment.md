## General Notes

This deployment contains a hotfix from Gunnison. See the [bug fix](#bug-fixes) below.

### Feature Stories

None

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10389

### Observations

### Timeline

(2026-09-01)

- 16:22 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10405)

(2026-09-02)

- 00:02 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/102509)
- 00:10 - Deploy step completes
- 00:15 - Load tests pass
- 00:15 - Read-only smoketests pass
- 00:20 - Wait for color switch step reached
- 00:22 - Wait for color switch step manually approved
- 00:27 - Switched colors
- 00:28 - Cleanup step completes