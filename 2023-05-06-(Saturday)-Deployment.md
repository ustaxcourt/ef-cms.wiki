## General Notes

This deployment contains the latest assortment of work from Flexion.

### Observations

### Timeline

(2023-05-04)

- 16:36 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3535)

(2023-05-06)

- 23:27 - Docker image 3.0.3 built and published to the production ECR
- 23:28 - NodeJS version information written to the production deploy table
- 23:33 - PR checks pass
- 23:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5288/workflows/d095bb48-d4dd-4a55-911d-8847d4be8334); deploy step starts
- 23:48 - Deploy step completes
- 23:58 - Read-only smoketests pass
- 23:59 - Deployment fails at `deploy-switch-colors-cron` step


(2023-05-07)

- 00:26 - [PR #3543](https://github.com/ustaxcourt/ef-cms/pull/3543) created to fix `deploy-switch-colors-cron` terraform
- 01:11 - PR checks pass
- 01:11 - [PR #3544](https://github.com/ustaxcourt/ef-cms/pull/3544) created to deploy to production, checks bypassed
- 01:11 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5293/workflows/4f457dfe-a04e-4f5e-9468-ffe8ca3c4d4f); deploy step starts
- 01:20 - Deploy step completes
- 01:31 - Read-only smoketests pass
- 01:33 - Wait for color switch step reached and manually approved
- 01:37 - Switched colors
- 01:38 - Disabled `blue` api mappings `api` and `public-api`, east and west