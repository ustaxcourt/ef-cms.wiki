## General Notes

This deployment contains the latest assortment of work from Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10170
- https://github.com/ustaxcourt/ef-cms/issues/10199

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10396

### Observations

### Timeline

(2026-08-28)

- 17:01 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10395)

(2026-08-29)

- 15:57 - Deployed Docker container version `4.3.93` to the Production ECR
- 15:58 - Setup Secrets Manager for the new version of OpenSearch
- 16:00 - Info cluster OpenSearch engine upgrade begins
- 16:52 - Info cluster OpenSearch engine upgrade completes
- 22:58 - Merged the PR [CircleCI Build](https://circleci.com/gh/ustaxcourt/ef-cms/102308)
- 23:01 - Search cluster OpenSearch engine upgrade begins

(2026-08-30)

- 00:12 - Search cluster OpenSearch engine upgrade completes
- 00:18 - Deploy step completes
- 00:23 - Load tests pass
- 00:23 - Read-only smoketests pass
- 00:25 - Wait for color switch step reached
- 00:28 - Wait for color switch step manually approved
- 00:32 - Switched colors
- 00:33 - Cleanup step completes