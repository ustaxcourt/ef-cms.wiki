## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10339
- https://github.com/flexion/ef-cms/issues/10437
- https://github.com/flexion/ef-cms/issues/10476

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10401

### Observations


### Timeline

(2024-09-13)

- 09:22 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5370)

(2024-09-14)

- 23:52 - Docker container version `4.3.9` built and published to the production ECR
- 23:52 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/8811/workflows/5d1cbb04-bb6d-4805-9065-e10ea3d921e0)

(2024-09-15)

- 00:00 - Deploy step completes
- 00:09 - Load tests pass
- 00:13 - Read-only smoketests pass
- 00:31 - Wait for color switch step reached and manually approved
- 00:35 - Switched colors