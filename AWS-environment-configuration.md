# AWS environments

Infrastructure that is used by EF-CMS is defined within the repository. The US Tax Court runs multiple copies of this application to provide staging, test, and production versions, and also maintains accounts to separate these environments. This document describes the decisions and processes describing the wider picture, outside of the instance of the application. 

## Existing environments

| Environment | Branch | Notes |
|-------------|--------|-------|
| [`stg`](https://ui-stg.ef-cms.ustaxcourt.gov/) | [`staging`](https://github.com/ustaxcourt/ef-cms/tree/staging) | Used by engineering to accept changes from the vendor team. 
| [`test`](https://ui-test.ef-cms.ustaxcourt.gov/) | [`test`](https://github.com/ustaxcourt/ef-cms/tree/test) | Used by Court employees for user acceptance testing, training, and demos. 
| [`prod`](https://ui-prod.ef-cms.ustaxcourt.gov/) | [`master`](https://github.com/ustaxcourt/ef-cms/tree/master) | Production environment, as of May 28, 2020 is unused (in pre-production phases). 
| [`mig`](https://ui-mig.ef-cms.ustaxcourt.gov/) | [`migration`](https://github.com/ustaxcourt/ef-cms/tree/migration) | Used by engineering to assist in developing [data migration scripts](Migrating-and-validating-legacy-data).
| [`irs`](https://ui-irs.ef-cms.ustaxcourt.gov/) | [`irs`](https://github.com/ustaxcourt/ef-cms/tree/irs) | Used by engineers at IRS to assist in developing integration software with EF-CMS. Does not receive updates at this time.

### How changes propagate between environments 

```
(all changes)
      ↓
   staging → test → master
      ↳ migration
```

## The Court’s environments

See the [general environment setup, release, and teardown documentation in EF-CMS documentation](https://github.com/ustaxcourt/ef-cms/blob/staging/docs/README.md). This is supplemental information for the Court’s environments specifically. 

### AWS accounts

AWS accounts are used to create hard permissions boundaries. Since the application’s infrastructure is provisioned automatically, these boundaries ensure that deployment scripts do not modify resources outside their environment. 

As decided on May 13, 2020, there will be two AWS accounts used in the near-future: 

1. **Production.** This account will contain the instance of EF-CMS which is used in production, including any supporting environments needed to support rolling back a deployment. As of May 22, 2020, this account does not yet exist.

2. **Pre-production.** This account will contain any instances of EF-CMS used for pre-production purposes, including environments used for staging, testing, and training. As of May 22, 2020, this account has been used for all environments to-date.

There may be need for one or more US Tax Court-owned development environments, which may warrant a third account or more in the future. 

The configuration for these accounts is defined [where?].