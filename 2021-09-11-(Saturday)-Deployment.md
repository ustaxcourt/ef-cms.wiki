## General Notes

This deployment includes a few bugfixes, including two that require a data migration. 

Until we can accomplish a more [seamless user experience for deployments](https://github.com/flexion/ef-cms/issues/8516), we will be performing deployments on weekends or after midnight on weekdays.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/8872
- https://github.com/flexion/ef-cms/issues/8588
- https://github.com/flexion/ef-cms/issues/8828

### Feature Stories

None

## Timeline

- 22:00 - made [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1652)
- 22:01 - deleted efcms-prod-beta (empty) table east & west
- 22:08 - merged PR ✅; [CircleCI build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/2728/workflows/acd93ebf-4291-417e-833d-aa3712009192)
- 22:18 - tests pass ✅
- 22:18 - tests pass ✅
- 22:19 - confirm that the deploy was updated correctly, and the migration will be `alpha` => `beta`
- 22:39 - deploy completed successfully
- 22:40 - migration started
- 23:58 - observed that the final segment to migrate (`53880`/`68806`) timed out at 15min. perhaps too many items.
- 00:13 - observed that same segment (`53880`/`68806`) timed out again at 15min. Logs suggest point to an overloaded pk `section-outbox|docket`: 

    ```
    The item of section-outbox|docket 2021-04-13T19:26:23.218Z alread existed in the destination table, probably due to a live migration.
    ```
- 00:28 - observed that same segment (`53880`/`68806`) timed out again at 15min with similar logs. The scan is trying to work through too many items for a Lambda to process. Will try one more, and if it fails I will call it.
- 00:43 - observed that same segment (`53880`/`68806`) timed out again at 15min with similar logs. Aborting the deployment, and will revisit in the morning. Emailing the team.



