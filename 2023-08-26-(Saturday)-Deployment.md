## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/10081
- https://github.com/ustaxcourt/ef-cms/issues/10106

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10135

### Observations

### Timeline

(2023-08-25)

- 17:18 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3903)

(2023-08-26)

- 11:17 - Docker image 3.0.11 built and deployed to the production ECR
- 16:16 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5838/workflows/20ee7a67-767d-4144-b5b3-de182c0a55a4); deploy step starts
- 16:41 - Deploy step completes
- 16:48 - Migration starts
- 17:54 - Migration completes
- 17:58 - Re-indexing starts
- 23:47 - Re-indexing is over 99% complete
```
┌─────────┬───────────────────────┬────────────┬───────────┬──────┐
│ (index) │       indexName       │ countAlpha │ countBeta │ diff │
├─────────┼───────────────────────┼────────────┼───────────┼──────┤
│    0    │     'efcms-case'      │  1056207   │  1056207  │  0   │
│    1    │ 'efcms-case-deadline' │    3785    │   3785    │  0   │
│    2    │ 'efcms-docket-entry'  │  10052529  │ 10052529  │  0   │
│    3    │    'efcms-message'    │  1730691   │  1730691  │  0   │
│    4    │     'efcms-user'      │   186837   │  186837   │  0   │
│    5    │   'efcms-work-item'   │  3109414   │  3109377  │  37  │
└─────────┴───────────────────────┴────────────┴───────────┴──────┘
Total Difference: 37 (16139426/16139463) 99.99%
```
- 23:50 - Wait for re-index step completes
- 23:55 - Load tests pass
- 23:58 - Read-only smoketests pass

(2023-08-27)

- 00:00 - Wait for color switch step reached and manually approved
- 00:04 - Switched colors
- 00:06 - Disabled `blue` api mappings `api` and `public-api`, east and west