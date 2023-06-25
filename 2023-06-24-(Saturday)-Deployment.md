## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9784
- https://github.com/flexion/ef-cms/issues/9785
- https://github.com/flexion/ef-cms/issues/10018
- https://github.com/flexion/ef-cms/issues/10043

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10061
- https://github.com/flexion/ef-cms/issues/10072

### Observations

### Timeline

(2023-06-23)

- 21:20 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3689)
- 23:44 - Docker image 3.0.5 built and published to the production ECR
- 23:47 - Ran environment-specific terraform

(2023-06-24)

- 17:02 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5465/workflows/147a84f8-2883-4ce6-8f31-62137c2f27a1)
- 17:04 - Deployment failed
- 17:06 - Empty `alpha` tables deleted, west and east
- 17:14 - Workflow [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5465/workflows/77c9b344-8de5-44d1-9dde-3b13da240700)
- 17:38 - Deploy step completes
- 17:44 - Migration starts
- 18:42 - Migration completes
- 18:46 - Re-indexing starts

(2023-06-25)

- 01:01 - Re-indexing is over 99% complete
```
┌─────────┬───────────────────────┬────────────┬───────────┬───────┐
│ (index) │       indexName       │ countAlpha │ countBeta │ diff  │
├─────────┼───────────────────────┼────────────┼───────────┼───────┤
│    0    │     'efcms-case'      │  1047586   │  1052642  │ 5056  │
│    1    │ 'efcms-case-deadline' │    4303    │   4329    │  26   │
│    2    │ 'efcms-docket-entry'  │  9933824   │  9985377  │ 51553 │
│    3    │    'efcms-message'    │  1683985   │  1693247  │ 9262  │
│    4    │     'efcms-user'      │   183376   │  184296   │  920  │
│    5    │   'efcms-work-item'   │  2955421   │  2984921  │ 29500 │
└─────────┴───────────────────────┴────────────┴───────────┴───────┘
Total Difference: -96317 (15808495/15904812) 99.39%
```
- 01:34 - Wait for re-index step completes
- 01:39 - Load tests pass
- 01:43 - Read-only smoketests fail
- 01:46 - Smoketests [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5465/workflows/1de4cb8c-0a53-466a-9569-f57370d440f5)
- 01:48 - Read-only smoketests pass
- 01:51 - Wait for color switch step reached and manually approved
- 01:53 - Switched colors
- 01:55 - Disabled `blue` api mappings `api` and `public-api`, east and west