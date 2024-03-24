## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10007

### Observations

### Timeline

(2024-03-15)

- 16:06 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4746)

(2024-03-16)

- 23:14 - Deployed Docker container `3.1.5` to the Production ECR
- 23:21 - Deployed `environment-specific` terraform
- 23:23 - Deployed `account-specific` terraform
- 23:29 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7563/workflows/6fb57e6a-ae5f-40da-a797-1c54c2232f71)
- 23:31 - Maintenance mode engaged
- 23:32 - Deploy step starts
- 23:42 - Deploy step completes
- 23:57 - Wait for color switch step reached and manually approved

(2024-03-17)

- 00:00 - Switched colors
- 00:01 - Disabled `blue` api mappings `api` and `public-api`, east and west
- 00:05 - Maintenance mode disengaged