## General Notes
This deployment contains the latest assortment of work from Gunnison. See the [bug fixes](#bug-fixes) and [stories](#feature-stories) below.

**Note:** This deployment includes manual steps. See the PR for details.

### Feature Stories
- https://github.com/ustaxcourt/ef-cms/issues/10489
- https://github.com/ustaxcourt/ef-cms/issues/10212
- https://github.com/ustaxcourt/ef-cms/issues/10530

### Bug Fixes
- https://github.com/ustaxcourt/ef-cms/issues/10560

### Observations

### Timeline
(2026-12-04)
- 09:45 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/10643)

(2026-12-05)
- 23:30 - Merged the PR [CircleCI Build](https://app.circleci.com/workflow/7e5025ba-6402-4374-9198-c632946323c0/job/c9bb9f60-81ce-40c8-b3fe-b3052d032835)
- 23:39 - Deploy step completes
- 23:44 - Read-only smoketests pass
- 23:44 - Load tests pass
- 23:58 - Wait for color switch step reached and manually approved

(2026-12-06)
- 00:02 - Switched colors
- 00:03 - Cleanup step completes
