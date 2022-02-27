## General Notes

This deployment mainly consists of the latest batch of work from Flexion. See [the stories below](#feature-stories).

### Feature Stories

- https://github.com/flexion/ef-cms/issues/4252
- https://github.com/flexion/ef-cms/issues/9147
- https://github.com/flexion/ef-cms/issues/9206

### Observations



### Timeline

- 11:34 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1923)
- 11:42 - Tests pass
- 17:50 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3173/workflows/22ea0088-6dc2-4638-9b4c-15928a7c8ce7)
- 17:58 - Tests pass; deploy step starts
- 17:58 - Deploy step fails initially
- 18:19 - Deleted empty `efcms-search-prod-alpha` ES cluster
- 18:20 - Deploy step starts
- 18:51 - Deploy step completes 
- 18:51 - Migration starts. 🤞 
- 19:47 - Migration completes successfully
- 22:19 - Re-indexing is far ahead of schedule (95.36%)
- 22:30 - Manually disabled the 'check status of re-index' cron job to prevent the color switch from happening before the scheduled time
- 22:44 - Re-indexing appears to be nearly complete (99.99%)
    ```
    ## prod Index Summary
    ┌─────────┬───────────────────────┬────────────┬───────────┬──────┐
    │ (index) │       indexName       │ countAlpha │ countBeta │ diff │
    ├─────────┼───────────────────────┼────────────┼───────────┼──────┤
    │    0    │     'efcms-case'      │  1017681   │  1017681  │  0   │
    │    1    │ 'efcms-case-deadline' │   10633    │   10638   │  5   │
    │    2    │ 'efcms-docket-entry'  │  9376274   │  9376274  │  0   │
    │    3    │    'efcms-message'    │   281225   │  281225   │  0   │
    │    4    │     'efcms-user'      │   165444   │  165444   │  0   │
    │    5    │   'efcms-work-item'   │   810408   │  810408   │  0   │
    └─────────┴───────────────────────┴────────────┴───────────┴──────┘
    ```
- --:-- - Manually approved the `wait-for-reindex` step in CircleCI
- --:-- - Readonly Smoketests pass
- --:-- - Switching colors
- --:-- - Disable `blue` api mappings `api` and `public-api`, east and west