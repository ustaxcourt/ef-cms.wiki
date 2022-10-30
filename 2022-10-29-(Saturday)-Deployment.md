## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9596
- https://github.com/flexion/ef-cms/issues/9600

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9648
- https://github.com/flexion/ef-cms/issues/9660
- https://github.com/flexion/ef-cms/issues/9678

### Observations

### Timeline

(2022-10-28)

- 13:58 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2730)
- 14:16 - Tests pass
- 14:58 - Docker image 2.9.0 built and published to the production ECR
- 15:03 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4016/workflows/81fc20c8-68e4-44bc-aaa4-b883e822146f)
- 15:12 - Tests pass; deploy step starts
- 15:20 - Deploy step completes
- 15:27 - Read-only smoketests pass

(2022-10-30)

- 00:04 - Switched colors
- 00:05 - Disabled `blue` api mappings `api` and `public-api`, east and west