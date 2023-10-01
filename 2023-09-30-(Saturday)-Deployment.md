## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10054

### Observations

### Timeline

(2023-09-30)

- 23:29 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4027)
- 23:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/6080/workflows/1d757906-d01b-4585-875b-e9b0d586f7d1); deploy step starts
- 23:45 - Deploy step completes
- 23:54 - Load tests pass
- 23:57 - Read-only smoketests pass
- 23:59 - Wait for color switch step reached and manually approved

(2023-10-01)

- 00:03 - Switched colors
- 00:04 - Disabled `blue` api mappings `api` and `public-api`, east and west