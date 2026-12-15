# Deploying to Unraid OS

These [Unraid](https://unraid.net/) container templates run the [Particular Service Platform](https://docs.particular.net/platform/). The RavenDB templates are also available directly within Unraid via its Community Apps section.

## Variants

The ServiceControl error and audit instances have one template per storage option. Pick one storage option and use its error and audit templates. The monitoring and ServicePulse templates work with every storage option.

| Storage | Error and audit templates | Database |
|-|-|-|
| RavenDB | [`servicecontrol.xml`](./servicecontrol.xml), [`servicecontrol-audit.xml`](./servicecontrol-audit.xml) | The [`servicecontrol-ravendb.xml`](./servicecontrol-ravendb.xml) container template, shared by the error and audit containers |
| [PostgreSQL](https://docs.particular.net/servicecontrol/storage/postgresql/) | [`servicecontrol-postgresql.xml`](./servicecontrol-postgresql.xml), [`servicecontrol-audit-postgresql.xml`](./servicecontrol-audit-postgresql.xml) | An existing database that you provide |
| [SQL Server](https://docs.particular.net/servicecontrol/storage/sqlserver/) | [`servicecontrol-sqlserver.xml`](./servicecontrol-sqlserver.xml), [`servicecontrol-audit-sqlserver.xml`](./servicecontrol-audit-sqlserver.xml) | An existing database that you provide, with Full-Text Search installed |

The other templates are [`servicecontrol-monitoring.xml`](./servicecontrol-monitoring.xml) and [`servicepulse.xml`](./servicepulse.xml). The ServicePulse `SERVICECONTROL_URL` defaults to the RavenDB error container, so with PostgreSQL or SQL Server set it to `http://servicecontrol-postgresql:33333` or `http://servicecontrol-sqlserver:33333`.

## Put the containers on a custom network

The containers reach each other by container name, for example `http://servicecontrol:33333`. Docker only resolves container names on a custom network, not on the default `bridge` network the templates start with.

1. In **Settings > Docker** (advanced view), set **Preserve user defined networks** to **Yes**, so Unraid keeps the network when Docker restarts.
2. Create the network: `docker network create particular`.
3. In every template, set **Network Type** to `particular`.

## RavenDB notes

- The error and audit containers share one `servicecontrol-ravendb` database container. In production, [give each instance its own database container](https://docs.particular.net/servicecontrol/ravendb/containers), and point each instance's `RAVENDB_CONNECTIONSTRING` at its own one.

## PostgreSQL and SQL Server notes

- There is no database template. The `DATABASE_CONNECTIONSTRING` of the error and audit containers must point to a database that already exists. They create their own schemas, so they can share one database. See the [PostgreSQL](https://docs.particular.net/servicecontrol/storage/postgresql/#database-permissions) or [SQL Server](https://docs.particular.net/servicecontrol/storage/sqlserver/#database-permissions) permissions.
- Message bodies are kept in an [external body store](https://docs.particular.net/servicecontrol/storage/external-body/). These templates use file system storage, with a host folder for each of the error and audit containers. The ServiceControl containers run as UID `1654`, so make each folder writable by that user, for example `chown -R 1654:1654 /mnt/cache/appdata/ServiceControl/bodies`. Otherwise setup succeeds and the container then fails to start.
- The retention periods (`ERRORRETENTIONPERIOD`, `AUDITRETENTIONPERIOD`) are required, and set in days.
