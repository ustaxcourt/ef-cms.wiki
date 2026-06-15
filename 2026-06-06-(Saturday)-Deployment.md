## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10029
- https://github.com/ustaxcourt/ef-cms/issues/8477

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10089
- https://github.com/ustaxcourt/ef-cms/issues/10098
- https://github.com/ustaxcourt/ef-cms/issues/9913
- https://github.com/ustaxcourt/ef-cms/issues/9776
- https://github.com/ustaxcourt/ef-cms/issues/9771

### Observations

### Timeline

(2026-06-05)

- 13:57 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10131)
- 16:23 - Deployed the Docker container to the production ECR

(2026-06-06)

- 23:01 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/97482)
- 23:09 - Deploy step completes
- 23:11 - Data migration begins
- 23:56 - Data migration completes
- 23:57 - Entity validation begins
- 23:59 - Read-only smoketests pass

(2026-06-07)

- 00:00 - Load tests pass
- 00:28 - Entity validation completes
- 00:41 - Wait for color switch step reached and manually approved
- 00:46 - Switched colors
- 00:47 - Cleanup step completes