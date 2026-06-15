## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9009

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10144
- https://github.com/ustaxcourt/ef-cms/issues/10132

### Observations

### Timeline

(2026-06-13)

- 18:41 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10162)
- 18:46 - Deployed the `4.3.82` docker container to the production ECR

(2026-06-14)

- 01:45 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/97726)
- 01:52 - Deploy step completes
- 01:57 - Load tests pass
- 01:57 - Read-only smoketests pass
- 02:00 - Wait for color switch step reached and manually approved
- 02:05 - Switched colors
- 02:07 - Cleanup step completes