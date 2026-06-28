## General Notes
This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories
- https://github.com/ustaxcourt/ef-cms/issues/9009
- https://github.com/ustaxcourt/ef-cms/issues/10015
- https://github.com/ustaxcourt/ef-cms/issues/9584

### Bug Fixes
- https://github.com/ustaxcourt/ef-cms/issues/9915

### Observations

### Timeline

(2026-06-26)

- 14:37 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10211)

(2026-06-27)

- 23:24 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/98596)
- 23:31 - Deploy step completes
- 23:32 - Data migration begins
- 23:33 - Data migration completes
- 23:35 - Entity validation begins
- 23:36 - Read-only smoketests pass
- 23:36 - Load tests pass

(2026-06-28)

- 00:04 - Entity validation completes
- 00:05 - Wait for color switch step reached
- 00:11 - Wait for color switch step manually approved
- 00:16 - Switched colors
- 00:19 - Cleanup step completes