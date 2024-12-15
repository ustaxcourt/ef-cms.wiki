## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10492

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10553

### Observations


### Timeline

(2024-12-13)

- 19:24 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5651)

(2024-12-14)

- 16:39 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9416/workflows/9b14d63f-12af-4041-8389-237adb08fe34)
- 17:06 - Deploy step completes
- 17:09 - Migration starts
- 18:15 - Migration completes
- 18:16 - Indexing begins
- 19:55 - Indexing completes
- 19:57 - Load tests pass
- 20:04 - Read-only smoketests fail
- 23:45 - Read-only smoketests retried
- 23:48 - Read-only smoketests pass
- 23:50 - Wait for color switch step reached
- 23:58 - Wait for color switch step manually approved

(2024-12-14)

- 00:01 - Switched colors