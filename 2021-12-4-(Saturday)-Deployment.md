## General Notes

This deployment includes an important bugfix to resolve an issue where the practitioner report was missing information. Additionally, it readies the DAWSON with additional sections for new chambers.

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
- 00:00 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/2945/workflows/7d55b1eb-70aa-41aa-ba54-bd72b3d8b258)
- 00:28 - Tests pass; deploy step starts
- 00:58 - Deploy step completes 
- 01:07 - Smoketests pass! Observed that `USTC_ADMIN_USER` is disabled.
- 01:07 - Switch colors...
- 01:53 - Disabled `green` api custom domains east & west; verified `api.` is working
