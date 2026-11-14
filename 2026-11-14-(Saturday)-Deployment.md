## General Notes
This deployment contains the latest assortment of work from Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

### Feature Stories
None

### Bug Fixes
- https://github.com/ustaxcourt/ef-cms/issues/10583

### Observations

### Timeline
(2026-11-13)
- 08:43 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10591)
- 23:30 - Merged the PR [CircleCI Build](https://app.circleci.com/workflow/faf437a0-80ba-4c8d-be7e-3bf027595a16/job/07c3d416-b916-44c5-8a54-7f35b3a6ff6e)
- 23:37 - Deploy step completes
- 23:42 - Read-only smoketests pass
- 23:42 - Load tests pass
- 23:58 - Wait for color switch step reached and manually approved

(2026-11-14)
- 00:04 - Switched colors
- 00:05 - Cleanup step completes
- 00:07 - Manually verified that vulnerability no longer exists.