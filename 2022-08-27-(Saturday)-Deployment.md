## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9525
- https://github.com/flexion/ef-cms/issues/9539
- https://github.com/flexion/ef-cms/issues/9566
- https://github.com/flexion/ef-cms/issues/9544
- https://github.com/flexion/ef-cms/issues/3318

### Observations

### Timeline

(2022-08-26)

- 16:52 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2484)
- 17:11 - Tests pass

(2022-08-27)

- 23:24 - Docker container version 2.3.0 built and published to the production ECR
- 23:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3777/workflows/fa00b623-1dcd-45a3-867e-4f2260dfd507)
- 23:45 - Tests pass; deploy step starts
- 23:53 - Deploy step completes
- 23:59 - Read-only smoketests pass

(2022-08-28)

- 00:01 - Switched colors
- 00:02 - Disabled `blue` api mappings `api` and `public-api`, east and west