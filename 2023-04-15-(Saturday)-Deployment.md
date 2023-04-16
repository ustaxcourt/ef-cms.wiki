## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9877
- https://github.com/flexion/ef-cms/issues/9968

### Observations

### Timeline

(2023-04-15)

- 13:05 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3458)
- 13:42 - Tests pass
- 23:33 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5120/workflows/1d355474-f0eb-4617-a260-cbc23becb5b9); deploy step starts
- 23:42 - Deploy step completes
- 23:53 - Read-only smoketests pass
- 23:58 - Wait for color switch step manually approved

(2023-04-16)

- 00:01 - Switched colors
- 00:02 - Disabled `green` api mappings `api` and `public-api`, east and west