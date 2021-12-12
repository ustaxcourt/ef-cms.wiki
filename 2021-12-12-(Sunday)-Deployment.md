## General Notes

This deployment mainly consists of the latest batch of work from Flexion. See [the stories below](#feature-stories).

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9235

### Feature Stories

- https://github.com/flexion/ef-cms/issues/4251
- https://github.com/flexion/ef-cms/issues/9119
- https://github.com/flexion/ef-cms/issues/9065
- https://github.com/flexion/ef-cms/issues/9077

### Observations



### Timeline

- 16:34 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1839)
- 17:19 - Run script to setup boolean values in prod deploy table
- 17:19 - Adjust Route53 records
- 17:21 - Ensure `external-order-search-enabled` flag is `false` (SOON!)
- 17:22 - Ensure ES and DynamoDB tables are ready for a Migration;
    - `efcms-prod-alpha` tables deleted east and west
    - `efcms-search-prod-alpha` deleted
    - confirmed `source-table-version` is `alpha`
- 17:22 - Tests pass
- 17:22 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3039/workflows/101222a7-0aeb-4900-97af-6af765e58c46)
- : - Tests pass; deploy step starts
- : - Deploy step completes 
- : - Migration starts. 🤞 
- : - Migration completes successfully
- : - Reindexing appears to be complete; even though the automated script is reporting one missing `efcms-case-deadline` record. I ran the script to calculate the delta between the two clusters, and I identified `pk`:`case-deadline|d8547822-b38a-4b95-ad5a-a656c939bb10`,`sk`:`case-deadline|d8547822-b38a-4b95-ad5a-a656c939bb10` as the missing record. When looking in the source table, the record did not exist. This appears to be another example of [this bug](https://github.com/flexion/ef-cms/issues/9009) that we cannot reliably replicate where records aren't getting reliably removed from ES after being deleted.
- : - Readonly Smoketests pass
- : - Switching colors
- : - Ensure `external-order-search-enabled` flag is `true` (yay!)
- : - Verify Order search is working
