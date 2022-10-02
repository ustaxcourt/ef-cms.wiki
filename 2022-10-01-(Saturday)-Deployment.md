## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/2379
- https://github.com/flexion/ef-cms/issues/9592
- https://github.com/flexion/ef-cms/issues/9621

### Observations

### Timeline

(2022-09-29)

- 14:36 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2599)
- 14:54 - Tests pass

(2022-10-01)

- 23:30 - Docker container version 2.6.0 built and published to the production ECR
- 23:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3897/workflows/a194533e-4d53-4a86-b860-a27d8d14e38a)
- 23:47 - Tests pass; deploy step starts
- 23:51 - Deploy step fails due to `Provider produced inconsistent final plan` Terraform error
- 23:53 - Build [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3897/workflows/cfc268a6-54b4-4e9b-af4e-623511113ecf)

(2022-10-02)

- 00:01 - Deploy step completes
- 00:07 - Read-only smoketests pass
- 00:09 - Switched colors
- 00:10 - Disabled `blue` api mappings `api` and `public-api`, east and west