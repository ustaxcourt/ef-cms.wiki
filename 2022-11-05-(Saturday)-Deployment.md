## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9493
- https://github.com/flexion/ef-cms/issues/9587

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9649
- https://github.com/flexion/ef-cms/issues/9680

### Observations

- Perhaps read-only smoke tests should happen after the cron, and before the color switch. Additionally, perhaps we should only enable that color's api endpoints after the cron and before the read-only smoke tests.

### Timeline

(2022-11-03)

- 17:15 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2763)
- 17:33 - Tests pass
- 21:39 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4042/workflows/fdb02759-ca9d-4474-b3dc-d59e6f5d2ecc)
- 21:48 - Tests pass; deploy step starts
- 21:56 - Deploy step completes
- 22:02 - Read-only smoketests pass

(2022-11-06)

- 00:04 - Switched colors
- 00:05 - Disabled `blue` api mappings `api` and `public-api`, east and west