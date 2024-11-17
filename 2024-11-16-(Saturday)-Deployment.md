## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10460
- https://github.com/flexion/ef-cms/issues/10461
- https://github.com/flexion/ef-cms/issues/10535

### Observations


### Timeline

(2024-11-15)

- 14:21 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5559)

(2024-11-16)

- 23:33 - Docker container version `4.3.17` built and published to the production ECR
- 23:37 - Account-specific terraform deployed
- 23:40 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9235/workflows/f3dbe016-7a8b-4a0a-80e0-1e7df606284b)
- 23:52 - Deploy step completes

(2024-11-17)

- 00:10 - Load tests pass
- 00:14 - Read-only smoketests pass
- 00:16 - Wait for color switch step reached and manually approved
- 00:18 - Switched colors