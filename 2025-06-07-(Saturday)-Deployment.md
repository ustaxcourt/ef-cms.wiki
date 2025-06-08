## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10419
- https://github.com/flexion/ef-cms/issues/10436

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10643

### Observations


### Timeline

(2025-06-06)

- 19:30 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/6111)

(2025-06-07)

- 23:24 - Docker container version `4.3.40` built and published to the production ECR
- 23:25 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10383/workflows/4107f30e-b6fe-4be1-b260-c258e3139f7b)
- 23:37 - Deploy step completes
- 23:47 - Load tests fail

(2025-06-08)

- 00:38 - Password set for loadtest user in production cognito
- 00:40 - Build restarted [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10384/workflows/6e7c9315-7964-497f-b181-8850da65563d)
- 00:46 - Wait for color switch step reached
- 00:50 - Wait for color switch step manually approved
- 00:55 - Switched colors