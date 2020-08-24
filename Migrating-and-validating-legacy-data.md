# Migrating and validating legacy data

## Migration

At a high level, data migration at the US Tax Court involves:

1. Exporting data from its legacy system into data dumps.
2. Processing and cleaning the data into a format which can be processed by EF-CMS. See [the migration scripts](https://github.com/ustaxcourt/ef-cms-migration) for more information.
3. Sending that processed data to [EF-CMS’ migration endpoints](https://github.com/ustaxcourt/ef-cms/blob/staging/docs/MIGRATION.md).

See the [Migration process](https://github.com/ustaxcourt/ef-cms-migration/blob/develop/Migration_Process.md) documentation for the technical steps involved in migration.

## Validation

Due to the volume of legacy data and the feature difference between applications, this data must be validated manually between systems. Jessica Marine, in her role as Deputy Clerk of the Court (Case Services Officer), manages the process of validating the data between systems.

### 1. Incremental approach to closed cases (1-2 months)

1. Initially, Jessica will do an initial review of the closed case data as it becomes available.
2. She will then expand to a small group of her staff — the people who do case management on behalf of the US Tax Court (Petitions/Calendar clerks, Docket clerks, Admissions clerks, Records clerks, Trial clerks, etc).
3. This group will expand as closed case data availability warrants, with a focus on choosing random staff members due to the varied nature of their required data and usage patterns. She will expand out to others (e.g., Chambers Administrators, ADCs, law clerks, etc.) in the organization as appropriate.

Throughout the process, Jessica will coordinate documenting any issues uncovered, as documented below. The team will be looking for:

- What data doesn’t match between EF-CMS and their previous system?
- What data is missing from EF-CMS that they would need to accomplish their work?

### 2. Spot-checking open cases (at least 3-4 days, uncertain timeline for fixes)

The US Tax Court anticipates a blackout window in which new case filings will not be processed into their legacy system, and will instead be held to process into EF-CMS. During that window, any open cases will be migrated and spot-checked by the above validation teams.

## Plan watchpoints

| Category | Uncertainty |
|----------|-------------|
| **Assumption** | If the data is correct for closed cases, it will be correct for open cases. |
| **Unknown** | How long will the blackout window be? |
| **Concern** | Trial sessions require filing of information with the Court in the window 21-30 days before the session. A system blackout during this time period would require planning or rescheduling.  |

## Issue reporting

Any issues related to data migration should be reported as ["issues"](https://github.com/ustaxcourt/ef-cms-migration/issues) on the ef-cms-migration repo. 


### Issue prioritization rubric
Recommend issues be tagged with the following priority to help categorize and prioritize data migration issues
|   Priority | Criteria |
|------------|----------|
| A | Issues that either block case migration or cause unwanted data loss|
| B | Issues preventing OPEN cases migrating accurately|
| C | Issues preventing CLOSED cases migrating accurately|
| D | Issues related to Dawson functionality |

Where 'D' would be reassigned to Dawson's backlog

