## General Notes

This deployment consists of the latest batch of work from Flexion. See [the bugfixes below](#bugfixes).

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9323
- https://github.com/flexion/ef-cms/issues/9365
- https://github.com/flexion/ef-cms/issues/9401
- https://github.com/flexion/ef-cms/issues/9404

### Observations

- Account-specific terraform overwrote the `snapshot-access` role ARN because it was set up outside of terraform. Will add an OpEx task to define this ARN in terraform and re-deploy.

### Timeline

(2022-03-04)
- 17:58 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1949)
- 18:09 - Tests pass

(2022-03-05)
- 21:24 - Ran the account-specific terraform
- 22:24 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3194/workflows/b4930c78-2ca9-4f8d-a8fa-63f639b2f0f8)
- 22:24 - Tests fail initially due to a missing container image
- 22:39 - Built a new deployment container and pushed it to ECR
- 22:40 - Resumed tests
- 22:48 - Tests pass; deploy step starts
- 23:-- - Deploy step completes
- 00:-- - Readonly Smoketests pass
- 00:-- - Switched colors
- 00:-- - Disabled `green` api mappings `api` and `public-api`, east and west