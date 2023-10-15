## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9788
- https://github.com/flexion/ef-cms/issues/10039
- https://github.com/flexion/ef-cms/issues/10126
- https://github.com/flexion/ef-cms/issues/10159
- https://github.com/flexion/ef-cms/issues/10160

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10136
- https://github.com/flexion/ef-cms/issues/10158
- https://github.com/flexion/ef-cms/issues/10170

### Observations

### Timeline

(2023-10-13)

- 16:04 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4089)

(2023-10-14)

- 23:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6200/workflows/7355693e-f786-40cb-8890-6ef57999e0d0); deploy step starts
- 23:35 - Deploy fails; docker container missing
- 23:48 - Docker container unable to be built; pulled container from staging and re-tagged on prod
- 23:48 - Deploy [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6200/workflows/c05b3338-7eb4-48c6-96e6-c08c906cd6c5)
- 23:57 - Deploy step completes

(2023-10-15)

- 00:08 - Load tests pass
- 00:11 - Read-only smoketests pass
- 00:14 - Wait for color switch step reached
- 00:18 - Wait for color switch step manually approved
- 00:21 - Switched colors
- 00:23 - Disabled `green` api mappings `api` and `public-api`, east and west