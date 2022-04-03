## General Notes

This deployment contains the latest assortment of work from Flexion. See [the stories below](#feature-stories).

### Feature Stories

- https://github.com/flexion/ef-cms/issues/8993
- https://github.com/flexion/ef-cms/issues/9001

### Observations

- Likely the (unused) `beta` DynamoDB table from a previous deployment still existed in west. It's a good idea to verify before every deploy.

### Timeline

(2022-04-01)

- 15:45 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2025)
- 15:57 - Tests pass

(2022-04-02)

- 23:20 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3258/workflows/afc8885a-ba30-40a0-8bbe-5dc9bb2cbd07)
- 23:29 - Tests pass; deploy step starts
- 23:47 - Deploy step fails (`beta` DynamoDB tables are out of replication)
- 23:49 - Deleted `beta` DynamoDB tables in east and west, `beta` ES cluster
- 23:55 - Restarted the [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3258/workflows/42477950-dbc0-4ce8-81d1-4780bd04c894)

(2022-04-03)

- 00:00 - Deploy stalls (deletion process not yet complete; `beta` ES cluster still exists when the Web API step is reached but Setup ES Index step is unable to complete)
- 00:11 - Deploy step canceled
- 00:11 - Restarted the [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3258/workflows/f06d84ae-6776-49c2-8db5-c1b9056111c6)
- 00:35 - Deploy step completes
- 00:41 - Read-only smoketests pass
- 00:42 - Switched colors
- 00:43 - Disabled `green` api mappings `api` and `public-api`, east and west