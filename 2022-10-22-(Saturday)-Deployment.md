## General Notes

This deployment contains a bugfix from Flexion.

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9633

### Observations

- The new "scheduled color switch" workflow steps are unable to run correctly in production.
- The `$DEPLOYING_COLOR` and `$CURRENT_COLOR` environment variables need to be switched before running the `npm run delete:api-gateway-mappings` script manually.

### Timeline

(2022-10-21)

- 16:58 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2698)
- 17:15 - Tests pass
- 17:35 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3987/workflows/f2d85b07-cb02-47ad-b5ed-da9a840dcfdf)
- 17:49 - Tests pass; deploy step starts
- 17:57 - Deploy step completes
- 18:04 - Read-only smoketests pass
- 18:05 - Build fails - [unable to set cron job for color switch](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3987/workflows/f2d85b07-cb02-47ad-b5ed-da9a840dcfdf/jobs/43354)

(2022-10-23)

- 00:03 - Manually ran `npm run switch-colors` against production to force the color switch
- 00:04 - Manually ran `npm run delete:api-gateway-mappings` against production, **resulting in the newly-deployed API mappings being deleted**
- 00:08 - Manually added the API mappings for `blue` in us-east-1 and us-west-1
- 00:09 - Disabled `green` api mappings `api` and `public-api`, east and west