## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9864
- https://github.com/flexion/ef-cms/issues/9989

### Observations

### Timeline

(2023-04-21)

- 17:32 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3481)
- 18:07 - Tests pass

(2023-04-22)

- 23:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5153/workflows/e5bb77d5-5081-4a51-8321-d3bce445d858); deploy step starts
- 23:43 - Deploy step completes
- 23:52 - Read-only smoketests pass
- 23:58 - Wait for color switch step manually approved

(2023-04-23)

- 00:01 - Switched colors
- 00:02 - Disabled `blue` api mappings `api` and `public-api`, east and west