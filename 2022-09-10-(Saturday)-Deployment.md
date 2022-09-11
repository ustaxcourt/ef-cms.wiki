## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9535
- https://github.com/flexion/ef-cms/issues/9579
- https://github.com/flexion/ef-cms/issues/9585
- https://github.com/flexion/ef-cms/issues/9586
- https://github.com/flexion/ef-cms/issues/9591

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9553
- https://github.com/flexion/ef-cms/issues/9574
- https://github.com/flexion/ef-cms/issues/9590
- https://github.com/flexion/ef-cms/issues/9603

### Observations

### Timeline

(2022-09-09)

- 17:39 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2538)
- 17:56 - Tests pass

(2022-09-10)

- 23:37 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3827/workflows/16409ac1-363c-4219-bba2-8a72aab86cbc)
- 23:38 - Unable to build Docker image 2.4.0 due to incorrect package version
- 23:54 - Docker image 2.4.0 built and published to the production ECR
- 23:59 - Restarted the [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3829/workflows/2ef24ce3-ea5d-411d-a881-0fb0407be9d6)

(2022-09-11)

- 00:09 - Tests pass; deploy step starts
- 00:17 - Deploy step completes
- 00:23 - Read-only smoketests pass
- 00:24 - Switched colors
- 00:25 - Disabled `blue` api mappings `api` and `public-api`, east and west