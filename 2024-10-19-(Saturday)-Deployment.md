## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10409
- https://github.com/flexion/ef-cms/issues/10411

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10487
- https://github.com/flexion/ef-cms/issues/10519

### Observations


### Timeline

(2024-10-18)

- 16:36 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5473)

(2024-10-19)

- 23:33 - Docker container version `4.3.13` built and published to the production ECR
- 23:34 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9011/workflows/5bdbd3ca-4f9a-4003-a276-2cbde7d91f0b)
- 23:41 - Deploy step completes
- 23:51 - Load tests pass
- 23:54 - Read-only smoketests pass
- 23:56 - Wait for color switch step reached
- 23:58 - Wait for color switch step manually approved

(2024-10-20)

- 00:01 - Switched colors