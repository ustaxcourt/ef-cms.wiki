## General Notes

This deployment contains the latest assortment of work from Flexion and Gunnison. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10603
- https://github.com/flexion/ef-cms/issues/10617
- https://github.com/flexion/ef-cms/issues/10652
- https://github.com/flexion/ef-cms/issues/10668
- https://github.com/flexion/ef-cms/issues/10686
- https://github.com/flexion/ef-cms/issues/10693

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10539
- https://github.com/flexion/ef-cms/issues/10589
- https://github.com/flexion/ef-cms/issues/10670
- https://github.com/flexion/ef-cms/issues/10707
- https://github.com/flexion/ef-cms/issues/10725

### Observations

- DKIM route 53 records continue to be an enigma. Avoided destroying prod's existing records [here](https://github.com/ustaxcourt/ef-cms/pull/6379) prior to deploying.

### Timeline

(2025-08-01)

- 16:29 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/6378)

(2025-08-02)

- 23:11 - Docker container version `4.3.46` built and published to the production ECR
- 23:32 - Account-specific terraform deployed

(2025-08-03)

- 00:01 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/12086/workflows/82967cca-41f5-4402-ab56-ed7241003703)
- 00:11 - Deploy step completes
- 00:23 - Load tests pass
- 00:23 - Read-only smoketests pass
- 00:26 - Wait for color switch step reached and manually approved
- 00:27 - Switched colors