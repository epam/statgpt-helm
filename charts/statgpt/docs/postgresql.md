# PostgreSQL with pgvector

StatGPT stores embeddings in PostgreSQL. The database must provide the [`vector`](https://github.com/pgvector/pgvector) extension.

The chart can still deploy that database itself. Set `pgvector.enabled: true` and the chart installs a Bitnami PostgreSQL subchart, creates the `vector` extension in the application database, and, when `generic-rag` is enabled, creates a second database for it. The default name of that second database is `statgpt_generic_rag`.

That bundled database will be removed in a future release. StatGPT will then require PostgreSQL as an external dependency. New production installs should use an external server now. The bundled subchart remains supported until the release that removes it. The bundled Elasticsearch is deprecated in the same way, see [elasticsearch.md](elasticsearch.md).

Two options are recommended: a managed PostgreSQL service, or [CloudNativePG](https://cloudnative-pg.io/) running in the same cluster.

## What the applications expect

`chat-backend` and `admin-backend` read:

| Variable | Purpose |
|----------|---------|
| `PGVECTOR_HOST` | Database host |
| `PGVECTOR_PORT` | Database port, usually `5432` |
| `PGVECTOR_DATABASE` | Application database |
| `PGVECTOR_USER` / `PGVECTOR_PASSWORD` | Login. Omit the password when `PGVECTOR_USE_MSI` is `"true"` |

`generic-rag` uses its own database and must not share the backend database:

| Variable | Purpose |
|----------|---------|
| `DB_HOST` | Same host as `PGVECTOR_HOST` |
| `DB_PORT` | Same port |
| `DB_NAME` | Separate database, for example `statgpt_generic_rag` |
| `DB_USERNAME` / `DB_PASSWORD` | Login. Omit the password when `DB_MSI_ENABLED` is `"true"` |

Create the `vector` extension in every database the applications use. The login role needs permission to create tables in those databases.

With the bundled subchart, the Service name is the subchart full name. That is `<release>-pgvector` unless `pgvector.fullnameOverride` is set.

## Managed PostgreSQL

Use a managed PostgreSQL service that can install `pgvector`, create the databases and the extension there, set `pgvector.enabled: false`, and point the variables above at that server.

On Azure, [Azure Database for PostgreSQL flexible server](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview) supports the extension. See [How to use pgvector](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-use-pgvector). The chart can sign in with a password or with a managed identity (`PGVECTOR_USE_MSI: "true"` for the backends, `DB_MSI_ENABLED: "true"` for generic-rag).

Any other managed PostgreSQL with the `vector` extension is suitable. Create the same databases and grants, then set the same variables.

## CloudNativePG

CloudNativePG runs PostgreSQL inside the cluster. Manifests below go in the chart's `extraDeploy` list. They are examples: replace names, sizes, and credentials before use. Do not commit real passwords.

### Prerequisites

Install these in the cluster before the StatGPT release. They are cluster-level components, not part of this chart.

| Component | Required | Notes |
|-----------|----------|-------|
| [CloudNativePG](https://cloudnative-pg.io/documentation/current/installation_upgrade/) 1.26 or newer | Yes | 1.26 adds extension management on the `Database` resource. The operator must watch the StatGPT namespace. |
| A StorageClass | Yes | Used by the cluster volume. |
| A PostgreSQL image that includes pgvector | Yes | Use a CloudNativePG **standard** image, for example `ghcr.io/cloudnative-pg/postgresql:18.7-standard-trixie`. **System** images do not ship pgvector, and `CREATE EXTENSION vector` fails there. |
| [Barman Cloud Plugin](https://cloudnative-pg.io/plugin-barman-cloud/) | No, unless you enable backups | Provides the `ObjectStore` API (`barmancloud.cnpg.io`). Use it for production backups. Skip it only for a disposable cluster. |
| Object-storage credentials | No, unless you enable backups | Workload identity or a Secret the plugin can read. The bucket and the identity are yours. |
| `kubectl` cnpg plugin | No | Useful for `kubectl cnpg status`. |

Check the operator before installing StatGPT:

```bash
kubectl get crd clusters.postgresql.cnpg.io databases.postgresql.cnpg.io
```

When you enable backups, also check:

```bash
kubectl get crd objectstores.barmancloud.cnpg.io
kubectl rollout status deployment -n cnpg-system plugin-barman-cloud
```

The plugin namespace depends on how you installed it.

CloudNativePG names the cluster ServiceAccount after the `Cluster`. The bundled subchart already owns a ServiceAccount named after its full name (`<release>-pgvector` by default). Do not give the `Cluster` that name while the subchart is still installed.

The operator creates Services `<cluster>-rw` (read-write), `<cluster>-ro`, and `<cluster>-r`. Applications use `<cluster>-rw`.

### New cluster, empty databases

Use this when StatGPT has no data yet. Disable the bundled subchart and let CloudNativePG create the databases.

```yaml
pgvector:
  enabled: false

chat-backend:
  env:
    PGVECTOR_HOST: &pgHost my-release-postgresql-rw
    PGVECTOR_PORT: &pgPort "5432"
    PGVECTOR_DATABASE: &pgDatabase statgpt
  secrets:
    PGVECTOR_USER: &pgUser statgpt
    PGVECTOR_PASSWORD: &pgPassword "change-me"

admin-backend:
  env:
    PGVECTOR_HOST: *pgHost
    PGVECTOR_PORT: *pgPort
    PGVECTOR_DATABASE: *pgDatabase
  secrets:
    PGVECTOR_USER: *pgUser
    PGVECTOR_PASSWORD: *pgPassword

generic-rag:
  env:
    DB_HOST: *pgHost
    DB_PORT: *pgPort
    DB_NAME: statgpt_generic_rag
  secrets:
    DB_USERNAME: *pgUser
    DB_PASSWORD: *pgPassword

extraDeploy:
  - apiVersion: v1
    kind: Secret
    metadata:
      name: &appSecret my-release-postgresql-app
    type: kubernetes.io/basic-auth
    stringData:
      username: statgpt
      password: "change-me"
  - apiVersion: postgresql.cnpg.io/v1
    kind: Cluster
    metadata:
      name: &pgCluster my-release-postgresql
    spec:
      instances: 1
      imageName: ghcr.io/cloudnative-pg/postgresql:18.7-standard-trixie
      enablePDB: false
      bootstrap:
        initdb:
          database: statgpt
          owner: statgpt
          secret:
            name: *appSecret
          postInitApplicationSQL:
            - CREATE EXTENSION IF NOT EXISTS vector
      storage:
        size: 8Gi
  - apiVersion: postgresql.cnpg.io/v1
    kind: Database
    metadata:
      name: my-release-postgresql-statgpt
    spec:
      cluster:
        name: *pgCluster
      name: statgpt
      owner: statgpt
      databaseReclaimPolicy: retain
      extensions:
        - name: vector
          ensure: present
  - apiVersion: postgresql.cnpg.io/v1
    kind: Database
    metadata:
      name: my-release-postgresql-generic-rag
    spec:
      cluster:
        name: *pgCluster
      name: statgpt_generic_rag
      owner: statgpt
      databaseReclaimPolicy: retain
      extensions:
        - name: vector
          ensure: present
```

`postInitApplicationSQL` creates `vector` in `statgpt` at bootstrap. The `Database` resources keep that extension present in both databases afterward. `databaseReclaimPolicy: retain` stops the operator from dropping a database when its `Database` resource is removed. The default is `delete`.

Store the password in a secret manager and reference it from values. The copy in `stringData` and the copy in `secrets.PGVECTOR_PASSWORD` must match.

After install:

```bash
kubectl -n my-namespace get cluster my-release-postgresql
kubectl -n my-namespace get database
kubectl -n my-namespace exec my-release-postgresql-1 -- psql -d statgpt -c '\dx'
kubectl -n my-namespace exec my-release-postgresql-1 -- psql -d statgpt_generic_rag -c '\dx'
```

`vector` should be listed in both databases.

### Migrate an existing bundled database

Use this when the Bitnami subchart already holds data. CloudNativePG copies the databases once, at cluster creation, with a logical import. The bundled server must stay up until that import finishes.

Do not create the cluster and switch the application host in the same Helm upgrade. That upgrade restarts the applications while the copy is still running. The steps below are three upgrades: import, then switch the host, then remove the bundled server.

**1. Import into a new cluster.** In the first upgrade, stop writers and add the importing cluster. Set `replicaCount: 0` on `chat-backend`, `admin-backend`, and `generic-rag`. Scaling the Deployments with `kubectl` is not enough: the next Helm upgrade sets the chart replica count again. Keep `pgvector.enabled: true` and leave the Bitnami pod running.

The Service to import from is the subchart full name (`my-release-pgvector` unless `fullnameOverride` is set). The superuser password is in the subchart Secret, key `postgres-password`.

```yaml
extraDeploy:
  - apiVersion: v1
    kind: Secret
    metadata:
      name: &pgSuperuserSecret my-release-postgresql-superuser
    type: kubernetes.io/basic-auth
    stringData:
      username: postgres
      password: "same-as-the-bitnami-postgres-password"
  - apiVersion: v1
    kind: Secret
    metadata:
      name: &pgAppSecret my-release-postgresql-app
    type: kubernetes.io/basic-auth
    stringData:
      username: statgpt
      password: "same-as-the-bitnami-application-password"
  - apiVersion: postgresql.cnpg.io/v1
    kind: Cluster
    metadata:
      name: &pgCluster my-release-postgresql
    spec:
      instances: 1
      imageName: ghcr.io/cloudnative-pg/postgresql:18.7-standard-trixie
      enablePDB: false
      enableSuperuserAccess: true
      superuserSecret:
        name: *pgSuperuserSecret
      managed:
        roles:
          - name: statgpt
            ensure: present
            login: true
            passwordSecret:
              name: *pgAppSecret
      bootstrap:
        initdb:
          import:
            type: monolith
            databases:
              - statgpt
              - statgpt_generic_rag
            roles:
              - "*"
            source:
              externalCluster: bitnami-source
      externalClusters:
        - name: bitnami-source
          connectionParameters:
            host: my-release-pgvector
            dbname: postgres
            user: postgres
            sslmode: prefer
          password:
            name: *pgSuperuserSecret
            key: password
      storage:
        size: 8Gi
  - apiVersion: postgresql.cnpg.io/v1
    kind: Database
    metadata:
      name: my-release-postgresql-statgpt
    spec:
      cluster:
        name: *pgCluster
      name: statgpt
      owner: statgpt
      databaseReclaimPolicy: retain
      extensions:
        - name: vector
          ensure: present
  - apiVersion: postgresql.cnpg.io/v1
    kind: Database
    metadata:
      name: my-release-postgresql-generic-rag
    spec:
      cluster:
        name: *pgCluster
      name: statgpt_generic_rag
      owner: statgpt
      databaseReclaimPolicy: retain
      extensions:
        - name: vector
          ensure: present
```

List only databases that exist on the source, and add a `Database` resource for each one. `roles: ["*"]` copies the application role and its password once, so the applications can keep their current user and password. `managed.roles` keeps that role present and its password aligned with the app Secret after the import. `enablePDB: false` skips the PodDisruptionBudget, which can block eviction of a single instance. `databaseReclaimPolicy: retain` stops the operator from dropping a database when its `Database` resource is removed. The default is `delete`.

The import runs only when the cluster is created. A later Helm upgrade does not run it again. Take a dump from the bundled server before you start, and compare row counts after the cluster is healthy:

```bash
kubectl -n my-namespace get cluster my-release-postgresql
kubectl -n my-namespace exec my-release-postgresql-1 -- psql -d statgpt -c '\dx'
```

**2. Switch the applications.** In the next upgrade, point `PGVECTOR_HOST` and `DB_HOST` at `<cluster>-rw` and remove `replicaCount: 0` so the chart default (1) applies again. Writers stay stopped until this upgrade rolls them out against the new host.

**3. Remove the bundled server.** When the applications have been running on CloudNativePG long enough to trust it, set `pgvector.enabled: false` in a later upgrade. That removes the bundled server, its Service, and its Secret. Helm does not delete the bundled volume. Keep that volume until you no longer need to roll back.

Do not delete the CloudNativePG cluster after the bundled server is gone. A new cluster would try the import again, and the source Service would no longer exist.

The `standard` image can be a newer PostgreSQL major version than the bundled server. The import is logical, not a binary upgrade. The target image still has to contain pgvector.

### Backups

Backups are optional for a disposable cluster and expected for anything else. Install the Barman Cloud Plugin (see prerequisites), then add an `ObjectStore` and a `ScheduledBackup` that reference the same cluster name.

`ScheduledBackup.spec.schedule` has six cron fields, seconds first. `0 30 1 * * *` is 01:30 UTC every day.

On Azure, store backups in Blob Storage and authenticate with workload identity. Set `azureCredentials.inheritFromAzureAD: true`, and put the user-assigned identity client id on the cluster ServiceAccount. The identity needs permission to write to that container. Replace the storage account, container, and client id.

```yaml
  - apiVersion: postgresql.cnpg.io/v1
    kind: Cluster
    metadata:
      name: &pgCluster my-release-postgresql
    spec:
      # ... rest of the cluster ...
      serviceAccountTemplate:
        metadata:
          annotations:
            azure.workload.identity/client-id: "<USER_ASSIGNED_CLIENT_ID>"
      inheritedMetadata:
        labels:
          azure.workload.identity/use: "true"
      plugins:
        - name: &pgPlugin barman-cloud.cloudnative-pg.io
          enabled: true
          isWALArchiver: true
          parameters:
            barmanObjectName: *pgCluster
  - apiVersion: barmancloud.cnpg.io/v1
    kind: ObjectStore
    metadata:
      name: *pgCluster
    spec:
      retentionPolicy: 30d
      configuration:
        destinationPath: "https://STORAGEACCOUNT.blob.core.windows.net/CONTAINER/my-release"
        azureCredentials:
          inheritFromAzureAD: true
        data:
          compression: bzip2
        wal:
          compression: zstd
  - apiVersion: postgresql.cnpg.io/v1
    kind: ScheduledBackup
    metadata:
      name: my-release-postgresql-daily
    spec:
      schedule: "0 30 1 * * *"
      backupOwnerReference: self
      immediate: true
      cluster:
        name: *pgCluster
      method: plugin
      pluginConfiguration:
        name: *pgPlugin
```

The container path must be writable by that identity and should not be shared with an unrelated backup. See the [Barman Cloud Plugin object-store docs](https://cloudnative-pg.io/plugin-barman-cloud/docs/object_stores/).

On AWS, use an S3 path and IRSA instead. Set `s3Credentials.inheritFromIAMRole: true` and annotate the ServiceAccount with `eks.amazonaws.com/role-arn`. Outside EKS, create a Secret and reference it from `s3Credentials`.

```yaml
      serviceAccountTemplate:
        metadata:
          annotations:
            eks.amazonaws.com/role-arn: "arn:aws:iam::ACCOUNT_ID:role/BACKUP_ROLE"
```

```yaml
        destinationPath: "s3://BUCKET/my-release"
        s3Credentials:
          inheritFromIAMRole: true
```

Confirm a completed backup:

```bash
kubectl -n my-namespace get backups.postgresql.cnpg.io
kubectl cnpg status my-release-postgresql -n my-namespace
```

A healthy cluster reports continuous archiving as OK and at least one backup in phase `completed`.
