## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- flexion#9493
- flexion#9587

### Bug Fixes

- flexion#9649
- flexion#9680

### Observations

Perhaps read-only smoke tests should run before switch colors 🤔 

### Timeline

(2022-11-03)

- 17:15 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2763)
- 17:33 - Tests pass
- 22:41 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4042/workflows/fdb02759-ca9d-4474-b3dc-d59e6f5d2ecc)
- 22:54 - Tests pass; deploy step starts
- 23:02 - Deploy step completes
- 23:08 - Read-only smoketests pass

(2022-11-06)

-  - Switched colors
-  - Disabled `blue` api mappings `api` and `public-api`, east and west