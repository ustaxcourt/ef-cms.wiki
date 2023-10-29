## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10152
- https://github.com/flexion/ef-cms/issues/10182

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10158

### Observations

### Timeline

(2023-10-28)

- 12:42 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4141)
- 23:34 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6310/workflows/ff33f659-c7be-4f53-8e86-926e2a8d4436); deploy step starts
- 23:43 - Deploy step completes
- 23:54 - Load tests pass
- 23:57 - Read-only smoketests pass
- 23:59 - Wait for color switch step reached and manually approved

(2023-10-29)

- 00:03 - Switched colors
- 00:04 - Disabled `green` api mappings `api` and `public-api`, east and west