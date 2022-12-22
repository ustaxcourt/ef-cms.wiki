## General Notes

This deployment contains some bugfixes from Flexion.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9758
- https://github.com/flexion/ef-cms/issues/9759

### Observations


### Timeline

(2022-12-21)

- 18:34 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2937)
- 18:57 - Tests pass
- 23:43 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3904/workflows/ea78dbb1-4dbd-4957-b8d7-42b664998705)

(2022-12-22)

- 00:03 - Tests pass; deploy step starts
- 00:12 - Deploy step completes
- 00:17 - Read-only smoketests pass
- 00:22 - Wait for color switch step reached and manually approved
- 00:24 - Switched colors
- 00:26 - Disabled `green` api mappings `api` and `public-api`, east and west