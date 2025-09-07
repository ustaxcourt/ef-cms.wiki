## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/8899
- https://github.com/ustaxcourt/ef-cms/issues/8939

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/8590
- https://github.com/ustaxcourt/ef-cms/issues/8700
- https://github.com/ustaxcourt/ef-cms/issues/9045
- https://github.com/ustaxcourt/ef-cms/issues/9049

### Observations


### Timeline

(2025-09-04)

- 20:50 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9097)

(2025-09-05)

- 15:34 - Docker container version `4.3.50` built and published to the production ECR

(2025-09-06)

- 23:34 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/13322/workflows/1e3f76d5-93fa-4f2c-9477-39b307ef8be7)
- 23:43 - Deploy step completes
- 23:56 - Read-only smoketests pass
- 23:57 - Load tests pass
- 23:58 - Wait for color switch step reached

(2025-09-07)

- 00:03 - Wait for color switch step manually approved
- 00:05 - Switched colors