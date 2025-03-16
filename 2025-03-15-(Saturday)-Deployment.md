## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10594

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10608

### Observations


### Timeline

(2025-03-14)

- 16:30 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5892)

(2025-03-15)

- 23:29 - Docker container version `4.3.33` built and published to the production ECR
- 22:30 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9952/workflows/5f979a0c-4d12-42b9-ae73-d9ed312f0dd0)
- 22:38 - Deploy step completes
- 23:48 - Load tests pass
- 23:52 - Read-only smoketests pass
- 23:53 - Wait for color switch step reached
- 23:59 - Wait for color switch step manually approved

(2025-03-16)

- 00:03 - Switched colors