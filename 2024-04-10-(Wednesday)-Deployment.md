## General Notes

This deployment contains a maintenance update.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10007


### Observations

### Timeline

(2024-04-09)

- 11:46 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4803)
- 23:42 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7706/workflows/59256382-b718-4ee5-b184-1d422e5f619a)
- 23:43 - Deploy step starts
- 23:54 - Deploy step completes

(2024-04-10)
- 00:04 - load tests complete
- xx:xx - smoketests-readonly complete
- 00:03 - Wait for color switch step reached and manually approved
- 00:05 - Disabled `blue` api mappings `api` and `public-api`, east and west
- 00:06 - switch-colors
- 00:08 - delete-api-mappings
