## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9995
- https://github.com/ustaxcourt/ef-cms/issues/10049

### Observations

### Timeline

(2023-09-23)

- 20:26 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3996)
- 23:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6024/workflows/f9df34db-d53b-4233-8a3c-741b72142ed8); deploy step starts
- 23:44 - Deploy step completes
- 23:53 - Load tests pass
- 23:56 - Read-only smoketests pass
- 23:58 - Wait for color switch step reached and manually approved

(2023-09-24)

- 00:02 - Switched colors
- 00:04 - Disabled `green` api mappings `api` and `public-api`, east and west