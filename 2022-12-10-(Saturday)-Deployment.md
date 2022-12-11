## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/2535

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9715
- https://github.com/flexion/ef-cms/issues/9721
- https://github.com/flexion/ef-cms/issues/9745

### Observations

### Timeline

(2022-12-05)

- 10:15 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2878)
- 10:44 - Tests pass

(2022-12-10)

- 23:25 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4226/workflows/c1cd429c-2dea-4495-aba4-913a53f38278)
- 23:35 - Tests pass; deploy step starts
- 23:43 - Deploy step completes
- 23:49 - Read-only smoketests pass

(2022-12-11)

- 00:03 - Switched colors
- 00:04 - Disabled `green` api mappings `api` and `public-api`, east and west
- 00:11 - Stamp disposition feature flag removed from the production deploy table