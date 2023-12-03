## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10011
- https://github.com/flexion/ef-cms/issues/10174
- https://github.com/flexion/ef-cms/issues/10183
- https://github.com/flexion/ef-cms/issues/10196

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9739
- https://github.com/flexion/ef-cms/issues/10077
- https://github.com/flexion/ef-cms/issues/10140


### Observations

_none_ 

### Timeline

(2023-11-29)

- 16:36 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4337)
(2023-12-01)
- 16:53 Deployed docker container to prod ECR
- 17:02 update feature flag
- 17:06 deploy:environment-specific prod
- 17:30 updated smoketest user account password for circli-ci

(2023-12-02)

- 22:xx - (item goes here)


(2023-12-03)

- 00:xx - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6556/workflows/7c3e58b4-f803-4e5a-becb-06233a2af6fc); deploy step starts
- 00:xx - Deploy step completes
- 00:xx - Load tests pass
- 00:xx - Read-only smoketests pass
- 00:xx - Wait for color switch step reached
- 00:xx - Switched colors
- 01:07 - Disabled `green` api mappings `api` and `public-api`, east and west
