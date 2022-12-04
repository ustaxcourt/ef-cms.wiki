## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/2535
- https://github.com/flexion/ef-cms/issues/9674
- https://github.com/flexion/ef-cms/issues/9710
- https://github.com/flexion/ef-cms/issues/9672
- https://github.com/flexion/ef-cms/issues/9617
- https://github.com/flexion/ef-cms/issues/9681

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9682
- https://github.com/flexion/ef-cms/issues/9628

### Observations

### Timeline

(2022-11-23)

- 09:24 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2837)
- 09:41 - Tests pass

(2022-12-03)

- 17:25 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4185/workflows/d4ea3ad9-1152-46b3-9e43-15cd8d84f6d5)
- 17:25 - Build fails; need to publish docker image 2.12.0 to the production ECR
- 17:46 - Docker image 2.12.0 built and published to the production ECR
- 18:18 - Build restarted
- 18:35 - Tests pass; deploy step starts
- 18:47 - Deploy step completes
- 18:54 - Read-only smoketests pass

(2022-12-04)

- 00:03 - Switched colors
- 00:04 - Disabled `blue` api mappings `api` and `public-api`, east and west