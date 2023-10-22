## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10161

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10144
- https://github.com/flexion/ef-cms/issues/10165
- https://github.com/flexion/ef-cms/issues/10177

### Observations

### Timeline

(2023-10-21)

- 16:06 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4114)
- 16:28 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6244/workflows/c640bb19-520b-4c3f-86b4-944514a2f73e); deploy step starts
- 16:52 - Deploy step completes
- 17:00 - Migration starts
- 17:57 - Migration completes
- 18:00 - Re-indexing starts
- 23:35 - Wait for re-index step completes
- 23:39 - Load tests pass
- 23:42 - Read-only smoketests pass
- 23:44 - Wait for color switch step reached
- 23:58 - Wait for color switch step manually approved

(2023-10-22)

- 00:02 - Switched colors
- 00:04 - Disabled `blue` api mappings `api` and `public-api`, east and west