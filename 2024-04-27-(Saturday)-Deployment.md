## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories



### Bug Fixes


### Observations

### Timeline

(2024-04-26)

- 16:32 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4871)
- 16:45 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7830/workflows/44a83bb2-9f87-48f2-8bfd-b6afa3862045)
- 16:45 - Deploy fails
- 16:50 - Deployed docker container `4.0.3` to prod ECR
- 16:53 - Restarted deployment [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7830/workflows/97dda40a-71ba-4296-b94e-89eae97da5b9)
- 17:18 - Deploy step completes
- 17:27 - (Manually) Deleted API Mappings
- 17:31 - Migration Starts
- 18:28 - Migration Completes
- 18:29 - Reindex Starts
- 21:12 - Reindex Completes (2h 43m total)
- 22:34 - (Manually) Reintroduced API Mappings
- 22:39 - load tests complete
- 22:43 - smoketests-readonly complete
- 22:44 - (Manually) Deleted API Mappings

(2024-04-27)

- 23:55 - (Manually) Reintroduced API Mappings
- 23:58 - Wait for color switch step reached and manually approved

(2024-04-28)

- 00:00 - Disabled `blue` api mappings `api` and `public-api`, east and west
- 00:01 - switch-colors
- 00:02 - delete-api-mappings
