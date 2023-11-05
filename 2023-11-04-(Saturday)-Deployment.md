## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) below.

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10169
- https://github.com/flexion/ef-cms/issues/10186
- https://github.com/flexion/ef-cms/issues/10191

### Observations

### Timeline

(2023-11-02)

- 16:46 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4175)

(2023-11-04)

- 23:33 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6395/workflows/e02dfe10-bb72-4ea2-95ec-40ce89322658); deploy step starts
- 23:42 - Deploy step completes
- 23:51 - Load tests pass
- 23:55 - Read-only smoketests pass
- 23:57 - Wait for color switch step reached
- 23:58 - Wait for color switch step manually approved

(2023-11-05)

- 00:01 - Switched colors
- 00:03 - Disabled `blue` api mappings `api` and `public-api`, east and west