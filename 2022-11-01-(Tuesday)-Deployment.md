## General Notes

This deployment contains a bugfix from Flexion.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9687

### Observations


### Timeline

(2022-11-01)

- 20:58 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2749)
- 21:16 - Tests pass
- 23:28 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3904/workflows/ea78dbb1-4dbd-4957-b8d7-42b664998705)
- 23:37 - Tests pass; deploy step starts
- 23:45 - Deploy step completes
- 23:48 - Read-only smoketests pass

(2022-11-02)

- 00:04 - Switched colors
- 00:05 - Disabled `green` api mappings `api` and `public-api`, east and west