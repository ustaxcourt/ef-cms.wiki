## General Notes

This deployment contains the latest assortment of work from Flexion. See the [stories](#feature-stories) below.


### Feature Stories
- https://github.com/flexion/ef-cms/issues/10130
- https://github.com/flexion/ef-cms/issues/10372
- https://github.com/flexion/ef-cms/issues/10404

### Timeline

(2024-07-26)

- 16:00 - Created the [Pull Request](https://github.com/ustaxcourt/ef-cms/pull/5194)
- 16:05 - Deploy docker container 4.3.3 to the production ECR
- 16:25 - Deployed updated-petitioner-flow feature flag (currently disabled)

(2024-07-27)

- 23:30 - Merged the pull request [build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms?branch=prod)
- 23:39 - Deploy step completes
- 23:47 - load tests complete
- 23:51 - smoketests-readonly complete
- 23:58 - switch-colors blue -> green

(2024-07-28)

- 00:00 - cleanup complete

