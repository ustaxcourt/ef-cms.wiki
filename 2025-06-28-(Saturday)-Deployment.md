## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) below.

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10647
- https://github.com/flexion/ef-cms/issues/10681

### Observations


### Timeline

(2025-06-28)

- 22:52 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/6213)
- 23:24 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10812/workflows/0711e207-712a-4858-ab4c-6705a0ba56cb)
- 23:41 - Deploy step [failed](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10812/workflows/0711e207-712a-4858-ab4c-6705a0ba56cb/jobs/75597#step-110-237897_144) due to missing permissions and a malformed cron expression
- 23:43 - Missing permissions applied
- 23:43 - Deployment [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10812/workflows/58060bf7-3e64-4743-acf4-6fc399006f34)
- 23:47 - Deploy step [failed](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10812/workflows/58060bf7-3e64-4743-acf4-6fc399006f34/jobs/75611#step-110-150926_144) due to a malformed cron expression
- 23:56 - Attempted to fix the malformed cron expression
- 23:56 - Deployment [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10817/workflows/0815f15a-6fba-4dd4-a2b0-01c3114aa05e)

(2025-06-29)

- 00:00 - Deploy step [failed](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10817/workflows/0815f15a-6fba-4dd4-a2b0-01c3114aa05e/jobs/75641#step-110-146766_144) due to a malformed cron expression
- 00:03 - Cron expression returned to its original state
- 00:03 - Deployment [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10818/workflows/2044aa00-e1b4-4e7e-9b53-2afe30273418)
- 00:09 - Deploy step completed
- 00:20 - Load tests pass
- 00:20 - Read-only smoketests pass
- 00:23 - Wait for color switch step reached and manually approved
- 00:27 - Switched colors