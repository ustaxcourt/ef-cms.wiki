## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9158
- https://github.com/ustaxcourt/ef-cms/issues/9305
- https://github.com/ustaxcourt/ef-cms/issues/9389
- https://github.com/ustaxcourt/ef-cms/issues/9457
- https://github.com/ustaxcourt/ef-cms/issues/9472
- https://github.com/ustaxcourt/ef-cms/issues/9492
- https://github.com/ustaxcourt/ef-cms/issues/9570

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/8953
- https://github.com/ustaxcourt/ef-cms/issues/9633

### Observations


### Timeline

(2026-01-24)

- 15:54 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9674)
- 16:23 - Docker container `4.3.63` deployed to the production ECR
- 23:41 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/18483/workflows/6c5548e5-fba4-4b10-8bd1-0f6da1bb35ad)
- 23:48 - Deploy step completes
- 23:53 - Load tests pass
- 23:53 - Read-only smoketests pass
- 23:55 - Wait for color switch step reached
- 23:59 - Wait for color switch step manually approved

(2026-01-25)

- 00:01 - Switched colors