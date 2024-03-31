## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10068


### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10223
- https://github.com/flexion/ef-cms/issues/10270


### Observations

### Timeline

(2024-03-29)

- 15:49 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4803)
- xx:xx - Deployed Docker container `3.1.6` to the Production ECR

(2024-03-30)

- 23:32 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7563/workflows/6fb57e6a-ae5f-40da-a797-1c54c2232f71)
- 23:xx - Deploy step starts
- 23:xx - Deploy step completes
- 23:xx - load tests complete
- 23:xx - smoketests-readonly complete
- 23:xx - Wait for color switch step reached and manually approved
- 23:xx - Disabled `blue` api mappings `api` and `public-api`, east and west

(2024-03-31)

- 00:xx - switch-colors
- 00:xx - delete-api-mappings
