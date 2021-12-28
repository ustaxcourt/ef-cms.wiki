## General Notes

This deployment consists of three bugfixes from Flexion.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9161
- https://github.com/flexion/ef-cms/issues/9278
- https://github.com/flexion/ef-cms/issues/9306

### Observations



### Timeline

- 18:38 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1865)
- 18:53 - Tests pass
- 23:24 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3090/workflows/f9dfd22d-8be3-4bc5-b00b-196dffa78d6a)
- 23:33 - Tests pass; deploy step starts
- 00:04 - Deploy step completes
- 00:11 - Readonly Smoketests pass
- 00:13 - Switched colors
- 00:22 - Disable `green` api mappings `api` and `public-api`, east and west