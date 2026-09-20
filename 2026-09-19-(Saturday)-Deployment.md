## General Notes

This deployment contains the latest assortment of work from Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10390

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10377
- https://github.com/ustaxcourt/ef-cms/issues/10370

### Observations

### Timeline

(2026-09-18)

- 15:22 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10441)

(2026-09-19)

- 23:14 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/103519)
- 23:32 - Deploy step completes
- 23:35 - Entity validation begins
- 23:37 - Read-only smoketests pass
- 23:37 - Load tests pass

(2026-09-20)

- 00:00 - Entity validation completes
- 00:03 - Wait for color switch step reached and manually approved
- 00:07 - Switched colors
- 00:08 - Cleanup step completes