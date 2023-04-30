## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9809
- https://github.com/flexion/ef-cms/issues/9860

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9994
- https://github.com/flexion/ef-cms/issues/10004
- https://github.com/flexion/ef-cms/issues/10006

### Observations

### Timeline

(2023-04-28)

- 19:47 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3511)

(2023-04-29)

- 23:32 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5209/workflows/92ea8f6e-6902-44ed-bde0-ac7bed25cf5d); deploy step starts
- 23:41 - Deploy step completes
- 23:52 - Read-only smoketests pass
- 23:58 - Wait for color switch step manually approved

(2023-04-30)

- 00:01 - Switched colors
- 00:02 - Disabled `green` api mappings `api` and `public-api`, east and west