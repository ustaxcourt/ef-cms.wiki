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
- : - Run script to setup boolean values in prod deploy table
- : - Adjust Route53 records
- : - Ensure `external-order-search-enabled` flag is `false` (SOON!)
- : - Ensure ES and DynamoDB tables are ready for a Migration;
    - `efcms-prod-beta` tables deleted east and west
    - `efcms-search-prod-beta` deleted
    - set `destination-table-version` to `beta`
    - set `migrate` to `true`
    - confirmed `source-table-version` is `alpha`
- : - Tests pass
- : - Merged the PR [CircleCI Build]()
- : - Tests pass; deploy step starts
- : - Deploy step completes 
- : - Migration starts. 🤞 
- : - Migration completes successfully
- : - Reindexing appears to be complete; even though the automated script is reporting one missing `efcms-case-deadline` record. I ran the script to calculate the delta between the two clusters, and I identified `pk`:`case-deadline|d8547822-b38a-4b95-ad5a-a656c939bb10`,`sk`:`case-deadline|d8547822-b38a-4b95-ad5a-a656c939bb10` as the missing record. When looking in the source table, the record did not exist. This appears to be another example of [this bug](https://github.com/flexion/ef-cms/issues/9009) that we cannot reliably replicate where records aren't getting reliably removed from ES after being deleted.
- : - Readonly Smoketests pass
- : - Switching colors
