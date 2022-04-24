## General Notes

This deployment contains the latest assortment of work from Flexion. See [the stories below](#feature-stories).

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9470
- https://github.com/flexion/ef-cms/issues/9481

### Observations



### Timeline

- 22:53 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2100)
- 23:05 - Tests pass
- 23:44 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3320/workflows/7b90827f-c8b2-46b8-bb39-55389166ee23)
- 23:52 - Tests pass; deploy step starts
- 00:01 - Deploy step fails (S3 bucket policy was present but not expected)
- 00:12 - S3 bucket policy removed
- 00:17 - Deploy step re-started [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3320/workflows/7b90827f-c8b2-46b8-bb39-55389166ee23)
- 00:29 - Deploy step completes
- 00:35 - Read-only smoketests pass
- 00:36 - Switched colors
- 00:38 - Disabled `blue` api mappings `api` and `public-api`, east and west
- 00:48 - S3 bucket policy replaced