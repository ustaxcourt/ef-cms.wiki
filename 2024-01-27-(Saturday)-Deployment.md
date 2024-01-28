## General Notes

This deployment contains the latest assortment of work from Flexion. See the [bug fixes](#bugfixes) and [stories](#feature-stories) below.

### Feature Stories

- https://github.com/flexion/ef-cms/issues/9583

### Observations

_none_ 

### Timeline

(2024-1-26)

- 15:57 - Created [the Pull Request](https://github.com/ustaxcourt/ef-cms/pull/4606)


(2024-1-27)

- 16:23 - Docker container version 3.0.25 built and published to the production ECR
- 23:28 - Merged PR
- 23:45 - load tests pass
- 23:48 - read-only smoke tests pass
- 23:50 - Wait for color switch step reached


(2024-1-28)

- 00:00 - Wait for color switch step approved
- 00:03 - switched colors to blue
- 00:04 - delete `green` api mappings `api` and `public-api`, east and west 


