## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10262
- https://github.com/ustaxcourt/ef-cms/issues/10217
- https://github.com/ustaxcourt/ef-cms/issues/10218

### Observations

### Timeline

(2024-03-08)

- 17:20 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4720)

(2024-03-10)

- 01:27 - Deployed Docker container `3.1.4` to the Production ECR
- 01:28 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7522/workflows/45ffc3c7-6954-4f7c-b117-537ee1a646b3); deploy step starts
- 01:38 - Deploy step completes
- 01:47 - Load tests pass
- 01:50 - Read-only smoketests pass
- 01:54 - Wait for color switch step reached and manually approved
- 01:57 - Switched colors
- 01:58 - Disabled `green` api mappings `api` and `public-api`, east and west