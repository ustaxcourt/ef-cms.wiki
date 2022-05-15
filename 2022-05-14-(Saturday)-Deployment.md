## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) and [bugfixes](#bugfixes) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9482
- https://github.com/flexion/ef-cms/issues/9485

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9486

### Observations



### Timeline

- 22:39 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2121)
- 22:55 - Tests pass
- 23:06 - Docker container version 1.5.0 built and published to the production ECR
- 23:23 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3430/workflows/fef28ded-42e3-4524-851b-e02f8777117b)
- 23:32 - Tests pass; deploy step starts
- 23:56 - Deploy step completes
- 00:01 - Read-only smoketests pass
- 00:03 - Switched colors
- 00:04 - Disabled `green` api mappings `api` and `public-api`, east and west