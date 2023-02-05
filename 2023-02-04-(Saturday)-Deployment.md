## General Notes

This deployment contains the latest work from Flexion. See the [story](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9664

### Observations

### Timeline

(2023-01-26)

- 11:22 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3048)
- 11:50 - Tests pass

(2023-02-04)

- 23:38 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4512/workflows/2c194513-54bc-4574-a316-bd0fdaa60d36); deploy step starts
- 23:55 - Deploy step completes

(2023-02-05)

- 00:08 - Read-only smoketests pass
- 00:13 - Wait for color switch step reached and manually approved
- 00:15 - Switched colors
- 00:17 - Disabled `blue` api mappings `api` and `public-api`, east and west