## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) below.

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10584
- https://github.com/flexion/ef-cms/issues/10620
- https://github.com/flexion/ef-cms/issues/10645
- https://github.com/flexion/ef-cms/issues/10671

### Observations


### Timeline

(2025-07-11)

- 23:47 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/6285)

(2025-07-12)

- 23:31 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/11346/workflows/f30aebef-1639-4e06-ac01-924ddd7e1c4f)
- 23:35 - Deploy step [failed](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/11346/workflows/f30aebef-1639-4e06-ac01-924ddd7e1c4f/jobs/76941#step-109-34280_146) due to a malformed permission policy
- 23:45 - Malformed policy updated
- 23:47 - Deployment [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/11346/workflows/f8bec58d-cb0b-4060-8128-6e5f23cb1867)
- 23:55 - Deploy step completed

(2025-07-13)

- 00:06 - Load tests pass
- 00:06 - Read-only smoketests pass
- 00:10 - Wait for color switch step reached and manually approved
- 00:14 - Switched colors