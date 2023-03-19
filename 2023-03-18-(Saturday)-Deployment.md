## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9861
- https://github.com/flexion/ef-cms/issues/9820
- https://github.com/flexion/ef-cms/issues/9821
- https://github.com/flexion/ef-cms/issues/9823
- https://github.com/flexion/ef-cms/issues/9827
- https://github.com/flexion/ef-cms/issues/9831

### Bug Fixes

- https://github.com/flexion/ef-cms/issues/9782
- https://github.com/flexion/ef-cms/issues/9882

### Observations

### Timeline

(2023-03-13)

- 11:10 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/3253)
- 11:39 - Tests pass

(2023-03-18)

- 19:26 - Docker image 2.21.0 copied from the staging ECR to the production ECR
- 19:27 - Merged the PR [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4882/workflows/99cdd25c-662e-4c20-af52-b16998777cb0)
- 19:51 - Deploy step completes
- 19:51 - Migration starts
- 21:12 - Migration fails - docket # 27303-21, docket entry #5 could not be migrated
- 21:27 - Failing record identified and manually repaired
- 21:58 - Migration completes
- 22:12 - [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/4882/workflows/6fa092cd-9f31-4c05-acc2-6113657a381e) restarted

(2023-03-19)

- 01:13 - Re-indexing appears to be nearly complete
```
┌─────────┬───────────────────────┬────────────┬───────────┬──────┐
│ (index) │       indexName       │ countAlpha │ countBeta │ diff │
├─────────┼───────────────────────┼────────────┼───────────┼──────┤
│    0    │     'efcms-case'      │  1046211   │  1046211  │  0   │
│    1    │ 'efcms-case-deadline' │    5219    │   5219    │  0   │
│    2    │ 'efcms-docket-entry'  │  9870831   │  9870831  │  0   │
│    3    │    'efcms-message'    │  1621737   │  1621737  │  0   │
│    4    │     'efcms-user'      │   180078   │  180078   │  0   │
│    5    │   'efcms-work-item'   │  2769508   │  2768303  │ 1205 │
└─────────┴───────────────────────┴────────────┴───────────┴──────┘
Total Difference: 1205 (15492379/15493584) 99.99%
```
- 01:16 - Wait for re-index step completes
- 01:21 - Read-only smoketests pass
- 01:24 - Wait for color switch step reached and manually approved
- 01:28 - Switched colors
- 01:29 - Disabled `green` api mappings `api` and `public-api`, east and west
- 01:33 - Confirmed that the `e-consent-fields-enabled-feature-flag` feature flag is turned on