## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9467
- https://github.com/flexion/ef-cms/issues/9490
- https://github.com/flexion/ef-cms/issues/9491

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9506
- https://github.com/flexion/ef-cms/issues/9507

### Observations

- [Certificate errors during the read-only smoketests](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3505/workflows/9eb1829b-73ea-41bd-93e3-1e266c7b593e/jobs/36580?invite=true#step-112-61) - will discuss with the team on Monday

### Timeline

(2022-06-03)

- 11:00 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2242)
- 11:16 - Tests pass

(2022-06-04)

- 23:16 - Docker container version 1.4.0 built and published to the production ECR
- 23:23 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3505/workflows/9eb1829b-73ea-41bd-93e3-1e266c7b593e)
- 23:32 - Tests pass; deploy step starts
- 23:56 - Deploy step completes
- 00:02 - Read-only smoketests pass
- 00:04 - Switched colors
- 00:05 - Disabled `green` api mappings `api` and `public-api`, east and west