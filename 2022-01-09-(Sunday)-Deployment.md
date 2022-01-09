## General Notes

This deployment mainly consists of the latest batch of work from Flexion. See [the stories below](#feature-stories).

### Bugfixes

- https://github.com/flexion/ef-cms/issues/8935
- https://github.com/flexion/ef-cms/issues/9310

### Feature Stories

- https://github.com/flexion/ef-cms/issues/6641
- https://github.com/flexion/ef-cms/issues/9248
- https://github.com/flexion/ef-cms/issues/8516

### Observations



### Timeline

(2022-01-07)
- 16:44 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1839)
- 17:28 - Tests pass

(2022-01-09)
- 16:51 - Ensure ES and DynamoDB tables are ready for a Migration;
    - `efcms-prod-beta` tables deleted east and west
    - `efcms-search-prod-beta` deleted
    - confirmed `source-table-version` is `alpha` and the `destination-table-version` is `beta`
- 17:19 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3126/workflows/f498a7a5-2121-44c0-8b5c-d22cd3397c69)
- 17:28 - Tests pass; deploy step starts
- 00:00 - Deploy step completes 
- 00:00 - Migration starts. 🤞 
- 00:00 - Migration completes successfully
- 00:00 - Reindexing appears to be complete! 100%

    ```
    ## prod Index Summary
    ┌─────────┬───────────────────────┬────────────┬───────────┬──────┐
    │ (index) │       indexName       │ countAlpha │ countBeta │ diff │
    ├─────────┼───────────────────────┼────────────┼───────────┼──────┤
    │    0    │     'efcms-case'      │  -------   │  -------  │  0   │
    │    1    │ 'efcms-case-deadline' │  -------   │  -------  │  0   │
    │    2    │ 'efcms-docket-entry'  │  -------   │  -------  │  0   │
    │    3    │    'efcms-message'    │  -------   │  -------  │  0   │
    │    4    │     'efcms-user'      │  -------   │  -------  │  0   │
    │    5    │   'efcms-work-item'   │  -------   │  -------  │  0   │
    └─────────┴───────────────────────┴────────────┴───────────┴──────┘
    ```

- 00:00 - Readonly Smoketests pass
- 00:00 - Switching colors
- 00:00 - Disable `green` api mappings `api` and `public-api`, east and west