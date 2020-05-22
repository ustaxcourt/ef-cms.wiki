# Migrating and validating legacy data

## Migration

At a high level, data migration at the US Tax Court involves:

1. Exporting data from its legacy system into data dumps.
2. Processing and cleaning the data into a format which can be processed by EF-CMS. See [the migration scripts](https://github.com/ustaxcourt/ef-cms-migration) for more information.
3. Sending that processed data to [EF-CMS’ migration endpoints](https://github.com/ustaxcourt/ef-cms/blob/staging/docs/MIGRATION.md).

## Validation

Due to the volume of legacy data and the feature difference between applications, this data must be validated manually between systems.