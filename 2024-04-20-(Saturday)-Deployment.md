## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10007
- https://github.com/flexion/ef-cms/issues/10149
- https://github.com/flexion/ef-cms/issues/10162


### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10270
- https://github.com/flexion/ef-cms/issues/10307

### Observations

### Timeline

(2024-04-19)

- 16:32 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4850)
- 17:04 - Deployed docker container to prod ECR

(2024-04-20)

- 23:xx - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7678/workflows/ae4b0f82-f086-48a0-8478-13e0b63411d9)
- 23:xx - Deploy step starts
- 23:xx - Deploy step completes
- 23:xx - load tests complete
- 23:xx - smoketests-readonly complete

(2024-04-21)

- 00:xx - Wait for color switch step reached and manually approved
- 00:xx - Disabled `green` api mappings `api` and `public-api`, east and west
- 00:xx - switch-colors
- 00:xx - delete-api-mappings
