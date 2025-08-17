## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10139
- https://github.com/flexion/ef-cms/issues/10576
- https://github.com/flexion/ef-cms/issues/10687

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10684
- https://github.com/flexion/ef-cms/issues/10706
- https://github.com/flexion/ef-cms/issues/10735

### Observations


### Timeline

(2025-08-16)

- 22:25 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/6431)
- 23:34 - Docker container version `4.3.48` built and published to the production ECR
- 23:42 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/12086/workflows/82967cca-41f5-4402-ab56-ed7241003703)
- 23:52 - Deploy step completes
- 23:52 - Postgres migration begins
- 23:57 - Postgres migration completes

(2025-08-17)

- 00:05 - Load tests pass
- 00:05 - Read-only smoketests pass
- 00:07 - Wait for color switch step reached and manually approved
- 00:09 - Switched colors