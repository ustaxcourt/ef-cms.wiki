## General Notes

This deployment contains the latest assortment of work from Gunnison. See the [bug fixes](#bug-fixes) below.

### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/10603

### Observations

### Timeline

(2026-11-18)

- 14:12 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10608)
- 23:20 - Merged the PR [CircleCI Build](https://app.circleci.com/workflow/bf0b3083-efd1-4a2a-9e94-b0addc765470/job/8974d4d1-ed2b-4941-8688-87a0d47c4a3e)
- 23:26 - Deploy step completes
- 23:32 - Load tests pass
- 23:32 - Read-only smoketests pass
- 23:34 - Wait for color switch step reached
- 23:58 - Wait for color switch manually approved

(2026-11-19)

- 00:04 - Switched colors
- 00:05 - Cleanup step completes
- 00:22 - Manually verified the fix; this particular vulnerability is no longer exploitable:
   ```
   Error: Maximum of 1 authorization token exceeded
   ```