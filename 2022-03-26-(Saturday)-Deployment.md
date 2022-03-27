## General Notes

This deployment contains the latest assortment of work from Flexion. See [the stories below](#feature-stories).

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9326
- https://github.com/flexion/ef-cms/issues/8507
- https://github.com/flexion/ef-cms/issues/9093
- https://github.com/flexion/ef-cms/issues/9429

### Observations

- Docker container could have been published to the production registry after it was confirmed to be working in the staging environment.

### Timeline

- 21:27 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1989)
- 21:39 - Tests pass
- 23:10 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3229/workflows/e2fe1843-7136-4864-be8b-1f4356380882)
- 23:15 - Pushed build container tag 1.1.0 to production ECR
- 23:17 - Restarted the [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3229/workflows/e893391f-569a-4d4a-8aba-f5b6f5e08e5f)
- 23:25 - Integration tests fail
- 23:29 - Restarted the [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3229/workflows/46fd9cd0-b87f-4602-bc99-9ee5b138de41)
- 23:37 - Tests pass; deploy step starts
- 00:01 - Deploy step completes
- 00:07 - Read-only smoketests pass
- 00:08 - Switched colors
- 00:09 - Disabled `green` api mappings `api` and `public-api`, east and west