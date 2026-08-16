## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

**Note:** This deployment includes manual steps. See the PR for details.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/8960
- https://github.com/ustaxcourt/ef-cms/issues/10242
- https://github.com/ustaxcourt/ef-cms/issues/9507
- https://github.com/ustaxcourt/ef-cms/issues/6551

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10329
- https://github.com/ustaxcourt/ef-cms/issues/10294
- https://github.com/ustaxcourt/ef-cms/issues/10164
- https://github.com/ustaxcourt/ef-cms/issues/10293

### Observations

### Timeline

(2026-08-14)

- 15:51 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10356)

(2026-08-15)

- 23:05 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/101236)
- 23:12 - Deploy step completes
- 23:14 - Data migration begins
- 23:14 - Data migration completes
- 23:15 - Entity validation begins
- 23:17 - Read-only smoketests pass
- 23:17 - Load tests pass
- 23:45 - Entity validation completes
- 23:47 - Wait for color switch step reached 
- 23:58 - Wait for color switch step manually approved

(2026-08-16)

- 00:03 - Switched colors
- 00:04 - Cleanup step completes