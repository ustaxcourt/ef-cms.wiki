## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9512
- https://github.com/flexion/ef-cms/issues/9502
- https://github.com/flexion/ef-cms/issues/9503

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9522

### Observations

### Timeline

(2022-06-24)

- 16:46 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2312)
- 17:03 - Tests pass
- 17:25 - Docker container version 1.7.0 built and published to the production ECR


(2022-06-25)

- 19:07 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3590/workflows/1e6d9b38-f4c2-41dd-8575-ffa25fa0fc7c)
- 19:18 - Tests pass; deploy step starts
- 19:40 - Deploy step completes
- 19:41 - Migration Starts
- 20:30 - Re-indexing starts
- 00:25 - Re-Indexing Completes
- 00:30 - Read-only smoketests pass
- 00:34 - Switched colors
- 00:35 - Disabled `green` api mappings `api` and `public-api`, east and west
