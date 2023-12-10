## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10011
- https://github.com/flexion/ef-cms/issues/10189

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9739
- https://github.com/flexion/ef-cms/issues/10077
- https://github.com/flexion/ef-cms/issues/10140


### Observations

_none_ 

### Timeline

(2023-12-09)

- 23:39 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4402)

(2023-12-10)

- 23:52 Deployed docker container to prod ECR

(2023-12-11)

- 00:08 - Load tests pass
- 00:11 - Read-only smoketests pass
- 00:17 - Wait for color switch step reached
- 00:19 - Switched colors
- 00:20 - Disabled `green` api mappings `api` and `public-api`, east and west
