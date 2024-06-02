## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10281
- https://github.com/flexion/ef-cms/issues/10361

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10385
- https://github.com/flexion/ef-cms/issues/10383
- https://github.com/flexion/ef-cms/issues/10381


### Observations

### Timeline

(2024-05-31)

- xx:xx - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4931)
- xx:xx - Deployed docker container `4.0.6` to prod ECR

(2024-06-01)

- 23:xx - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/7966/workflows/c65109f9-3787-4c79-9e8c-06d70d92649a)
- 23:xx - Deploy step completes
- 23:xx - load tests complete
- 23:xx - smoketests-readonly complete
- 23:xx - Wait for color switch step reached and manually approved

(2024-06-02)
- 00:xx - switch-colors green -> blue
- 00:xx - delete-api-mappings
- 00:xx - user account removal script complete

