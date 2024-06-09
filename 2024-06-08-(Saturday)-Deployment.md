## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.


### Timeline

(2024-06-07)

- 10:43 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5016)

(2024-06-08)

- 23:02 - Deployed docker container `4.0.9` to prod ECR
- 23:37 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/8099/workflows/8c267c82-c014-48c3-8fd4-915fd9816588)
- 23:48 - Deploy step completes
- 23:58 - load tests complete

(2024-06-09)

- 00:02 - smoketests-readonly complete
- 00:04 - deploy-switch-colors-cron [fails](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/8099/workflows/8c267c82-c014-48c3-8fd4-915fd9816588/jobs/65283?invite=true#step-110-2181_2)
- 00:11 - pushed manual config.yml changes [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/8100/workflows/9af7320d-6f7b-4d6a-b9f5-a97de73b1037)
- 00:16 - deploy steps complete
- 00:25 - loadtests complete
- 00:xx - smoketests-readonly complete
- 00:xx - Wait for color switch step reached and manually approved
- 00:xx - switch-colors blue -> green
- 00:xx - delete-api-mappings

