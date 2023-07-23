## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fix](#bugfixes) below.

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/10075

### Observations

### Timeline

(2023-07-22)

- 22:50 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3769)
- 23:26 - Tests pass
- 23:29 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5581/workflows/830c3328-c75c-4d1f-bc8f-5a2c762f8eb0)
- 23:29 - Build fails - docker image 3.0.7 not in the production ECR
- 23:34 - Docker image 3.0.7 failed to build
- 23:36 - Docker image 3.0.7 pulled from the staging ECR and re-tagged to the production ECR
- 23:38 - CircleCI Build [restarted](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/5581/workflows/2488adee-02ca-4cbf-9042-dc75849abf96); deploy step starts
- 23:47 - Deploy step completes
- 23:57 - Load tests pass
- 23:59 - Read-only smoketests pass

(2023-07-23)

- 00:01 - Wait for color switch step reached and manually approved
- 00:05 - Switched colors
- 00:06 - Disabled `green` api mappings `api` and `public-api`, east and west