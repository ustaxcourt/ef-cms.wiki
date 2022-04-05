## General Notes

This deployment contains a bugfix from Flexion.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9473

### Observations



### Timeline

(2022-04-04)

- 21:21 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2036)
- 21:36 - Tests pass
- 23:38 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3151/workflows/1fdf13f6-dc9c-4897-9e6a-4af23051246b)
- 23:46 - Tests pass; deploy step starts

(2022-04-05)

- 00:11 - Deploy step completes
- 00:17 - Read-only smoketests pass
- 00:19 - Switched colors
- 00:20 - Disabled `blue` api mappings `api` and `public-api`, east and west