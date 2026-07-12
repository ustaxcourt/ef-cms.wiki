## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9561

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10201
- https://github.com/ustaxcourt/ef-cms/issues/10190
- https://github.com/ustaxcourt/ef-cms/issues/10145

### Observations

### Timeline

(2026-07-10)

- 13:55 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10254)

(2026-07-12)

- 05:07 - Deployed the `4.3.86` Docker Container to the Production ECR
- 05:08 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/99588)
- 05:15 - Deploy step completes
- 05:21 - Read-only smoketests pass
- 05:21 - Load tests pass
- 05:26 - Wait for color switch step reached and manually approved
- 05:30 - Switched colors
- 05:32 - Cleanup step completes