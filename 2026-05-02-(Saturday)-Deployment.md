## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9863

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/9809

### Observations

### Timeline

(2026-05-01)

- 14:52 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9989)

(2026-05-02)

- 23:29 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/95410)
- 23:37 - Deploy step completes
- 23:39 - Data migration begins
- 23:39 - Data migration completes
- 23:42 - Load tests pass
- 23:43 - Read-only smoketests pass

(2026-05-03)

- 00:01 - Wait for color switch step reached and manually approved
- 00:03 - Switched colors
- 00:04 - Cleanup step completes