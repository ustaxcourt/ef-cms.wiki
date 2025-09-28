## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/8764
- https://github.com/ustaxcourt/ef-cms/issues/8937
- https://github.com/ustaxcourt/ef-cms/issues/8990

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/9195

### Observations


### Timeline

(2025-09-26)

- 15:13 - Created the [Pull Request for the first deployment](https://github.com/ustaxcourt/ef-cms/pull/9216)
- 15:43 - Created the [Pull Request for the second deployment](https://github.com/ustaxcourt/ef-cms/pull/9217)

(2025-09-27)

- 20:45 - Deployed docker image `4.3.53` to the production ECR
- 20:48 - Merged the first deployment's PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/14535/workflows/1b324d6c-8398-4f5c-8af4-85fd5f09dc7a)
- 20:50 - OpenSearch engine upgrade begins
- 21:22 - OpenSearch engine upgrade completes
- 21:29 - First deployment's deploy step completes
- 21:30 - Postgres expand (1) migration begins
- 21:52 - Postgres expand (1) migration completes
- 21:56 - First deployment's load tests pass
- 21:56 - First deployment's read-only smoketests pass
- 21:59 - First deployment's wait for color switch step reached and manually approved
- 22:01 - First deployment switched colors
- 22:04 - Merged the second deployment's PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/14537/workflows/1d2f4d4e-ad25-43ab-b9f2-8f1fa2bb4fc4)
- 22:11 - Second deployment's deploy step completes
- 22:12 - Postgres expand (2) migration begins
- 22:39 - Postgres expand (2) migration completes
- 22:43 - Second deployment's load tests pass
- 22:43 - Second deployment's read-only smoketests pass
- 22:45 - Second deployment's wait for color switch step reached and manually approved
- 22:47 - Second deployment switched colors
- 22:48 - Postgres contract migration completes