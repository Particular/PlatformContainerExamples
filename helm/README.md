# particular-platform

Helm chart to install the Particular Platform components; a set of components that allows customer to monitor and manage errors on NServiceBus and MassTransit endpoints.

**Homepage:** <https://particular.net/>

## Chart variants

There is one chart for each storage option supported by the ServiceControl error and audit instances. Pick one; they are not meant to be combined.

| Chart | Storage | Requires |
|-|-|-|
| [`ravendb`](./ravendb/) | RavenDB | A RavenDB server, see [RavenDB deployment](#ravendb-deployment) |
| [`postgresql`](./postgresql/) | [PostgreSQL](https://docs.particular.net/servicecontrol/storage/postgresql/) | A PostgreSQL database, see [PostgreSQL and SQL Server deployment](#postgresql-and-sql-server-deployment) |
| [`sqlserver`](./sqlserver/) | [SQL Server](https://docs.particular.net/servicecontrol/storage/sqlserver/) | A SQL Server database with Full-Text Search, see [PostgreSQL and SQL Server deployment](#postgresql-and-sql-server-deployment) |

The ServicePulse and Monitoring components are identical in all charts.

## Before installing the chart

In order to use the particular-platform chart, you need the following infrastructure.

1. A database for the chosen storage variant (see below for instructions)
2. A broker connection string

For the `ravendb` chart we recommend installing RavenDB using our container [`particular/servicecontrol-ravendb`](https://hub.docker.com/r/particular/servicecontrol-ravendb).

## Installing the Chart

In the following examples, replace `<chart>` with `ravendb`, `postgresql` or `sqlserver`.

To install the chart just to have a look.
This setup creates a `test-particular-platform` namespace.

```shell
helm install --generate-name --create-namespace --namespace test-particular-platform ./<chart>
```

To install the chart on a production environment.
This setup creates a `particular-platform` namespace and adds the license to the chart and also references an extra values override file for extra customization.

```shell
helm install --generate-name --create-namespace --namespace particular-platform -f <path to values overrides yaml file> --set-file licenseData=<path to license file>/license.xml ./<chart>
```

Example of a values_override.yaml file for the `ravendb` chart. For more options see its [values.yaml](./ravendb/values.yaml). The `postgresql` and `sqlserver` charts use `databaseConnectionString` instead of `ravenDBUrl`, see [PostgreSQL and SQL Server deployment](#postgresql-and-sql-server-deployment).

```yaml
transport:
  # the connection string to connect to the broker, see https://docs.particular.net/servicecontrol/transports
  connectionString: "host=my-rabbit;virtualhost=k8s;"
  # the broker type, see https://docs.particular.net/servicecontrol/transports
  type: "RabbitMQ.QuorumConventionalRouting"

ravenDBUrl: "http://my-ravendb:8080"

audit:
  # Suffixed instances with dedicated queues:
  instances:
    - suffix: "sales"
      queue: "sales.audit"
    - suffix: "marketing"
      queue: "marketing.audit"

  # or a combination of default queue names and a custom one
  instances:
    - suffix: "1"
    - suffix: "2"
    - suffix: "3"
      queue: "my_custom_queuename"

  # it is also possible to override the ravenDBUrl
    instances:
    - suffix: "sales"
      queue: "sales.audit"
      ravenDBUrl: "http://ravendb-custom:8081"
    - suffix: "marketing"
      queue: "marketing.audit"
      ravenDBUrl: "http://ravendb-custom:8082"


pulse:
  service:
    # The type of service to create
    type: "LoadBalancer"
```

## PostgreSQL and SQL Server deployment

The `postgresql` and `sqlserver` charts expect an existing database; ServiceControl creates the schemas and tables but not the database. Follow the [PostgreSQL](https://docs.particular.net/servicecontrol/storage/postgresql/) or [SQL Server](https://docs.particular.net/servicecontrol/storage/sqlserver/) storage guide to prepare the database and permissions. SQL Server needs Full-Text Search installed, which the `mcr.microsoft.com/mssql/server` image does not include.

Example values override file:

```yaml
transport:
  connectionString: "host=my-rabbit;virtualhost=k8s;"
  type: "RabbitMQ.QuorumConventionalRouting"

# PostgreSQL; for SQL Server use e.g. "Server=my-sql;Database=ServiceControl;User Id=sc;Password=...;Encrypt=True"
databaseConnectionString: "Host=my-postgres;Database=ServiceControl;Username=sc;Password=..."
```

- Set `databaseConnectionString` in a values file, not with `helm --set`. `--set` treats commas as separators, so a connection string such as `Server=my-sql,1433;...` is silently truncated at the comma.
- The connection string is passed as a plain environment variable, as the license is. Use a secret management approach appropriate for your cluster in production.
- The error instance and each audit instance use their own schema, so they can share one database. An audit instance uses the schema `sc_audit_<suffix>`. Each can also have its own `databaseConnectionString`.
- The same database role must be used for setup and for running the instances. See the database permission notes in the storage guides.
- Message bodies are kept in an [external body store](https://docs.particular.net/servicecontrol/storage/external-body/). By default the charts create a `ReadWriteOnce` PersistentVolumeClaim for the error instance and one for each audit instance, and use file system storage. To use Azure Blob Storage or Amazon S3 instead, set `error.bodyStorage.enabled` and `audit.bodyStorage.enabled` to `false` and add the `SERVICECONTROL_MESSAGEBODY_*` / `SERVICECONTROL_AUDIT_MESSAGEBODY_*` settings through `extraEnv`.
- Because of the `ReadWriteOnce` volumes, the deployments use the `Recreate` update strategy.

## RavenDB deployment

If the [storage requirements for the RavenDB container](https://docs.particular.net/servicecontrol/ravendb/containers#required-settings) cannot be met by the container hosting infrastructure, especially in cloud-hosted environments, an externally-hosted and separately-licensed RavenDB instance can also be used.

### Deploying RavenDB on an AKS cluster

The first thing we need to do is [enable CSI storage drivers](https://learn.microsoft.com/en-us/azure/aks/csi-storage-drivers#enable-csi-storage-drivers-on-an-existing-cluster) on your cluster.
In this example we are enabling [Azure Disks CSI driver](https://learn.microsoft.com/en-us/azure/aks/azure-disk-csi).

```shell
az aks update --name <cluster name> --resource-group <rg name> --enable-disk-driver
```

Once that is completed, you can run apply the following manifest (make sure to tweak storage capacity to your needs and add [resource constraints](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) as needed):

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: particular-ravendb
  labels:
    app.kubernetes.io/name: particular-ravendb
spec:
  serviceName: particular-ravendb
  selector:
    matchLabels:
      app.kubernetes.io/name: particular-ravendb
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
  volumeClaimTemplates:
    - metadata:
        name: raven-data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: managed-csi
        resources:
          requests:
            storage: 25Gi
  template:
    metadata:
      labels:
        app.kubernetes.io/name: particular-ravendb
    spec:
      securityContext:
        runAsUser: 999
        runAsGroup: 999
        fsGroup: 999
      containers:
        - name: servicecontrol-ravendb
          image: particular/servicecontrol-ravendb:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
              name: http-api
              protocol: TCP
            - containerPort: 161
              name: snmp
              protocol: TCP
          volumeMounts:
            - name: raven-data
              mountPath: /var/lib/ravendb/data
---
apiVersion: v1
kind: Service
metadata:
  name: particular-ravendb
  labels:
    app.kubernetes.io/name: particular-ravendb
spec:
  ports:
    - name: http-api
      port: 8080
      protocol: TCP
      targetPort: 8080
    - name: snmp
      port: 161
      protocol: TCP
      targetPort: 161
  selector:
    app.kubernetes.io/name: particular-ravendb
  type: ClusterIP
```

### Deploying RavenDB on an EKS cluster

You can run apply the following manifest.
This manifest assumes that the cluster was created using the new EKD Auto Mode.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
provisioner: ebs.csi.eks.amazonaws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
  encrypted: "true"
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: particular-ravendb
  labels:
    app.kubernetes.io/name: particular-ravendb
spec:
  serviceName: particular-ravendb
  selector:
    matchLabels:
      app.kubernetes.io/name: particular-ravendb
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
  volumeClaimTemplates:
    - metadata:
        name: raven-data
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: ebs-sc
        resources:
          requests:
            storage: 25Gi
  template:
    metadata:
      labels:
        app.kubernetes.io/name: particular-ravendb
    spec:
      securityContext:
        runAsUser: 999
        runAsGroup: 999
        fsGroup: 999
      nodeSelector:
        eks.amazonaws.com/compute-type: auto
      containers:
        - name: servicecontrol-ravendb
          image: particular/servicecontrol-ravendb:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
              name: http-api
              protocol: TCP
            - containerPort: 161
              name: snmp
              protocol: TCP
          volumeMounts:
            - name: raven-data
              mountPath: /var/lib/ravendb/data
---
apiVersion: v1
kind: Service
metadata:
  name: particular-ravendb
  labels:
    app.kubernetes.io/name: particular-ravendb
spec:
  ports:
    - name: http-api
      port: 8080
      protocol: TCP
      targetPort: 8080
    - name: snmp
      port: 161
      protocol: TCP
      targetPort: 161
  selector:
    app.kubernetes.io/name: particular-ravendb
  type: ClusterIP
```
