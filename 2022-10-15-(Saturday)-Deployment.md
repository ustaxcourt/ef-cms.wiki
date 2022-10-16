## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9602
- https://github.com/flexion/ef-cms/issues/9610
- https://github.com/flexion/ef-cms/issues/9593
- https://github.com/flexion/ef-cms/issues/9511
- https://github.com/flexion/ef-cms/issues/3572

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9627

### Observations

### Timeline

(2022-10-14)

- 17:24 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2672)
- 17:41 - Tests pass

(2022-10-15)

- 23:36 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3958/workflows/ed42f29e-a890-454a-9201-57c3d4c33879)
- 23:42 - Docker image 2.7.0 built and published to the production ECR
- 23:42 - Restarted the [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3958/workflows/69538474-c667-43bd-8217-31fa9a03dd1a)
- 23:54 - Tests pass; deploy step starts

(2022-09-11)

- 00:02 - Deploy step completes
- 00:09 - Read-only smoketests pass
- 00:10 - Switched colors
- 00:11 - Disabled `blue` api mappings `api` and `public-api`, east and west