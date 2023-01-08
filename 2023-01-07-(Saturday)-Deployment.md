## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9741
- https://github.com/flexion/ef-cms/issues/9746
- https://github.com/flexion/ef-cms/issues/9742
- https://github.com/flexion/ef-cms/issues/9667
- https://github.com/flexion/ef-cms/issues/2958
- https://github.com/flexion/ef-cms/issues/9669
- https://github.com/flexion/ef-cms/issues/9749

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9775
- https://github.com/flexion/ef-cms/issues/9683
- https://github.com/flexion/ef-cms/issues/9759

### Observations

### Timeline

(2022-12-27)

- 14:24 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2957)
- 14:52 - Tests pass

(2023-01-06)

- 17:09 - Docker image 2.15.0 built and published to the production ECR

(2023-01-07)

- 20:43 - Tests pass (via github actions)
- 20:45 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4376/workflows/e59dba1e-e088-4779-9d5f-ba7754660b19)
- 21:08 - Deploy step completes
- 21:08 - Migration starts
- 22:08 - Migration completes successfully

(2023-01-08)

- 01:13 - Re-indexing appears to be nearly complete
```
┌─────────┬───────────────────────┬────────────┬───────────┬──────┐
│ (index) │       indexName       │ countAlpha │ countBeta │ diff │
├─────────┼───────────────────────┼────────────┼───────────┼──────┤
│    0    │     'efcms-case'      │  1041682   │  1041682  │  0   │
│    1    │ 'efcms-case-deadline' │    6074    │   6076    │  2   │
│    2    │ 'efcms-docket-entry'  │  9781407   │  9781407  │  0   │
│    3    │    'efcms-message'    │  1561645   │  1561645  │  0   │
│    4    │     'efcms-user'      │   177557   │  177557   │  0   │
│    5    │   'efcms-work-item'   │  2592889   │  2592889  │  0   │
└─────────┴───────────────────────┴────────────┴───────────┴──────┘
Total Difference: -2 (15161254/15161256) 99.99%
```
- 01:15 - Wait for re-index step completes
- 01:19 - Read-only smoketests [fail](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4376/workflows/e59dba1e-e088-4779-9d5f-ba7754660b19/jobs/48443)
- 01:24 - New default account password is generated and stored in CircleCI
- 01:29 - Read-only smoketests are [re-tried](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4376/workflows/fe8ee2d0-83c0-43a9-b93b-447c240ebe41)
- 01:32 - Read-only smoketests pass
- 01:34 - Wait for color switch step reached and manually approved
- 01:37 - Switched colors
- 01:38 - Confirmed that the `updated-trial-status-types` feature flag is turned on
- 01:39 - Disabled `blue` api mappings `api` and `public-api`, east and west