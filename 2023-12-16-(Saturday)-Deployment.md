## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10150
- https://github.com/flexion/ef-cms/issues/10176
- https://github.com/flexion/ef-cms/issues/10184
- https://github.com/flexion/ef-cms/issues/10194
- https://github.com/flexion/ef-cms/issues/10200




### Bug Fixes
- https://github.com/flexion/ef-cms/issues/10184


### Observations

_none_ 

### Timeline

(2023-12-16)

- 13:00 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4402)

(2023-12-17)

- 23:38 - Deployed docker container to prod ECR
- 23:40 - merged PR
- 00:11 - Load tests pass
- 00:14 - Read-only smoketests pass
- 00:18 - Wait for color switch step reached
- 00:19 - Switched colors
- 00:20 - Disabled `green` api mappings `api` and `public-api`, east and west
