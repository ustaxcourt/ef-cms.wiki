## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) below.

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/9772

### Observations


### Timeline

(2026-03-28)

- 16:49 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9856)
- 16:53 - Docker container `4.3.72` deployed to the production ECR
- 23:22 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/20252/workflows/9a78e313-99cc-40fe-8eaa-d7dd44c1a06b)
- 23:29 - Deploy step completes
- 23:30 - Postgres migration begins

(2026-03-29)

- 00:03 - Postgres migration completes
- 00:07 - Load tests pass
- 00:07 - Read-only smoketests pass
- 00:09 - Wait for color switch step reached and manually approved
- 00:11 - Switched colors