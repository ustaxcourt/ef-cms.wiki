## General Notes

This deployment contains the latest work from Flexion. See the [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10069

### Observations

### Timeline

(2023-08-07)

- 23:07 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3811)
- 23:25 - Tests pass
- 23:34 - Docker image 3.0.8 pulled from the staging ECR and re-tagged to the production ECR
- 23:34 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5620/workflows/0e9b2978-0840-4630-bf2d-721cea7478cd); deploy step starts
- 23:43 - Deploy step completes
- 23:52 - Load tests pass
- 23:55 - Read-only smoketests pass
- 23:58 - Wait for color switch step reached and manually approved

(2023-08-08)

- 00:01 - Switched colors
- 00:03 - Disabled `green` api mappings `api` and `public-api`, east and west