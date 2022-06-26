## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9512
- https://github.com/flexion/ef-cms/issues/9502
- https://github.com/flexion/ef-cms/issues/9503

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9522

### Observations

### Timeline

(2022-06-24)

- 16:46 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2312)
- 17:03 - Tests pass
- 17:25 - Docker container version 1.7.0 built and published to the production ECR

(2022-06-25)

- 19:07 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3590/workflows/1e6d9b38-f4c2-41dd-8575-ffa25fa0fc7c)
- 19:18 - Tests pass; deploy step starts
- 19:41 - Deploy step completes
- 19:42 - Migration starts
- 19:43 - Migration step completes without performing a migration
- 19:44 - Deployment canceled
- 19:48 - Deploy table manually altered to force a previously executed migration to run again
- 19:49 - New build started [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3590/workflows/879d83cf-4f86-47d9-8d99-da03d5902385)
- 20:00 - Tests pass; deploy step starts
- 20:24 - Deploy step completes
- 20:25 - Migration starts
- 21:19 - Migration complete; re-indexing starts

(2022-06-26)

- 00:22 - Re-Indexing Completes
- 00:26 - Read-only smoketests pass
- 00:28 - Switched colors
- 00:29 - Disabled `green` api mappings `api` and `public-api`, east and west
- 00:29 - Source DynamoDB table backup is unable to complete
- 00:36 - Account-specific terraform is run for the production account
- 00:39 - Source DynamoDB backup completes
- 00:47 - Cleanup of migration infrastructure completes