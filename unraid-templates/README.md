# Deploying to Unraid OS

These [Unraid](https://unraid.net/) container templates run the [Particular Service Platform](https://docs.particular.net/platform/). The `ravendb` templates are also available directly within Unraid via its Community Apps section.

## Variants

There is one set of templates for each storage option supported by the ServiceControl error and audit instances. Use the templates from one folder only; each set is self-contained.

| Folder | Storage | Database |
|-|-|-|
| [`ravendb`](./ravendb/) | RavenDB | The `servicecontrol-ravendb` container template, shared by the error and audit containers |
| [`postgresql`](./postgresql/) | [PostgreSQL](https://docs.particular.net/servicecontrol/storage/postgresql/) | An existing database that you provide |
| [`sqlserver`](./sqlserver/) | [SQL Server](https://docs.particular.net/servicecontrol/storage/sqlserver/) | An existing database that you provide, with Full-Text Search installed |

## PostgreSQL and SQL Server notes

- There is no database template. The `DATABASE_CONNECTIONSTRING` of the error and audit containers must point to a database that already exists. They create their own schemas, so they can share one database. See the [PostgreSQL](https://docs.particular.net/servicecontrol/storage/postgresql/#database-permissions) or [SQL Server](https://docs.particular.net/servicecontrol/storage/sqlserver/#database-permissions) permissions.
- Message bodies are kept in an [external body store](https://docs.particular.net/servicecontrol/storage/external-body/). These templates use file system storage, with a host folder for each of the error and audit containers. The ServiceControl containers run as UID `1654`, so make each folder writable by that user, for example `chown -R 1654:1654 /mnt/cache/appdata/ServiceControl/bodies`. Otherwise setup succeeds and the container then fails to start.
- The retention periods (`ERRORRETENTIONPERIOD`, `AUDITRETENTIONPERIOD`) are required, and set in days.
