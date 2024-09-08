## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories



### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10349
- https://github.com/flexion/ef-cms/issues/10353
- https://github.com/flexion/ef-cms/issues/10366
- https://github.com/flexion/ef-cms/issues/10459
- https://github.com/flexion/ef-cms/issues/10463
- https://github.com/flexion/ef-cms/issues/10464

### Observations


### Timeline

(2024-09-5)

- 17:17 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5330)

(2024-09-5)
- 14:43 - Docker container version `4.3.8` built and published to the production ECR
- 14:50 - Run account specific (Added permission to ci/cd to allow cognito add custom attributes)
- 14:57 - Run script to populate the userId and role Cognito attributes for all users

(2024-09-6)

- 23:30 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/8744/workflows/e58742f4-a0e9-4173-9a0b-19158cfda37e)
- 23:38 - Deploy step completes
- 23:40 - Updated IRS Cognito user pool accounts per PR manual steps
- 23:xx - Load tests pass
- 23:xx - Read-only smoketests pass
- 23:xx - Wait for color switch step reached
- 23:xx - Wait for color switch step manually approved

- 00:00 - Switched colors
