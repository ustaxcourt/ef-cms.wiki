## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10425
- https://github.com/flexion/ef-cms/issues/10441

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10396
- https://github.com/flexion/ef-cms/issues/10431
- https://github.com/flexion/ef-cms/issues/10438

### Observations


### Timeline

(2024-08-09)

- 09:21 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5233)
- 09:52 - Docker container version 4.3.5 built and published to the production ECR

(2024-08-10)

- 23:29 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/8555/workflows/a0e7e30a-14c8-4bc9-ba20-e3dd89859121)
- 23:37 - Deploy step completes
- 23:45 - Load tests pass
- 23:49 - Read-only smoketests pass
- 23:50 - Wait for color switch step reached
- 23:58 - Wait for color switch step manually approved
- 00:01 - Switched colors