## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) below.

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/8877
- https://github.com/ustaxcourt/ef-cms/issues/9809
- https://github.com/ustaxcourt/ef-cms/issues/9917

### Observations


### Timeline

(2026-04-24)

- 15:55 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9950)

(2026-04-25)

- 23:16 - Docker container `4.3.75` deployed to the production ECR
- 23:22 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/21215/workflows/fc1a9fb1-3de5-47e5-8919-3e95c788c5cd)
- 23:30 - Deploy step completes
- 23:30 - Postgres migration begins
- 23:32 - Postgres migration completes
- 23:36 - Load tests pass
- 23:36 - Read-only smoketests pass
- 23:38 - Wait for color switch step reached
- 23:59 - Wait for color switch step manually approved

(2026-04-26)

- 00:01 - Switched colors