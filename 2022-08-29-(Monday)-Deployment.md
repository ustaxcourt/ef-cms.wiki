## General Notes

This deployment contains a bugfix from Flexion.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9589

### Observations


### Timeline

(2022-08-29)

- 17:51 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2493)
- 23:38 - Tests pass
- 23:47 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3783/workflows/b6d0e70d-989d-4024-9e48-e385d1b924a5)
- 23:59 - Tests pass; deploy step starts

(2022-08-30)

- 00:08 - Deploy step completes
- 00:16 - Read-only smoketests pass
- 00:18 - Switched colors
- 00:19 - Disabled `green` api mappings `api` and `public-api`, east and west