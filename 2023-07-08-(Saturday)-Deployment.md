## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9769
- https://github.com/flexion/ef-cms/issues/10043
- https://github.com/flexion/ef-cms/issues/10052

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10064

### Observations

- Was unable to build the docker container due to the version of the ghostscript package:
```
#8 0.821 The following packages have unmet dependencies:
#8 0.881  ghostscript : Depends: libgs9 (= 9.53.3~dfsg-7+deb11u4) but 9.53.3~dfsg-7+deb11u5 is to be installed
#8 0.892 E: Unable to correct problems, you have held broken packages.
```

### Timeline

(2023-07-07)

- 23:36 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3729)

(2023-07-08)

- 15:07 - Docker image 3.0.6 failed to build
- 15:09 - Docker image 3.0.6 pulled from the staging ECR and re-tagged to the production ECR
- 15:10 - Verified no `beta` tables/cluster exist in production
- 15:10 - Set `migrate` flag to `true` to force a migration
- 16:18 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5510/workflows/4ed62a0b-d4bb-4cd3-a38c-564211d78c9e)
- 16:4x - Deploy step completes
- 16:4x - Migration starts
- 17:xx - Migration completes
- 17:xx - Re-indexing starts
- xx:xx - Re-indexing appears to be nearly complete
```
┌─────────┬───────────────────────┬────────────┬───────────┬───────┐
│ (index) │       indexName       │ countAlpha │ countBeta │ diff  │
├─────────┼───────────────────────┼────────────┼───────────┼───────┤
│    0    │                       │            │           │       │
└─────────┴───────────────────────┴────────────┴───────────┴───────┘
Total Difference:
```
- xx:xx - Wait for re-index step completes
- xx:xx - Load tests pass
- xx:xx - Read-only smoketests pass
- xx:xx - Wait for color switch step reached and manually approved
- xx:xx - Switched colors
- xx:xx - Disabled `green` api mappings `api` and `public-api`, east and west