## General Notes

This deployment contains the latest assortment of work from Flexion.

### Observations

### Timeline

(2023-05-31)

- 14:46 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3606)

(2023-06-02)

- 14:50 - Docker image 3.0.4 built and published to the production ECR

(2023-06-03)

- 23:15 - Created dummy `pdf_generation` lambda bundles
- 23:20 - Ran account-specific terraform
- 23:22 - Ran environment-specific terraform
- 23:22 - Created the `use-external-pdf-generation` feature flag
- 23:23 - Created the `current-use-layers` and `deploying-use-layers` feature flags
- 23:33 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5373/workflows/a8e10ef3-941d-46a8-be18-0aace848fe1e); deploy step starts
- 23:42 - Deploy step completes
- 23:53 - Load tests pass
- 23:56 - Read-only smoketests pass
- 23:58 - Wait for color switch step reached and manually approved

(2023-06-04)

- 00:02 - Switched colors
- 00:03 - Disabled `blue` api mappings `api` and `public-api`, east and west