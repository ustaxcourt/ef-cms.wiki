## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/8546

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/9432
- https://github.com/ustaxcourt/ef-cms/issues/9503
- https://github.com/ustaxcourt/ef-cms/issues/9547
- https://github.com/ustaxcourt/ef-cms/issues/9552
- https://github.com/ustaxcourt/ef-cms/issues/9599
- https://github.com/ustaxcourt/ef-cms/issues/9609

### Observations


### Timeline

(2026-01-09)

- 14:59 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9621)

(2026-01-10)

- 23:36 - Docker container `4.3.62` deployed to the production ECR
- 23:37 - Account-specific terraform deployment begins
- 23:38 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/17888/workflows/f299c002-64cd-443a-bde3-83f157822cd4)
- 23:39 - Account-specific terraform deployment completes
- 23:47 - Deploy step completes
- 23:52 - Load tests pass
- 23:53 - Read-only smoketests pass
- 23:55 - Wait for color switch step reached
- 23:59 - Wait for color switch step manually approved

(2026-01-11)

- 00:02 - Switched colors