## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/8780
- https://github.com/flexion/ef-cms/issues/9767
- https://github.com/flexion/ef-cms/issues/9783
- https://github.com/flexion/ef-cms/issues/9858

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9868

### Observations

### Timeline

(2023-03-22)

- 16:00 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3314)
- 16:29 - Tests pass

(2023-03-25)

- 23:23 - Docker image 2.23.0 copied from the staging ECR to the production ECR
- 23:24 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4942/workflows/49f6e0f7-04e6-46d0-95fd-a4660aea4194); deploy step starts
- 23:33 - Deploy step completes
- 23:42 - Read-only smoketests pass

(2023-03-26)

- 00:10 - Switched colors
- 00:11 - Disabled `blue` api mappings `api` and `public-api`, east and west