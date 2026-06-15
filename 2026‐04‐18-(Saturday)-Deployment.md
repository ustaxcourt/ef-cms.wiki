
  ## General Notes

  This deployment contains the latest assortment of work from Flexion and Gunnison. See the bug fixes and stories below.

  ### Bug Fixes

  - https://github.com/ustaxcourt/ef-cms/issues/9869

  ### Observations


  ### Timeline

  **(2026-04-18)**

  - 23:07 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/9924)
  - 23:33 - Merged the PR CircleCI Build
  - 23:35 - Deploy step begins
  - 23:42 - Deploy step completes
  - 23:43 - Docker image zipper begins
  - 23:44 - Migrate step begins
  - 23:44 - Load tests begin
  - 23:44 - Read-only smoketests begin
  - 23:44 - Migrate step completes
  - 23:47 - Docker image zipper completes
  - 23:48 - Load tests pass
  - 23:49 - Read-only smoketests pass
  - 23:49 - Deploy switch colors cron begins
  - 23:50 - Deploy switch colors cron completes
  - 23:50 - Wait for color switch step reached and manually approved

  **(2026-04-19)**

  - 00:00 - Switch colors begins
  - 00:02 - Switched colors
  - 00:02 - Cleanup begins
  - 00:04 - Cleanup completes
