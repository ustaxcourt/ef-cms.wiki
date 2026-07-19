## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10152
- https://github.com/ustaxcourt/ef-cms/issues/9520
- https://github.com/ustaxcourt/ef-cms/issues/9725

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10227

### Observations

### Timeline

(2026-07-17)

- 09:56 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10275)

(2026-07-19)

- 00:16 - Deployed the `4.3.87` docker container to the production ECR
- 00:17 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/99803)
- 00:23 - Deploy step completes
- 00:28 - Read-only smoketests pass
- 00:28 - Load tests pass
- 00:31 - Wait for color switch step reached and manually approved
- 00:36 - Switched colors
- 00:37 - Cleanup step completes