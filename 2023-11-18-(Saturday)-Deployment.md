## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10160
- https://github.com/flexion/ef-cms/issues/10172
- https://github.com/flexion/ef-cms/issues/10180
- https://github.com/flexion/ef-cms/issues/10190


### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10188
- https://github.com/flexion/ef-cms/issues/10192

### Observations

### Timeline

(2023-11-17)

- 12:42 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4271)

(2023-11-18)

- 22:23 - Executed script to set up new ES indices


(2023-11-19)

- 00:22 - Reindexing complete.
- 00:26 - Deployed docker container to prod ECR
- 00:32 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6556/workflows/7c3e58b4-f803-4e5a-becb-06233a2af6fc); deploy step starts
- 00:41 - Deploy step completes
- 00:50 - Load tests pass
- 00:54 - Read-only smoketests pass
- 00:56 - Wait for color switch step reached
- 00:59 - Switched colors
- 01:07 - Disabled `green` api mappings `api` and `public-api`, east and west