## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9998
- https://github.com/ustaxcourt/ef-cms/issues/10110
- https://github.com/ustaxcourt/ef-cms/issues/3948

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10024
- https://github.com/flexion/ef-cms/issues/10065
- https://github.com/flexion/ef-cms/issues/10114
- https://github.com/flexion/ef-cms/issues/10141
- https://github.com/flexion/ef-cms/issues/10143
- https://github.com/flexion/ef-cms/issues/10144
- https://github.com/flexion/ef-cms/issues/10145

### Observations

### Timeline

(2023-09-15)

- 17:07 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3747)

(2023-09-16)

- 23:26 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5982/workflows/e810cf38-5fca-4bca-bcb2-85105d74899f); deploy step starts
- 23:37 - Deploy step completes
- 23:46 - Load tests pass
- 23:49 - Read-only smoketests pass
- 23:58 - Wait for color switch step reached and manually approved

(2023-09-17)

- 00:01 - Switched colors
- 00:02 - Disabled `blue` api mappings `api` and `public-api`, east and west