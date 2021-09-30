## General Notes

This deployment includes a few important bugfixes to resolve some issues we have been observing in production. We are deploying this during the week, after midnight, because it's critical that these updates get deployed so that service can resume on some cases and to ensure the stability of Trial Sessions.

We are performing this update after midnight to ensure that end users trying to beat a deadline do not miss their opportunity to do so. Additionally, we observe a low level of activity at this time. We will notify any Court Staff logged in to save their work and log out as the deployment completes.


### Bugfixes

- https://github.com/flexion/ef-cms/issues/8926
- https://github.com/flexion/ef-cms/issues/8952
- Reoccurring Trial Sessions Bug
    * https://github.com/flexion/ef-cms/issues/8186
    * https://github.com/flexion/ef-cms/issues/8594
    * https://github.com/flexion/ef-cms/issues/8384

### Feature Stories

None

### Timeline

- 23:52 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1686)
- 23:53 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/2777/workflows/e1edb91b-b38a-4a9f-ab87-99dcc3f2883c)
- 00:02 - Tests pass; deploy step starts
- 00:14 - Deploy step completes
- 00:15 - Migrate step completes
- 00:18 - Smoketests pass! Observed that USTC_ADMIN_USER is disabled.
- 00:22 - Switch colors...
- 00:23 - Disabled `green` api custom domains east & west

Everything looks good. Calling it a home run!

![home run](https://media.giphy.com/media/3ohzAo5FkZizHXsACc/giphy-downsized.gif?cid=ecf05e474eiw97p5h6hkvtxczym73i7pu6q5km3fjh8kfw38&rid=giphy-downsized.gif&ct=g)