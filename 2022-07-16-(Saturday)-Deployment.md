## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/3569
- https://github.com/flexion/ef-cms/issues/9501
- https://github.com/ustaxcourt/ef-cms/issues/1810

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9523
- https://github.com/ustaxcourt/ef-cms/issues/2369

### Observations

### Timeline

(2022-7-14)

- 10:01 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2376)
- 10:15 - Tests pass

(2022-07-16)

- 22:35 - Docker container version 2.0.0 built and published to the production ECR
- 22:45 - Consolidation feature flag created in the production deploy table
- 23:34 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3667/workflows/362b685e-36d6-4f0e-9e58-7b81518be519)
- 23:44 - Tests pass; deploy step starts
- 23:55 - Deploy step completes

(2022-07-17)

- 00:02 - Read-only smoketests pass
- 00:04 - Switched colors
- 00:06 - Disabled `green` api mappings `api` and `public-api`, east and west