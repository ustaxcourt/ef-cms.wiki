## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10076
- https://github.com/ustaxcourt/ef-cms/issues/9726
- https://github.com/ustaxcourt/ef-cms/issues/9607

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10144

### Observations

### Timeline

(2026-07-31)

- 16:14 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10313)

(2026-08-02)

- 00:06 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/100677)
- 00:15 - Deploy step completes
- 00:17 - Data migration begins
- 00:18 - Data migration completes
- 00:19 - Entity validation begins
- 00:21 - Load tests pass
- 00:21 - Read-only smoketests pass
- 00:50 - Entity validation completes
- 00:52 - Wait for color switch step reached
- 01:00 - Wait for color switch step approved
- 01:04 - Switched colors
- 01:05 - Cleanup step completes