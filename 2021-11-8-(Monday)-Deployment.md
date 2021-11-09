## General Notes

This deployment includes one important bugfix to resolve an issue where newly created petitioner accounts from eAccess codes have been getting setup improperly. It also reduces the chatter for some debugging logging we put in place to help resolve a websocket issue. 

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9146

### Feature Stories

None

### Timeline

- 23:23 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1781)
- 00:01 - Run environment-specific

```
$ npm run deploy:environment-specific prod
...
Plan: 2 to add, 0 to change, 0 to destroy.
aws_iam_role.public_api_authorizer_role: Creating...
aws_iam_role.public_api_authorizer_role: Creation complete after 1s [id=public_api_authorizer_role_prod]
aws_iam_role_policy.public_api_authorizer_invocation_policy: Creating...
aws_iam_role_policy.public_api_authorizer_invocation_policy: Creation complete after 1s [id=public_api_authorizer_role_prod:public_api_cognito_authorizer_policy_prod]
```

- 00:07 - Added records to `deploy` table

```
{
  "ips": [],
  "pk": "allowed-terminal-ips",
  "sk": "allowed-terminal-ips"
}
{
  "pk": "document-search-limiter-configuration",
  "sk": "document-search-limiter-configuration",
  "maxInvocations": 5,
  "windowTime": 1000
}
```

- 00:16 - Tests pass
- 00:17 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/2933/workflows/81ff8ea1-4f22-4dbd-9b7d-a82a0eba34d8)
- 00:28 - Tests pass; deploy step starts
- 00:58 - Deploy step completes 
- 01:07 - Smoketests pass! Observed that `USTC_ADMIN_USER` is disabled.
- 01:07 - Switch colors...
- 01:53 - Disabled `green` api custom domains east & west; verified `api.` is working


Everything looks good!

![ghostbusters](https://media.giphy.com/media/TsUMrcsqn5EXe/giphy.gif)

