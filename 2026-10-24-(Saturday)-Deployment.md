## General Notes

This deployment contains the latest assortment of work from Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

**Note:** This deployment includes manual steps. See the PR for details.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10339
- https://github.com/ustaxcourt/ef-cms/issues/10412
- https://github.com/ustaxcourt/ef-cms/issues/10371
- https://github.com/ustaxcourt/ef-cms/issues/10372
- https://github.com/ustaxcourt/ef-cms/issues/9460
- https://github.com/ustaxcourt/ef-cms/issues/8948

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10347
- https://github.com/ustaxcourt/ef-cms/issues/10349
- https://github.com/ustaxcourt/ef-cms/issues/10398

### Observations

### Timeline

(2026-10-23)

- 14:58 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10545)

(2026-10-24)

- 23:04 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/104956)
- 23:12 - Deploy step completes
- 23:14 - Data migration begins
- 23:14 - Data migration completes
- 23:16 - Entity validation begins
- 23:17 - Load tests pass
- 23:17 - Read-only smoketests pass
- 23:40 - Entity validation completes
- 23:59 - Wait for color switch step reached and manually approved

(2026-10-25)

- 00:02 - Switched colors
- 00:04 - Cleanup step completes