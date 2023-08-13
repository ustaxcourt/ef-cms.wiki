## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10120

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10113

### Observations

### Timeline

(2023-08-12)

- 14:27 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3833)
- 14:51 - Docker image 3.0.9 pulled from the staging ECR and re-tagged to the production ECR
- 17:50 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5693/workflows/0f359a2d-d060-430f-a66b-ecf87c722e3a); deploy step starts
- 18:20 - Deploy step completes
- 18:22 - Migration starts
- 19:29 - Migration completes
- 19:32 - Re-indexing starts

(2023-08-13)

- 00:xx - Re-indexing is over 99% complete
```
charts n'at
```
- 00:xx - Wait for re-index step completes
- 00:xx - Load tests pass
- 00:xx - Read-only smoketests pass
- 01:xx - Wait for color switch step reached and manually approved
- 01:xx - Switched colors
- 01:xx - Disabled `blue` api mappings `api` and `public-api`, east and west