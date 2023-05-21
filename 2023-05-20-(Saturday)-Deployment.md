## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9723
- https://github.com/flexion/ef-cms/issues/9969

### Observations

### Timeline

(2023-05-20)

- 14:49 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3422)
- 19:07 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5331/workflows/469af9f7-451f-4537-9454-5999d80ae67d)
- 19:16 - Deploy step completes
- 19:18 - Migration not ran
- 19:51 - Deployment canceled
- 19:57 - Deployment [re-started](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5331/workflows/20100659-b1d8-4e81-9c41-86dfb28de4c6)
- 20:22 - Deploy step completes
- 20:28 - Migration starts
- 21:31 - Migration completes
- 21:35 - Re-indexing starts

(2023-05-20)

- 01:44 - Re-indexing appears to be nearly complete
```
┌─────────┬───────────────────────┬────────────┬───────────┬──────┐
│ (index) │       indexName       │ countAlpha │ countBeta │ diff │
├─────────┼───────────────────────┼────────────┼───────────┼──────┤
│    0    │     'efcms-case'      │  1050547   │  1050547  │  0   │
│    1    │ 'efcms-case-deadline' │    4828    │   4828    │  0   │
│    2    │ 'efcms-docket-entry'  │  9947357   │  9947357  │  0   │
│    3    │    'efcms-message'    │  1671824   │  1671824  │  0   │
│    4    │     'efcms-user'      │   182817   │  182817   │  0   │
│    5    │   'efcms-work-item'   │  2917938   │  2917882  │  56  │
└─────────┴───────────────────────┴────────────┴───────────┴──────┘
Total Difference: 56 (15775255/15775311) 99.99%
```
- 01:47 - Wait for re-index step completes
- 01:55 - Read-only smoketests pass
- 01:57 - Wait for color switch step reached and manually approved
- 02:01 - Switched colors
- 02:02 - Disabled `blue` api mappings `api` and `public-api`, east and west