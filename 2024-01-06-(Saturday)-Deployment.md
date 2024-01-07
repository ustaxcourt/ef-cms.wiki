## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10151
- https://github.com/flexion/ef-cms/issues/10185
- https://github.com/flexion/ef-cms/issues/10205


### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/4513
- https://github.com/flexion/ef-cms/issues/10231
- https://github.com/flexion/ef-cms/issues/10229
- https://github.com/flexion/ef-cms/issues/10222
- https://github.com/flexion/ef-cms/issues/10204


### Observations

_none_ 

### Timeline

(2024-1-5)

- 17:03 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4517)
- 18:24 - Deployed docker container to prod ECR

(2024-1-6)

- 23:43 - merged PR
- 23:57 - Load tests pass

(2024-1-7)

- 00:04 - Read-only smoketests pass
- 00:06 - Wait for color switch step reached
- 00:10 - Switched colors
- 00:11 - Disabled `green` api mappings `api` and `public-api`, east and west
