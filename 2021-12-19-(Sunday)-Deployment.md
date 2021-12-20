## General Notes

This deployment mainly consists of the latest batch of work from Flexion. See [the stories below](#feature-stories).

### Bugfixes

- https://github.com/flexion/ef-cms/issues/8927
- https://github.com/flexion/ef-cms/issues/8949
- https://github.com/flexion/ef-cms/issues/8925
- https://github.com/ustaxcourt/ef-cms/issues/1830

### Feature Stories

- https://github.com/flexion/ef-cms/issues/8714
- https://github.com/flexion/ef-cms/issues/9225
- https://github.com/flexion/ef-cms/issues/9210
- https://github.com/flexion/ef-cms/issues/9261
- https://github.com/flexion/ef-cms/issues/9211

### Observations



### Timeline

- 21:45 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1855)
- 21:48 - Ran script to setup boolean values in prod deploy table
- 21:49 - Ensure `external-opinion-search-enabled` flag is `false` (SOON!)
- 22:02 - Tests pass
- 22:08 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3078/workflows/fc5b344e-43c7-4476-ae20-34d6e9b5bae8)
- 22:18 - Tests pass; deploy step starts
- 22:36 - Deploy step fails
- 22:39 - Failing step manually mitigated, deploy re-started from failed step
- 22:54 - Deploy step completes
- 23:02 - Readonly Smoketests pass
- 23:05 - Switched colors
- 23:26 - Noticed data in the `efcms-prod-beta` dynamodb table before manual deletion, will review with the team on Monday, December 20, 2021
- 23:41 - Disable `blue` api mappings `api` and `public-api`, east and west