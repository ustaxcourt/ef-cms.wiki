## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/8465
- https://github.com/ustaxcourt/ef-cms/issues/8994
- https://github.com/ustaxcourt/ef-cms/issues/9521
- https://github.com/ustaxcourt/ef-cms/issues/9805

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/9787
- https://github.com/ustaxcourt/ef-cms/issues/9839

### Observations


### Timeline

(2026-04-10)

- 14:08 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9896)

(2026-04-11)

- 22:58 - Docker container `4.3.73` deployed to the production ECR
- 23:12 - Account-specific terraform deploy begins
- 23:56 - Account-specific terraform deploy completes

(2026-04-12)

- 01:53 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/20669/workflows/d05d65f6-fe45-4cfb-8b5b-7cd238c2f7b2)
- 01:55 - OpenSearch engine upgrade begins
- 02:29 - OpenSearch engine upgrade completes
- 02:33 - Deploy step completes
- 02:38 - Load tests pass
- 02:38 - Read-only smoketests pass
- 02:41 - Wait for color switch step reached and manually approved
- 02:43 - Switched colors