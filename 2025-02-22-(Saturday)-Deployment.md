## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10440

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10515
- https://github.com/flexion/ef-cms/issues/10598

### Observations


### Timeline

(2025-02-21)

- 16:51 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5811)

(2025-02-22)

- 23:17 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9792/workflows/2704110f-cec5-4808-90e3-7b87c953b332)

(2025-02-23)

- 00:06 - Terraform AWS provider [error](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9792/workflows/43051a48-e518-4a89-b8cc-8425468c7336/jobs/72155#step-109-83182_94) encountered
- 02:08 - New [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9792/workflows/778c9da7-6935-4e32-afe1-69093e02e7dd) started
- 02:14 - Deploy step completes
- 02:27 - Load tests pass
- 02:31 - Read-only smoketests pass
- 02:34 - Wait for color switch step reached
- 02:38 - Wait for color switch step manually approved
- 02:42 - Switched colors