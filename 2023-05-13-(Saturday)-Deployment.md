## General Notes

This deployment contains the latest assortment of work from Flexion. See the [story](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/3557

### Observations

### Timeline

(2023-05-12)

- 23:47 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3556)

(2023-05-13)

- 23:31 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5312/workflows/82df82eb-534d-4e45-8549-279444b59cc3); deploy step starts
- 23:53 - Deploy step completes

(2023-05-14)

- 00:01 - Load tests [fail](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5312/workflows/82df82eb-534d-4e45-8549-279444b59cc3/jobs/52581#step-110-15) due to missing user `petitionsclerk1@example.com`
- 00:14 - Missing user created in production
- 00:15 - Re-started the [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5312/workflows/67d1cefd-686b-4634-9c0c-7a597a21d2bd)
- 00:18 - Load tests pass
- 00:21 - Read-only smoketests pass
- 00:24 - Wait for color switch step manually approved
- 00:28 - Switched colors
- 00:29 - Disabled `blue` api mappings `api` and `public-api`, east and west