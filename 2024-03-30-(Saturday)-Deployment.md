## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10068


### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10322
- https://github.com/flexion/ef-cms/issues/10223
- https://github.com/flexion/ef-cms/issues/10270



### Observations

### Timeline

(2024-03-29)

- 15:49 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4803)

(2024-03-30)

- 23:33 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7678/workflows/ae4b0f82-f086-48a0-8478-13e0b63411d9)
- 23:33 - Deploy step starts
- 23:43 - Deploy step completes
- 23:52 - load tests complete
- 23:56 - smoketests-readonly complete

(2024-03-31)

- 00:03 - Wait for color switch step reached and manually approved
- 00:05 - Disabled `blue` api mappings `api` and `public-api`, east and west
- 00:06 - switch-colors
- 00:08 - delete-api-mappings
