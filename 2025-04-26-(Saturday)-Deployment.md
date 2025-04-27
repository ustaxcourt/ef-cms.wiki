## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10586

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10628

### Observations


### Timeline

(2025-04-25)

- 16:11 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/6006)
- 16:37 - Docker container version `4.3.38` built and published to the production ECR

(2025-04-26)

- 23:19 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10171/workflows/7abd4b70-f1c4-401f-8f11-ae8c93a72eab)
- 23:27 - Deploy step completes
- 23:39 - Load tests pass
- 23:42 - Read-only smoketests pass
- 23:44 - Wait for color switch step reached
- 23:58 - Wait for color switch step manually approved

(2025-04-27)

- 00:02 - Switched colors