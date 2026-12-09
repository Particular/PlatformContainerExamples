# Platform Container Examples

This repository contains examples of deploying the [Particular Service Platform](https://docs.particular.net/platform/) tools (notably [ServiceControl](https://docs.particular.net/servicecontrol/) and [ServicePulse](https://docs.particular.net/servicepulse/)) using containers. These examples can be used as starting points for deployment scripts, or as a tool to learn how the different pieces work together, but should not be used as-is in production environments.

> [!NOTE]
> [Examples are not production ready](https://docs.particular.net/samples/#samples-are-not-production-ready)

## Examples

- [Deploying to Azure Container Apps using Bicep](/azure-container-apps/)
- [Running locally with Docker Compose](/docker-compose/)
- [Deploying to a Kubernetes cluster using helm](/helm/)
- [Deploying to Unraid OS](/unraid-templates/). The RavenDB templates are also available directly within Unraid via its Community Apps section.

Each example is provided for RavenDB, [PostgreSQL](https://docs.particular.net/servicecontrol/storage/postgresql/) and [SQL Server](https://docs.particular.net/servicecontrol/storage/sqlserver/) storage, which are separate samples. The PostgreSQL and SQL Server samples require ServiceControl 7 or later.
