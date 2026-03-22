## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) below.

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/6490
- https://github.com/ustaxcourt/ef-cms/issues/9622

### Observations


### Timeline

(2026-03-19)

- 12:35 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9832)

(2026-03-21)

- 23:39 - Docker container `4.3.71` deployed to the production ECR
- 23:40 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/20057/workflows/0b7be357-73d9-4b93-8dd6-add0cd9d7254)
- 23:47 - Deploy step completes
- 23:52 - Load tests pass
- 23:52 - Read-only smoketests pass
- 23:54 - Wait for color switch step reached
- 23:59 - Wait for color switch step manually approved

(2026-03-22)

- 00:01 - Switched colors