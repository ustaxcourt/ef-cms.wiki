## General Notes

This deployment includes an important bugfix to resolve an issue where the practitioner report was missing information. Additionally, it readies the DAWSON with additional sections for new chambers.

We are deploying to `green`. The current color is `blue`.

### Attendees

- @mmarcotte
- @jimlerza

### Bugfixes

- https://github.com/ustaxcourt/ef-cms/issues/1796

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9230

### Timeline

- 21:20 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/1826)
- 22:30 - Tests pass
- 23:40 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3004/workflows/5b54a947-f3d1-4b5a-a967-884db7d7fc55)
- 23:48 - Tests pass; deploy step starts
- 00:18 - Deploy step completes 
- 00:28 - Smoketests pass! Observed that `USTC_ADMIN_USER` is disabled.
- 00:30 - Switch colors...
- 00:45 - Disabled `blue` api custom domains east & west; verified `api.` is working

![it's working!](https://media3.giphy.com/media/CuMiNoTRz2bYc/giphy.gif)