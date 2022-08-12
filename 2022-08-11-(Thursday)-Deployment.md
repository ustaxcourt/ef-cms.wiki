## General Notes

This deployment contains a bugfix from Flexion.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9569

### Observations


### Timeline

(2022-08-11)

- 20:26 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2425)
- 20:43 - Tests pass
- 23:45 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3713/workflows/e6e91803-a394-4501-996c-ae7e4326d2bb)
- 23:59 - Tests pass; deploy step starts

(2022-08-12)

- 00:08 - Deploy step completes
- 00:16 - Read-only smoketests pass
- 00:18 - Switched colors
- 00:19 - Disabled `green` api mappings `api` and `public-api`, east and west