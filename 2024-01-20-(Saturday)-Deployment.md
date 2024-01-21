## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10203
- https://github.com/flexion/ef-cms/issues/10214
- https://github.com/flexion/ef-cms/issues/10238

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10202
- https://github.com/flexion/ef-cms/issues/10210
- https://github.com/flexion/ef-cms/issues/10221
- https://github.com/flexion/ef-cms/issues/10224
- https://github.com/flexion/ef-cms/issues/10232

### DevEx / OpEx

- https://trello.com/c/J4S7ZhKx/1187-convert-validation-messages-for-entities-to-using-joi-syntax
- https://trello.com/c/0YgcAc8A/1235-deadlines-report-and-in-docket-record-table-text-style-change
- https://trello.com/c/zks20nba/1242-session-info-edit-page-swing-session-list-order
- https://trello.com/c/WU6x5SS1

### Observations

_none_ 

### Timeline

(2024-1-19)

- 16:07 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4572)


(2024-1-20)

- 18:19 - Ran deploy-specific steps
- 18:21 - Merged PR
- 18:52 - Migration begins
- 19:57 - Migration complete
- 23:03 - Reindex 99.93 Complete
```
┌─────────┬────────────┬───────────┬──────┬───────────────────────┐
│ (index) │ countAlpha │ countBeta │ diff │       indexName       │
├─────────┼────────────┼───────────┼──────┼───────────────────────┤
│    0    │  1822907   │  1821878  │ 1029 │    'efcms-message'    │
│    1    │  10212986  │ 10210320  │ 2666 │ 'efcms-docket-entry'  │
│    2    │  1064085   │  1063926  │ 159  │     'efcms-case'      │
│    3    │    3917    │   3916    │  1   │ 'efcms-case-deadline' │
│    4    │   192872   │  192815   │  57  │     'efcms-user'      │
│    5    │  3412541   │  3406125  │ 6416 │   'efcms-work-item'   │
└─────────┴────────────┴───────────┴──────┴───────────────────────┘
Total Difference: 10328 (16698980/16709308) 99.93%
```
- 23:09 - Wait for reindex complete
- 23:13 - load tests pass
- 23:17 - read-only smoke tests pass
- 23:19 - Wait for color switch step reached
- 23:58 - Wait for color switch step approved




(2024-1-21)

- 00:01 - switched colors to green
- 00:02 - Disabled `blue` api mappings `api` and `public-api`, east and west 


