## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.


### Timeline

(2024-06-07)

- 10:43 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5016)

(2024-06-08)

- 23:02 - Deployed docker container `4.0.9` to prod ECR
- 23:37 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/8099/workflows/8c267c82-c014-48c3-8fd4-915fd9816588)
- 23:48 - Deploy step completes
- 23:58 - load tests complete

(2024-06-09)

- 00:02 - smoketests-readonly complete
- 00:04 - deploy-switch-colors-cron fails
   ```
   │   on ../../modules/switch-colors-cron/switch-colors.tf line 26, in resource "aws_iam_role_policy" 
"switch_colors_lambda_policy":
   │   26:   role = aws_iam_role.lambda_role.id
   ```

- 00:
- 00:xx - Wait for color switch step reached and manually approved
- 00:xx - switch-colors blue -> green
- 00:xx - delete-api-mappings

