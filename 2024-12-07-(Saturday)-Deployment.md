## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10275
- https://github.com/flexion/ef-cms/issues/10525

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10531
- https://github.com/flexion/ef-cms/issues/10554
- https://github.com/flexion/ef-cms/issues/10557

### Observations


### Timeline

(2024-12-06)

- 17:16 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5637)

(2024-12-07)

- 22:32 - Docker container version `4.3.21.1` built and published to the production ECR
- 22:49 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9386/workflows/b0b5e68f-b591-434b-a596-3dd286bc6d1f)
- 22:56 - Deploy step completes
- 23:04 - Re-index starts
- 23:14 - Re-index completes
- 23:17 - Load tests pass
- 23:21 - Read-only smoketests pass
- 23:23 - Wait for color switch step reached
- 23:57 - Wait for color switch step manually approved

(2024-12-08)

- 00:00 - Switched colors