## General Notes

This deployment contains the latest work from Flexion. See the [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10069

### Observations

### Timeline

(2023-08-19)

- 22:40 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3860)
- 20:47 - Docker image 3.0.10 pushed to the production ECR
- 23:xx - Tests pass
- 23:34 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5620/workflows/0e9b2978-0840-4630-bf2d-721cea7478cd); deploy step starts
- 23:xx - Deploy step completes
- 23:xx - Load tests pass
- 23:xx - Read-only smoketests pass
- 23:xx - Wait for color switch step reached and manually approved

(2023-08-20)

- 00:xx - Switched colors
- 00:xx - Disabled `green` api mappings `api` and `public-api`, east and west