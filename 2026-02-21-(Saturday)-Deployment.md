## General Notes

This release consists of two tandem deployments. It contains the latest assortment of work from Flexion and Gunnison. See the [bug fix](#bugfixes) and [story](#feature-stories) below.

### Feature Stories

- https://github.com/ustaxcourt/ef-cms/issues/9266


### Bug Fixes

- https://github.com/ustaxcourt/ef-cms/issues/9733

### Observations

- M116 documents can not be filed or edited during the second deployment

### Timeline

(2026-02-20)

- 17:01 - Created the [Pull Request for the first deployment](https://github.com/ustaxcourt/ef-cms/pull/9759)

(2026-02-21)

- 23:35 - Deployed docker image `4.3.67` to the production ECR
- 23:35 - Merged the first deployment's PR - [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/19365/workflows/22fb60c7-4210-4bb6-b1c2-814edc058557)
- 23:37 - Created the [Pull Request for the second deployment](https://github.com/ustaxcourt/ef-cms/pull/9760)
- 23:44 - First deployment's deploy step completes
- 23:47 - Postgres migration `change-isSeniorJudge-data-type` completes (took 13 seconds)
- 23:50 - First deployment's read-only smoketests pass
- 23:50 - First deployment's load tests pass
- 23:52 - First deployment's wait for color switch step reached

(2026-02-22)

- 00:01 - First deployment switched colors
- 00:08 - Merged the second deployment's PR - [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/19372/workflows/1bd6f403-0e37-4466-9445-1b69adb312bc)
- 00:17 - Second deployment's deploy step completes
- 00:19 - Postgres migration `update-document-type` completes (took 41 seconds)
- 00:22 - Second deployment's read-only smoketests pass
- 00:23 - Second deployment's load tests pass
- 00:25 - Second deployment's wait for color switch step reached and manually approved
- 00:27 - Second deployment switched colors
