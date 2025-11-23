​## General Notes

This release consists of two tandem deployments, containing the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9265

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/9243
- https://github.com/ustaxcourt/ef-cms/issues/9328
- https://github.com/ustaxcourt/ef-cms/issues/9329
- https://github.com/ustaxcourt/ef-cms/issues/9371

### Observations


### Timeline

(2025-11-21)

- 16:34 - Created the [Pull Request for the first deployment](https://github.com/ustaxcourt/ef-cms/pull/9415)
- 17:29 - Created the [Pull Request for the second deployment](https://github.com/ustaxcourt/ef-cms/pull/9416)
- 17:31 - Deployed docker image `4.3.57` to the production ECR

(2025-11-22)

- 23:42 - Merged the first deployment's PR - [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/16383/workflows/2034cdff-c76e-4f94-8a34-21c79549d94d)
- 23:49 - First deployment's deploy step completes
- 23:54 - First deployment's load tests pass
- 23:54 - First deployment's read-only smoketests pass
- 23:56 - First deployment's wait for color switch step reached
- 23:59 - First deployment's wait for color switch step manually approved

(2025-11-23)

- 00:07 - First deployment switched colors
- 00:10 - Merged the second deployment's PR - [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/16385/workflows/d517f2a2-7c0a-443c-8f0f-249369697ef5)
- 00:17 - Second deployment's deploy step completes
- 00:19 - Minute sheets migration runs successfully
- 00:22 - Second deployment's load tests pass
- 00:23 - Second deployment's read-only smoketests pass
- 00:25 - Second deployment's wait for color switch step reached and manually approved
- 00:33 - Second deployment switched colors