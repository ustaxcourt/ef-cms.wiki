## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/5512
- https://github.com/flexion/ef-cms/issues/10102

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10323

### Observations


### Timeline

(2024-08-16)

- 16:06 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5261)
- 16:13 - Docker container version `4.3.6` built and published to the production ECR

(2024-08-17)

- 23:33 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/8590/workflows/bcb9473d-01fc-4d75-98fa-c8b3f56bf858)
- 23:40 - Deploy step completes
- 23:50 - Load tests pass
- 23:53 - Read-only smoketests pass
- 23:55 - Wait for color switch step reached
- 23:58 - Wait for color switch step manually approved
- 00:02 - Switched colors