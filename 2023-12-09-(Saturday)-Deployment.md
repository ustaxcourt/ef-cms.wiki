## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10011
- https://github.com/flexion/ef-cms/issues/10189
- https://github.com/flexion/ef-cms/issues/10187
- https://github.com/flexion/ef-cms/issues/10195
- https://github.com/flexion/ef-cms/issues/10189

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9739
- https://github.com/flexion/ef-cms/issues/10077
- https://github.com/flexion/ef-cms/issues/10140


### Observations

_none_ 

### Timeline

(2023-12-09)

- 11:39 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4402)

(2023-12-01)

- 16:53 Deployed docker container to prod ECR
- 17:02 update feature flag
- 17:06 deploy:environment-specific prod
- 17:30 updated smoketest user account password for circli-ci

(2023-12-03)

- 23:48 - [Merged the PR](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6653/workflows/95803aaf-8ecd-45f2-915b-4478a2d66680)
- 23:57 - Deploy step completes

(2023-12-04)
- 00:04 - Load tests fail
- 00:07 - Load tests restarted (default account pass in circle-ci updated to match secrets manager
- 00:13 - Load tests fail, restarted (updated password for petitionsclerk1 user in cognito)
- 00:17 - Load tests pass
- 00:19 - Read-only smoketests pass
- 00:22 - Wait for color switch step reached
- 00:25 - Switched colors
- 00:28 - Disabled `green` api mappings `api` and `public-api`, east and west
