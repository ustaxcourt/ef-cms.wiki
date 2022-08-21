## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9479
- https://github.com/flexion/ef-cms/issues/9576
- https://github.com/flexion/ef-cms/issues/9577
- https://github.com/flexion/ef-cms/issues/9578

### Observations

### Timeline

(2022-08-20)

- 22:30 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2458)
- 22:47 - Tests pass
- 23:30 - Stamp disposition feature flag enabled in the production deploy table
- 23:39 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3755/workflows/52052ef1-052c-45e9-b31c-a6abdb230216)
- 23:50 - Build failed due to [failing cypress test](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3755/workflows/52052ef1-052c-45e9-b31c-a6abdb230216/jobs/39949)
- 23:52 - Re-ran failed `e2e-cypress` test [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3755/workflows/3dce9b70-b7c3-46e5-a56f-c5e7f588249b)
- 23:57 - All tests pass; deploy step starts

(2022-08-21)

- 00:06 - Deploy step completes
- 00:13 - Read-only smoketests pass
- 00:16 - Switched colors
- 00:17 - Disabled `green` api mappings `api` and `public-api`, east and west