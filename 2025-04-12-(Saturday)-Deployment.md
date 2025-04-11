## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10474

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10537
- https://github.com/flexion/ef-cms/issues/10526

### Observations


### Timeline

(2025-04-11)

- 13:00 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5975)
- 14:03 - Docker container version `4.3.37` built and published to the production ECR

(2025-04-12)

- 23:xx - Merged the PR [CircleCI Build](https://app.circleci.com/#)
- 23:xx - Deploy step completes
- 23:xx - Reindexing starts
- 23:xx - Reindexing completes
- 23:xx - Load tests pass
- 23:xx - Read-only smoketests pass
- 23:xx - Wait for color switch step reached
- 23:xx - Wait for color switch step manually approved

(2025-04-13)

- 00:xx - Switched colors