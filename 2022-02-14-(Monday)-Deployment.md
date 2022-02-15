## General Notes

This deployment contains a bugfix from Flexion.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9421

### Observations



### Timeline

- 16:52 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1906)
- 17:09 - Tests pass
- 22:59 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3151/workflows/1fdf13f6-dc9c-4897-9e6a-4af23051246b)
- 23:08 - Tests pass; deploy step starts
- 23:38 - Deploy step completes
- 23:45 - Read-only smoketests pass
- 23:47 - Switched colors
- 23:52 - Disabled `green` api mappings `api` and `public-api`, east and west