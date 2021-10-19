## General Notes

This deployment includes a few important bugfixes to resolve some issues we have been observing in production. 

We are performing this update after midnight to ensure that end users trying to beat a deadline do not miss their opportunity to do so. Additionally, we observe a low level of activity at this time. We will notify any Court Staff logged in to save their work and log out as the deployment completes.

Added some additional logging to try and troubleshoot https://github.com/flexion/ef-cms/issues/8976, which we could not replicate

### Bugfixes

- https://github.com/flexion/ef-cms/issues/8997
- https://github.com/ustaxcourt/ef-cms/issues/1695
- https://github.com/ustaxcourt/ef-cms/issues/1706

### Feature Stories

None

### Timeline

- 00:27 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1728)
- 00:28 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/2861/workflows/9c170853-a6f1-4fb6-a3c0-4e320870fb51)
- 00:38 - Tests pass; deploy step starts
- 00:58 - Deploy fails because west DDB table still exists; deleted and retried from failed [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/2861/workflows/c6986c44-8966-44c1-84bd-fc7fe7ee6318)
- 01:24 - Deploy step completes
- 01:25 - Migrate step completes
- 01:27 - Smoketests pass! Observed that USTC_ADMIN_USER is disabled.
- 01:28 - Switch colors...
- 01:30 - Disabled `blue` api custom domains east & west

Everything looks good!

![woohoo](https://media.giphy.com/media/13hxeOYjoTWtK8/giphy-downsized.gif)

