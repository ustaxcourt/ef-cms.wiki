## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10434
- https://github.com/flexion/ef-cms/issues/10472
- https://github.com/flexion/ef-cms/issues/10489

### Timeline

(2025-01-03)

- 11:28 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5674)

(2025-01-04)

- 23:44 - Deployed docker container `4.3.24` to the production ECR
- 23:46 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/9481/workflows/3c1bb20e-3f67-4fa3-8701-2a120c784994)
- 23:55 - Deploy step completes

(2025-01-05)

- 00:09 - Load tests pass
- 00:14 - Read-only smoketests pass
- 00:16 - Wait for color switch step reached and approved
- 00:22 - Switched colors