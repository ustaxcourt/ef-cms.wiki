## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bugfixes](#bugfixes) and [stories](#feature-stories) below.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9492

### Feature Stories

- https://github.com/flexion/ef-cms/issues/8255
- https://github.com/flexion/ef-cms/issues/9342
- https://github.com/flexion/ef-cms/issues/9356

### Observations



### Timeline

- 23:25 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2149)
- 23:45 - S3 bucket policy removed
- 23:49 - Tests pass
- 23:50 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3369/workflows/cbe7b4fb-26b0-4f7f-9287-eee4fa286752)
- 23:59 - Tests pass; deploy step starts
- 00:25 - Deploy step completes
- 00:31 - Read-only smoketests pass
- 00:33 - Switched colors
- 00:34 - Disabled `blue` api mappings `api` and `public-api`, east and west
- 00:38 - Stuffer notices uploaded to S3
- 00:39 - S3 bucket policy replaced