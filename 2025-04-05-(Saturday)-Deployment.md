## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) below.

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10540
- https://github.com/flexion/ef-cms/issues/10618
- https://github.com/flexion/ef-cms/issues/10619

### Observations


### Timeline

(2025-04-04)

- 16:56 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5967)

(2025-04-05)

- 00:37 - Docker container version `4.3.36` built and published to the production ECR
- 00:48 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/10082/workflows/76cf8893-18cb-4658-af51-b33f6babffb4)
- 00:58 - Deploy step completes
- 01:11 - Load tests pass
- 01:16 - Read-only smoketests pass
- 01:18 - Wait for color switch step reached and manually approved
- 01:22 - Switched colors