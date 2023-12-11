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

(2023-12-01)

- 23:39 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4357)

(2023-12-02)

- 23:57 Deployed docker container to prod ECR

(2023-12-03)

- 00:08 - Load tests fail
- 00:13 - Load tests pass
- 00:19 - Smoketests-readonly pass
- 00:23 - Wait for color switch step reached
- 00:25 - Switched colors
- 00:26 - Disabled `blue` api mappings `api` and `public-api`, east and west
