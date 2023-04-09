## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9614
- https://github.com/flexion/ef-cms/issues/9700
- https://github.com/flexion/ef-cms/issues/9803

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9796
- https://github.com/ustaxcourt/ef-cms/issues/3401

### Observations

### Timeline

(2023-04-07)

- 11:24 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3422)
- 11:56 - Tests pass
- 15:10 - Docker image 2.24.0 built and published to the production ECR

(2023-04-08)

- 19:24 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5079/workflows/507e7590-6bbb-4f94-8182-a7c171115560)
- 19:48 - Deploy step completes
- 19:48 - Migration starts
- 20:50 - Migration completes

(2023-04-09)

- 00:12 - Re-indexing appears to be nearly complete
```
┌─────────┬───────────────────────┬────────────┬───────────┬──────┐
│ (index) │       indexName       │ countAlpha │ countBeta │ diff │
├─────────┼───────────────────────┼────────────┼───────────┼──────┤
│    0    │     'efcms-case'      │  1047693   │  1047693  │  0   │
│    1    │ 'efcms-case-deadline' │    4924    │   4925    │  1   │
│    2    │ 'efcms-docket-entry'  │  9895873   │  9895873  │  0   │
│    3    │    'efcms-message'    │  1639703   │  1639703  │  0   │
│    4    │     'efcms-user'      │   180926   │  180926   │  0   │
│    5    │   'efcms-work-item'   │  2820053   │  2820121  │  68  │
└─────────┴───────────────────────┴────────────┴───────────┴──────┘
Total Difference: -69 (15589172/15589241) 99.99%
```
- 00:15 - Wait for re-index step completes
- 00:19 - Read-only smoketests pass
- 00:22 - Wait for color switch step reached and manually approved
- 00:26 - Switched colors
- 00:27 - Disabled `blue` api mappings `api` and `public-api`, east and west