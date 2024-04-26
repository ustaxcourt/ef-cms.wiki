## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories



### Bug Fixes


### Observations

### Timeline

(2024-04-26)

- 16:32 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4850)
- 16:45 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7830/workflows/44a83bb2-9f87-48f2-8bfd-b6afa3862045)
- 16:45 - Deploy fails
- 16:50 - Deployed docker container `4.0.3` to prod ECR
- 16:53 - Restarted deployment [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7830/workflows/97dda40a-71ba-4296-b94e-89eae97da5b9)
- 17:18 - Deploy step completes
- 17:27 - Delete API Mappings
- 17: - Migration Starts
- 17: - Migration Completes
- 17: - Reindex Starts
- 17: - Reindex Completes (0h 0m total)
- 17: - Reintroduce API Mappings
- 23:51 - load tests complete
- 23:54 - smoketests-readonly complete
- 17: - Delete API Mappings

(2024-04-27)

- 23: - Reintroduce API Mappings
- 23:58 - Wait for color switch step reached and manually approved

(2024-04-28)

- 00:00 - Disabled `blue` api mappings `api` and `public-api`, east and west
- 00:01 - switch-colors
- 00:02 - delete-api-mappings
