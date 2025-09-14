## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9004
- https://github.com/ustaxcourt/ef-cms/issues/9041

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/8857
- https://github.com/ustaxcourt/ef-cms/issues/9063

### Observations


### Timeline

(2025-09-12)

- 15:27 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9097)

(2025-09-13)

- 23:40 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/13791/workflows/030913be-7680-4fd4-894f-59db0d08fb68)
- 23:48 - Deploy step completes
- 23:52 - Practitioner documents postgres migration begins
- 23:58 - Practitioner documents postgres migration completes

(2025-09-14)

- 00:05 - Load tests pass
- 00:06 - Read-only smoketests pass
- 00:08 - Wait for color switch step reached and manually approved
- 00:09 - Switched colors