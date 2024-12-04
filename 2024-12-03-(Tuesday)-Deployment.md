## General Notes

This deployment contains a critical bug fix from Flexion. See below.

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10565

### Timeline

(2024-12-03)

- 13:23 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5620)
- 13:55 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9335/workflows/0f9e6848-824b-4f3a-af22-92a30c21c183)
- 14:03 - Deploy step completes
- 14:17 - Load tests pass
- 14:20 - Read-only smoketests pass
- 14:23 - Wait for color switch step reached

(2024-12-04)

- 00:05 - Wait for color switch step manually approved
- 00:08 - Switched colors
- 00:12 - Hotfix validated