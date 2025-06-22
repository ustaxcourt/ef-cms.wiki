## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) below.

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10680
- https://github.com/flexion/ef-cms/issues/10683

### Observations


### Timeline

(2025-06-20)

- 11:04 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/6168)

(2025-06-21)

- 23:31 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10383/workflows/4107f30e-b6fe-4be1-b260-c258e3139f7b)
- 23:34 - Deployment [failed](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10574/workflows/162b3fd8-3ee0-4f0b-ad88-215071362610/jobs/75187#step-109-28846_146) due to missing permissions
- 23:39 - Correct permissions applied
- 23:43 - Deployment [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10574/workflows/4bccbfb6-ae45-4f9f-a68e-134d79ea9218)
- 23:52 - Deploy step completes

(2025-06-22)

- 00:04 - Load tests pass
- 00:04 - Read-only smoketests pass
- 00:06 - Wait for color switch step reached and manually approved
- 00:11 - Switched colors