## General Notes

This deployment contains the latest assortment of work from Flexion.

### Observations

### Timeline

(2023-05-31)

- 14:46 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3606)

(2023-06-09)

- Performed manual steps

(2023-06-10)
- 23:18 - Ran script to update case statuses
- 23:33 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5411/workflows/c4cd1399-3b7d-41ed-b825-52abfeec321d); deploy step starts
- 23:42 - Deploy step completes
- 23:52 - Load tests pass
- 23:55 - Read-only smoketests pass
- 23:58 - Wait for color switch step reached and manually approved

(2023-06-11)

- 00:03 - Switched colors
- 00:04 - Disabled `green` api mappings `api` and `public-api`, east and west