## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9515
- https://github.com/flexion/ef-cms/issues/9517
- https://github.com/flexion/ef-cms/issues/9519

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9520
- https://github.com/flexion/ef-cms/issues/9522

### Observations

### Timeline

(2022-06-30)

- 09:29 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2335)
- 09:46 - Tests pass

(2022-07-09)

- 23:38 - Terraform state for OpenSearch `alpha` and `beta` clusters modified
- 23:40 - Docker container version 1.8.0 built and published to the production ECR
- 23:43 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3638/workflows/a1ea663c-c650-46bd-8aac-c4adef452b90)
- 23:54 - Tests pass; deploy step starts

(2022-07-10)

- 00:05 - Deploy step completes
- 00:12 - Read-only smoketests pass
- 00:14 - Switched colors
- 00:15 - Disabled `blue` api mappings `api` and `public-api`, east and west