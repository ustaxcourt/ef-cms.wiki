## General Notes

This deployment contains the latest work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9970
- https://github.com/flexion/ef-cms/issues/10076

### Observations

### Timeline

(2023-07-29)

- 16:44 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3048)
- 23:12 - Tests pass
- 23:15 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5601/workflows/94e1e269-0897-46de-82a5-a8a776b88995); deploy step starts
- 23:26 - Deploy step completes
- 23:35 - Load tests pass
- 23:37 - Read-only smoketests pass
- 23:39 - Wait for color switch step reached
- 23:58 - Wait for color switch step manually approved

(2023-07-30)

- 00:02 - Switched colors
- 00:03 - Disabled `blue` api mappings `api` and `public-api`, east and west