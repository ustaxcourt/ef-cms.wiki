## General Notes

This deployment contains the latest work from Flexion. See the [story](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10122

### Observations

### Timeline

(2023-08-19)

- 22:40 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3860)
- 20:47 - Docker image 3.0.10 pushed to the production ECR
- 23:44 - Tests pass
- 23:44 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5745/workflows/73f43e53-2903-4458-baf3-f06c44761b00); deploy failed

```
WARNING: docker image 980423577122.dkr.ecr.us-east-1.amazonaws.com/ef-cms-us-east-1:3.0.10 targets wrong architecture (found arm64 but need [amd64 i386 386])
```

- 23:51 - Copying docker container from staging

(2023-08-20)

- 00:13 - Docker container copy completes
- 00:14 - Restarting from failed [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5745/workflows/7e53007c-4ea9-4755-93d4-6d48a37fffc2)
Deploy step completes
- 23:32 - Load tests pass
- 23:38 - Read-only smoketests pass
- 23:43 - Wait for color switch step reached and manually approved

- 00:46 - Switched colors
- 00:48 - Disabled `green` api mappings `api` and `public-api`, east and west