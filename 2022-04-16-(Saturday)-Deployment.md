## General Notes

This deployment contains the latest assortment of work from Flexion. See [the stories below](#feature-stories).

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9465
- https://github.com/flexion/ef-cms/issues/9475
- https://github.com/flexion/ef-cms/issues/9477
- https://github.com/flexion/ef-cms/issues/9340
- https://github.com/flexion/ef-cms/issues/9341
- https://github.com/flexion/ef-cms/issues/9464
- https://github.com/flexion/ef-cms/issues/9474

### Observations



### Timeline

(2022-04-15)

- 15:05 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2075)
- 15:17 - Tests pass

(2022-04-16)

- 23:26 - Docker container version 1.3.0 built and published to the production ECR
- 23:33 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3306/workflows/84a027a0-76a0-45c1-ad7d-50598a02ecc9)
- 23:41 - Tests pass; deploy step starts
- 23:51 - Deploy step completes
- 00:01 - Read-only smoketests pass
- 00:02 - Switched colors
- 00:04 - Disabled `green` api mappings `api` and `public-api`, east and west