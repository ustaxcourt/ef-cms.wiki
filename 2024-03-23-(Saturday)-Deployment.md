## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10007
- https://github.com/flexion/ef-cms/issues/10249
- https://github.com/flexion/ef-cms/issues/10315


### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10264

### Observations

### Timeline

(2024-03-22)

- 11:06 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4776)

(2024-03-23)

- 23:xx - Deployed Docker container `3.1.6` to the Production ECR
- 23:xx - Deployed `environment-specific`
- 23:xx - Deployed `account-specific`
- 23:xx - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7563/workflows/6fb57e6a-ae5f-40da-a797-1c54c2232f71)
- 23:xx - Maintenance mode engaged
- 23:xx - Deploy step starts
- 23:xx - Deploy step completes
- 23:xx - Wait for color switch step reached and manually approved

(2024-03-24)

- 00:00 - Switched colors
- 00:01 - Disabled `green` api mappings `api` and `public-api`, east and west
- 00:05 - Maintenance mode disengaged