## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9740
- https://github.com/ustaxcourt/ef-cms/issues/9595

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9548
- https://github.com/flexion/ef-cms/issues/9781

### Observations

### Timeline

(2023-02-14)

- 11:30 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3107)
- 11:58 - Tests pass

(2023-02-25)

- 23:34 - Docker image 2.19.0 built and published to the production ECR
- 23:36 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4695/workflows/b658e31b-c5fd-426f-b64a-8b1514577177); deploy step starts
- 23:46 - Deploy step completes
- 23:54 - Read-only smoketests pass

(2023-02-26)

- 00:03 - Switched colors
- 00:04 - Disabled `blue` api mappings `api` and `public-api`, east and west