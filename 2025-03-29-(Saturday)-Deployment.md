## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10561
- https://github.com/flexion/ef-cms/issues/10569

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10616

### Observations

- This build failed initially due to the CircleCI user in the prod account having insufficient permissions to deploy RUM for the first time.

### Timeline

(2025-03-28)

- 14:18 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5945)
- 17:05 - Docker container `4.3.35` built and deployed to the production ECR

(2025-03-29)

- 23:39 - Account-specific terraform deployed to production
- 23:41 - Merged the PR - [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10044/workflows/f51b6081-e5a5-403b-8de2-714cad90fac2)
- 23:44 - Deploy step fails due to [missing permissions](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10044/workflows/f51b6081-e5a5-403b-8de2-714cad90fac2/jobs/73178#step-109-50305_138)
- 23:53 - Account-specific terraform deployed to production (with missing permission)
- 23:54 - Build [re-started](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10044/workflows/c2b2561f-b8b3-436c-9090-35f78b1b100c)

(2025-03-30)

- 00:04 - Deploy step completes
- 00:18 - Load tests pass
- 00:22 - Read-only smoketests pass
- 00:24 - Wait for color switch step reached and manually approved
- 00:29 - Switched colors
- 00:33 - Cleanup step completes