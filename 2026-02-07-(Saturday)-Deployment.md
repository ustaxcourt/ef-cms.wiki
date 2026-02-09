## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) below.

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/9593
- https://github.com/ustaxcourt/ef-cms/issues/9693
- https://github.com/ustaxcourt/ef-cms/issues/9710

### Observations


### Timeline

(2026-02-06)

- 10:34 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9720)
- 13:14 - Docker container `4.3.65` deployed to the production ECR

(2026-02-07)

- 23:39 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/18947/workflows/48f69fb3-2b17-46b7-b72a-fb7ac7797b01)
- 23:47 - Deploy step completes
- 23:52 - Load tests pass
- 23:52 - Read-only smoketests pass
- 23:54 - Wait for color switch step reached
- 23:59 - Wait for color switch step manually approved

(2026-02-08)

- 00:01 - Switched colors