## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10408

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10556

### Observations


### Timeline

(2024-11-23)

- 22:26 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5588)
- 23:11 - Docker container version `4.3.18` built and published to the production ECR
- 23:27 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9288/workflows/248188be-7f79-4265-9c25-c43937264994)
- 23:35 - Deploy step completes
- 23:49 - Load tests pass
- 23:53 - Read-only smoketests pass
- 23:55 - Wait for color switch step reached
- 23:57 - Wait for color switch step manually approved

(2024-11-24)

- 00:01 - Switched colors