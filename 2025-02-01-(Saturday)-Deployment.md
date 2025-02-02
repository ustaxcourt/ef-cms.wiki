## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10522
- https://github.com/flexion/ef-cms/issues/10578

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10566
- https://github.com/flexion/ef-cms/issues/10572
- https://github.com/flexion/ef-cms/issues/10580
- https://github.com/flexion/ef-cms/issues/10585

### Observations


### Timeline

(2025-01-31)

- 09:35 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5743)
- 13:41 - Merged the PR - [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9641/workflows/4a519b93-0929-4ae6-9833-868532a55c00)
- 14:34 - Deploy step completes
- 14:41 - Migrate step [fails](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9641/workflows/4a519b93-0929-4ae6-9833-868532a55c00/jobs/71539#step-111-140_107) - Missing migration file
- 15:29 - Deployment restarted from failed
- 15:34 - Migrate step [fails](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9641/workflows/2e6ae8b7-e8fc-42d2-ac6e-c273466829d5/jobs/71540#step-111-185_45) - Migration has already run
- 16:33 - Manually destroyed migration infrastructure and destination dynamo databases and opensearch clusters
- 16:55 - New deployment started from the beginning - [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9641/workflows/5edd2616-28f1-42b7-ade3-84c5366e21d1)
- 17:19 - Deploy step completes
- 17:28 - Migrate step [fails](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9641/workflows/5edd2616-28f1-42b7-ade3-84c5366e21d1/jobs/71543#step-111-140_138) - Migrations out of order
- 17:29 - Migration timestamps manually resolved
- 17:31 - Deployment restarted from failed - [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9641/workflows/df715726-89d3-4d09-af29-2850306c7df2)
- 17:35 - Postgres schema migration completes
- 18:56 - Dynamo migration completes
- 20:38 - OpenSearch indexing/Postgres migration completes
- 20:44 - Load tests pass
- 20:50 - Read-only smoketests pass
- 20:52 - Wait for color switch step reached

(2025-02-02)

- 00:00 - Wait for color switch step approved
- 00:05 - Switched colors
- 00:2X - Cleanup step completes