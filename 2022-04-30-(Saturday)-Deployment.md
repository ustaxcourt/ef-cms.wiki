## General Notes

This deployment contains the latest assortment of work from Flexion. See [the stories below](#feature-stories).

### Feature Stories

- https://github.com/flexion/ef-cms/issues/8994
- https://github.com/flexion/ef-cms/issues/9480

### Observations



### Timeline

(2022-04-29)

- 16:46 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2121)
- 16:59 - Tests pass

(2022-04-30)

- 22:59 - Docker container version 1.4.0 built and published to the production ECR
- 23:15 - Script to offboard Special Trial Judge Guy is run against production
- 23:23 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3341/workflows/555482e4-d826-42c5-9ff1-ce23051404b4)
- 23:32 - Tests pass; deploy step starts
- 23:56 - Deploy step completes
- 00:01 - Read-only smoketests pass
- 00:02 - Switched colors
- 00:04 - Disabled `green` api mappings `api` and `public-api`, east and west
- 00:29 - Replaced bucket policy on `us-east-1`'s `documents` bucket