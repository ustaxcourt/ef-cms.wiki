## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10502
- https://github.com/flexion/ef-cms/issues/10612
- https://github.com/flexion/ef-cms/issues/10623

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10658
- https://github.com/flexion/ef-cms/issues/10664

### Observations


### Timeline

(2025-05-31)

- 15:43 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/6087)
- 16:11 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10305/workflows/63be7bec-480f-43f0-8b17-6d6f8f556f20)
- 16:23 - Deploy step failed because the [latency records could not be found](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10305/workflows/63be7bec-480f-43f0-8b17-6d6f8f556f20/jobs/74398#step-110-1342_31)
- 16:57 - Deploy step [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10305/workflows/e37715fb-26a1-4375-9604-90f58742807c)
- 17:16 - Deploy step completes
- 17:23 - Postgres schema migration completes
- 17:23 - DynamoDB migration begins
- 18:11 - DynamoDB data migration completes
- 18:11 - Opensearch indexing/postgres data migration begins
- 21:26 - Opensearch indexing/postgres data migration completes
- 21:30 - Manual verification of postgres migration begins
- 21:45 - Wait for color switch step manually approved
- 21:49 - Switched colors