## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9266
- https://github.com/ustaxcourt/ef-cms/issues/9612

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/9780

### Observations


### Timeline

(2026-02-27)

- 11:16 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9785)

(2026-02-28)

- 23:38 - Docker container `4.3.68` deployed to the production ECR
- 23:38 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/19564/workflows/32747acf-12b3-4660-999d-17d8b22f0f73)
- 23:45 - Deploy step completes
- 23:50 - Load tests pass
- 23:50 - Read-only smoketests pass
- 23:53 - Wait for color switch step reached
- 23:59 - Wait for color switch step manually approved

(2026-03-01)

- 00:00 - Switched colors