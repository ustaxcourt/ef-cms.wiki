## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10339

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10516

### Observations


### Timeline

(2024-10-04)

- 17:20 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5431)

(2024-10-05)

- 23:32 - Docker container version `4.3.12` built and published to the production ECR
- 23:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/8927/workflows/97fdaf1f-531b-4801-a2ff-a42ef12879d6)
- 23:42 - Deploy step completes
- 23:51 - Load tests pass
- 23:55 - Read-only smoketests pass
- 23:58 - Wait for color switch step reached and manually approved

(2024-10-06)

- 00:02 - Switched colors