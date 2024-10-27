## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10261

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10313
- https://github.com/flexion/ef-cms/issues/10518

### Observations


### Timeline

(2024-10-26)

- 23:07 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5488)
- 23:17 - Docker container version `4.3.14` built and published to the production ECR
- 23:31 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9045/workflows/f58b712f-6ea7-48a6-86b1-e5ace2d5ee23)
- 23:39 - Deploy step completes
- 23:48 - Load tests pass
- 23:52 - Read-only smoketests pass
- 23:54 - Wait for color switch step reached
- 23:58 - Wait for color switch step manually approved

(2024-10-27)

- 00:02 - Switched colors