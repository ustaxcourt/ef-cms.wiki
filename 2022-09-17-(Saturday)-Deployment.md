## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9497
- https://github.com/flexion/ef-cms/issues/9559
- https://github.com/flexion/ef-cms/issues/9564

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9613

### Observations

### Timeline

(2022-09-14)

- 13:18 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2550)
- 13:35 - Tests pass

(2022-09-17)

- 21:36 - Docker image 2.5.0 built and published to the production ECR
- 21:38 - Dynamsoft 17.2.5 binary uploaded to the production S3 bucket
- 21:40 - Dynamsoft keys configured in the production Secrets Manager
- 21:41 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3855/workflows/eeef119c-9032-4b2b-8c94-3a988cc00b0a)
- 21:52 - Tests pass; deploy step starts
- 22:19 - Deploy step completes
- 22:20 - Migration starts
- 23:19 - Migration completes successfully

(2022-09-18)

- 02:40 - Re-indexing appears to be nearly complete
```
┌─────────┬───────────────────────┬────────────┬───────────┬─────────┐
│ (index) │       indexName       │ countAlpha │ countBeta │  diff   │
├─────────┼───────────────────────┼────────────┼───────────┼─────────┤
│    0    │     'efcms-case'      │  1034949   │  1034949  │    0    │
│    1    │ 'efcms-case-deadline' │    7857    │   7860    │    3    │
│    2    │ 'efcms-docket-entry'  │  9648450   │  9648450  │    0    │
│    3    │    'efcms-message'    │  1474505   │  1474505  │    0    │
│    4    │     'efcms-user'      │   173670   │  173670   │    0    │
│    5    │   'efcms-work-item'   │  2346513   │  1311564  │ 1034949 │
└─────────┴───────────────────────┴────────────┴───────────┴─────────┘
```
- 02:45 - Wait for re-index step completes
- 02:50 - Read-only smoketests pass
- 02:51 - Switched colors
- 02:53 - Disabled `green` api mappings `api` and `public-api`, east and west