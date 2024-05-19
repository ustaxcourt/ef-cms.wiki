## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10281
- https://github.com/flexion/ef-cms/issues/10361

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10385
- https://github.com/flexion/ef-cms/issues/10383
- https://github.com/flexion/ef-cms/issues/10381


### Observations

### Timeline

(2024-05-17)

- 17:48 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4931)
- 19:10 - Deployed docker container `4.0.6` to prod ECR

(2024-05-18)

- 23:xx - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7772/workflows/7b4e5405-659c-4095-87d0-40ba5f94f706)
- 23:xx - Deploy step completes
- 23:xx - load tests complete
- 23:xx - smoketests-readonly complete
- 23:xx - Wait for color switch step reached and manually approved

(2024-05-05)
- 00:00 - Disabled `blue` api mappings `api` and `public-api`, east and west
- 00:01 - switch-colors
- 00:02 - delete-api-mappings
