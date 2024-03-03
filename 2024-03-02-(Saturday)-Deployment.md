## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/10256
- https://github.com/flexion/ef-cms/issues/9787
- https://github.com/flexion/ef-cms/issues/10247
- https://github.com/flexion/ef-cms/issues/9584

### Bugs

- https://github.com/flexion/ef-cms/issues/10270
- https://github.com/flexion/ef-cms/issues/10257
- https://github.com/flexion/ef-cms/issues/10255
- https://github.com/flexion/ef-cms/issues/10253
- https://github.com/flexion/ef-cms/issues/10250
- https://github.com/flexion/ef-cms/issues/10225
- https://github.com/flexion/ef-cms/issues/10219


### Observations

_none_ 

### Timeline

(2024-2-5)

- 11:21 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4626)


(2024-3-02)

- 23:29 - Docker container version 3.1.3 built and published to the production ECR
- 23:31 - Merged PR
- 23:48 - Deploy steps complete
- 23:58 - load tests pass


(2024-3-03)

- 00:01 - read-only smoke tests pass
- 00:02 - Wait for color switch step reached
- 00:03 - Wait for color switch step approved
- 00:07 - switched colors to green
- 00:07 - backup-source-dynamo-table 
- 00:08 - delete `blue` api mappings `api` and `public-api`, east and west



