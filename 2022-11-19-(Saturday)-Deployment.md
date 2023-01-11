## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9588
- https://github.com/flexion/ef-cms/issues/9607
- https://github.com/flexion/ef-cms/issues/9615
- https://github.com/flexion/ef-cms/issues/9644
- https://github.com/flexion/ef-cms/issues/9658

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9679
- https://github.com/flexion/ef-cms/issues/9713

### Observations

### Timeline

(2022-11-15)

- 12:33 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2806)
- 12:50 - Tests pass

(2022-11-18)

- 15:36 - Docker image 2.11.0 built and published to the production ECR
- 15:37 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4016/workflows/81fc20c8-68e4-44bc-aaa4-b883e822146f)
- 15:47 - Tests pass; deploy step starts
- 15:48 - Deploy step [fails](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4108/workflows/930341ae-b333-45e0-bfea-be5cf5ee3995/jobs/45167); secrets from AWS Secrets manager confused the script that parses them
- 16:04 - Deploy [resumes](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4108/workflows/fee216bb-1c30-4c5e-9cea-38cb2bb903cf)
- 16:13 - Deploy step completes
- 16:19 - Read-only [smoketests fail](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4108/workflows/fee216bb-1c30-4c5e-9cea-38cb2bb903cf/jobs/45181)
- 16:24 - Read-only smoketests are [re-tried](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4108/workflows/3cca85ba-e55c-475d-882c-d35b1d0529f9)
- 16:26 - Read-only smoketests pass

(2022-11-19)

- 00:03 - Switched colors
- 00:04 - Disabled `blue` api mappings `api` and `public-api`, east and west