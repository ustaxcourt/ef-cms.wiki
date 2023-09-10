## General Notes

This deployment contains the latest work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9998
- https://github.com/flexion/ef-cms/issues/10116

### Observations

### Timeline

(2023-09-09)

- 15:25 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3938)
- 23:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5922/workflows/bf16053e-7c49-45f4-8859-44e81ed37f24); deploy step starts
- 23:45 - Deploy step completes
- 23:54 - Load tests pass
- 23:57 - Read-only smoketests pass

(2023-09-10)

- 00:00 - Wait for color switch step reached and manually approved
- 00:04 - Switched colors
- 00:03 - Disabled `green` api mappings `api` and `public-api`, east and west