## General Notes

This deployment contains a bugfix from Flexion.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9633

### Observations


### Timeline

(2022-10-04)

- 17:37 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2625)
- 17:55 - Tests pass
- 23:38 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3904/workflows/ea78dbb1-4dbd-4957-b8d7-42b664998705)
- 23:44 - pa11y test [fails](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3904/workflows/ea78dbb1-4dbd-4957-b8d7-42b664998705/jobs/42067)
- 23:50 - Build [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3904/workflows/5d194ac1-dfda-4bbc-9e41-d6098c4dc660)
- 23:58 - Tests pass; deploy step starts

(2022-10-05)

- 00:06 - Deploy step completes
- 00:13 - Read-only smoketests pass
- 00:15 - Switched colors
- 00:16 - Disabled `green` api mappings `api` and `public-api`, east and west