## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9513
- https://github.com/flexion/ef-cms/issues/9518

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9540

### Observations

### Timeline

(2022-08-06)

- 23:15 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2403)
- 23:31 - Tests pass
- 22:32 - Docker container version 2.2.0 built and published to the production ECR
- 23:34 - New regional log groups created in production
- 23:36 - Account-specific terraform applied
- 23:42 - Environment-specific terraform applied
- 23:43 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3698/workflows/eccf37f4-4adf-42ce-963b-daa58142bbc1)
- 23:53 - Tests pass; deploy step starts

(2022-08-07)

- 00:02 - Deploy step completes
- 00:08 - Read-only smoketests pass
- 00:10 - Switched colors
- 00:11 - Disabled `blue` api mappings `api` and `public-api`, east and west