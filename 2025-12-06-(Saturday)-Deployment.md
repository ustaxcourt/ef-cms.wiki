## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/8927

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/8615
- https://github.com/ustaxcourt/ef-cms/issues/9439
- https://github.com/ustaxcourt/ef-cms/issues/9443

### Observations


### Timeline

(2025-12-05)

- 13:58 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9462)

(2025-12-06)

- 22:33 - Account-specific terraform deployment begins
- 22:34 - OpenSearch engine upgrade (info cluster) begins
- 23:18 - OpenSearch engine upgrade (info cluster) completes
- 23:18 - Account-specific terraform deployment completes
- 23:20 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/16789/workflows/2788296e-2eb9-4db7-9ea5-131c60d80ca3)
- 23:23 - OpenSearch engine upgrade (primary cluster) begins
- 23:56 - OpenSearch engine upgrade (primary cluster) completes

(2025-12-07)

- 00:00 - Deploy step completes
- 00:06 - Load tests pass
- 00:06 - Read-only smoketests pass
- 00:08 - Wait for color switch step reached and manually approved
- 00:11 - Switched colors