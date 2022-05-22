## General Notes

This deployment contains one feature story.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9483

### Observations



### Timeline

- 22:36 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/2206)
- 22:52 - Tests pass
- 23:08 - Ran `setup-chief-judge-name-flag` script against production
- 23:24 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/3463/workflows/0a3f0b53-9e85-4482-894e-b353375e5d82)
- 23:33 - Tests pass; deploy step starts
- 23:56 - Deploy step completes
- 00:01 - Read-only smoketests pass
- 00:04 - Switched colors
- 00:05 - Disabled `blue` api mappings `api` and `public-api`, east and west