## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10070

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10087
- https://github.com/flexion/ef-cms/issues/10090

### Observations

### Timeline

(2023-07-15)

- 23:48 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3747)

(2023-07-16)

- 00:30 - Tests pass
- 00:31 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5532/workflows/a4251f81-5663-4763-9d4f-dcc8a7d36f8f); deploy step starts
- 00:40 - Deploy step completes
- 00:49 - Load tests pass
- 00:52 - Read-only smoketests pass
- 00:56 - Wait for color switch step reached and manually approved
- 00:59 - Switched colors
- 01:00 - Disabled `blue` api mappings `api` and `public-api`, east and west