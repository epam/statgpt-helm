# statgpt

![Version: 1.19.0](https://img.shields.io/badge/Version-1.19.0-informational?style=flat-square) ![AppVersion: 1.0.0](https://img.shields.io/badge/AppVersion-1.0.0-informational?style=flat-square)

Umbrella chart for StatGPT solution

## PostgreSQL

**Warning:** The bundled database (`pgvector`) will be removed in a future release. Please migrate to a managed PostgreSQL service or CloudNativePG instead, see [docs/postgresql.md](docs/postgresql.md).

## Elasticsearch

**Warning:** The bundled Elasticsearch (`elasticsearch`) will be removed in a future release, together with the bundled database. Please migrate to a managed Elasticsearch service or Elastic Cloud on Kubernetes (ECK) instead, see [docs/elasticsearch.md](docs/elasticsearch.md).

## Prerequisites

- Helm 3.8.0+
- PV provisioner support in the underlying infrastructure (optional)
- Ingress controller support in the underlying infrastructure (optional)

## Requirements

Kubernetes: `>=1.23.0-0`

| Repository | Name | Version |
|------------|------|---------|
| https://charts.bitnami.com/bitnami | common | 2.14.1 |
| https://charts.bitnami.com/bitnami | elasticsearch(elasticsearch) | 21.3.2 |
| https://charts.bitnami.com/bitnami | pgvector(postgresql) | 15.5.5 |
| https://charts.dialx.ai | chat-backend(dial-extension) | 3.1.1 |
| https://charts.dialx.ai | admin-backend(dial-extension) | 3.1.1 |
| https://charts.dialx.ai | admin-frontend(dial-extension) | 3.1.1 |
| https://charts.dialx.ai | portal-frontend(dial-extension) | 3.1.1 |
| https://charts.dialx.ai | sdmx-proxy(dial-extension) | 3.1.1 |
| https://charts.dialx.ai | sdmx-proxy-config-server(dial-extension) | 3.1.1 |
| https://charts.dialx.ai | mcp-app-frontend(dial-extension) | 3.1.1 |
| https://charts.dialx.ai | generic-rag(dial-extension) | 3.1.1 |

## Validating the Chart

You can preview the generated manifests before installation.

Example for the chart with the release name `my-release` and namespace `my-namespace`:

```console
helm template my-release . --namespace my-namespace --values values.yaml
```

With environment-specific values:

```console
helm template my-release . --namespace my-namespace --values values.yaml --values envs/statgpt/dev/values.yaml
```

## Installing the Chart

First, update dependencies:

```console
helm dependency update
```

To install the chart with the release name `my-release` into namespace `my-namespace`:

```console
helm install my-release . --namespace my-namespace --values values.yaml
```

## Using Environment-Specific Values

If you have environment-specific configuration files, you can merge them with the base values.

Example for development environment:

```console
helm install my-release . --namespace my-namespace --values values.yaml --values envs/statgpt/dev/values.yaml
```

Example for production environment:

```console
helm install my-release . --namespace my-namespace --values values.yaml --values envs/statgpt/prod/values.yaml
```

## Uninstalling the Chart

To uninstall/delete the `my-release` deployment from namespace `my-namespace`:

```console
helm delete my-release --namespace my-namespace
```

The command removes all the Kubernetes components associated with the chart and deletes the release.

**NOTE**: Persistent Volumes created by StatefulSets won't be deleted automatically

## Parameters

Specify each parameter using the `--set key=value[,key=value]` argument to `helm install`. For example:

```console
helm install my-release . --namespace my-namespace --values values.yaml --set admin-frontend.image.tag=latest
```

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| _admin_frontend_version | string | `"0.6.1"` | Admin Frontend version is used for the admin-frontend image tag |
| _backend_version | string | `"0.21.0"` | Backend version is used for both chat-backend and admin-backend image tags (must be the same for both) |
| _elasticsearch_version | string | `"8.14.3-debian-12-r0"` | Elasticsearch version is used for the elasticsearch image tag |
| _generic_rag_version | string | `"0.3.3"` | Generic RAG version is used for the generic-rag image tag |
| _mcp_app_frontend_version | string | `"0.2.5"` | MCP App Frontend version is used for the mcp-app-frontend image tag |
| _pgvector_version | string | `"v0.8.1"` | PGVector extension version |
| _portal-frontend_version | string | `"0.6.8"` | Portal Frontend version is used for the portal-frontend image tag |
| _postgresql_version | string | `"16.3.0-debian-12-r14"` | PostgreSQL version is used for the postgresql image tag |
| _sdmx_proxy_version | string | `"0.7.0"` | SDMX Proxy version is used for both sdmx-proxy and sdmx-proxy-config-server image tags (must be the same for both) |
| admin-backend.autoUpdateCronJob.backoffLimit | int | `2` | Number of retries before considering a Job as failed |
| admin-backend.autoUpdateCronJob.concurrencyPolicy | string | `"Forbid"` | ConcurrencyPolicy: Forbid, Allow, or Replace |
| admin-backend.autoUpdateCronJob.enabled | bool | `false` | Enable CronJob that runs admin-backend in AUTO_UPDATE mode (batch auto-update for all eligible channels) |
| admin-backend.autoUpdateCronJob.existingSecret | string | `""` | Existing Secret name. If set, CronJob loads secrets from it via envFrom. If unset, CronJob uses the Secret created by admin-backend from admin-backend.secrets |
| admin-backend.autoUpdateCronJob.failedJobsHistoryLimit | int | `3` | Number of failed finished jobs to retain |
| admin-backend.autoUpdateCronJob.resources.limits.cpu | string | `"1000m"` | Maximum CPU limit for the auto-update job |
| admin-backend.autoUpdateCronJob.resources.limits.memory | string | `"6Gi"` | Maximum memory limit for the auto-update job |
| admin-backend.autoUpdateCronJob.resources.requests.cpu | string | `"100m"` | Minimum CPU request for the auto-update job |
| admin-backend.autoUpdateCronJob.resources.requests.memory | string | `"2Gi"` | Minimum memory request for the auto-update job |
| admin-backend.autoUpdateCronJob.schedule | string | `"0 0 * * *"` | Cron schedule (default: once a day at midnight) |
| admin-backend.autoUpdateCronJob.successfulJobsHistoryLimit | int | `3` | Number of successful finished jobs to retain |
| admin-backend.autoUpdateCronJob.ttlSecondsAfterFinished | int | `3600` | Seconds after a Job finishes (success or failure) before it is automatically deleted. Set to null to rely only on history limits |
| admin-backend.commonLabels."app.kubernetes.io/component" | string | `"application"` | Kubernetes label to identify the component as an application |
| admin-backend.containerPorts.http | int | `8000` | HTTP port for the application |
| admin-backend.enabled | bool | `false` | Indicates whether the admin-backend service is enabled |
| admin-backend.env.ADMIN_MODE | string | `"APP"` | Application mode for admin settings |
| admin-backend.env.ADMIN_ROLES_CLAIM | string | `"environment-specific"` | Claim used to identify user roles (required if OIDC_AUTH_ENABLED="true") |
| admin-backend.env.ADMIN_ROLES_VALUES | string | `"environment-specific"` | Values within the role claim that signify admin access (required if OIDC_AUTH_ENABLED="true") |
| admin-backend.env.ADMIN_SCOPE_CLAIM | string | `"environment-specific"` | Name of the access token field (required if OIDC_AUTH_ENABLED="true" and ADMIN_SCOPE_CLAIM_VALIDATION_ENABLED="true") |
| admin-backend.env.ADMIN_SCOPE_CLAIM_VALIDATION_ENABLED | string | `"true"` | If "true", the admin portal will check for scopes in the OIDC token, otherwise this check will be skipped |
| admin-backend.env.ADMIN_SCOPE_VALUE | string | `"environment-specific"` | Scope claim value (required if OIDC_AUTH_ENABLED="true" and ADMIN_SCOPE_CLAIM_VALIDATION_ENABLED="true") |
| admin-backend.env.DIAL_URL | string | `"environment-specific"` | URL for DIAL application |
| admin-backend.env.ELASTIC_CONNECTION_STRING | string | `"environment-specific"` | Connection string for Elasticsearch |
| admin-backend.env.ELASTIC_INDICATORS_INDEX | string | `"environment-specific"` | Index for Elasticsearch indicators |
| admin-backend.env.ELASTIC_MATCHING_INDEX | string | `"environment-specific"` | Index for Elasticsearch matching |
| admin-backend.env.OIDC_AUTH_ENABLED | string | `"true"` | Enable or disable OIDC authentication |
| admin-backend.env.OIDC_CLIENT_ID | string | `"environment-specific"` | Client ID for OIDC authentication (required if OIDC_AUTH_ENABLED="true") |
| admin-backend.env.OIDC_CONFIGURATION_ENDPOINT | string | `"environment-specific"` | URL to fetch OIDC configuration (required if OIDC_AUTH_ENABLED="true") |
| admin-backend.env.OIDC_ISSUER | string | `"environment-specific"` | OIDC issuer URL (required if OIDC_AUTH_ENABLED="true") |
| admin-backend.env.OIDC_USERNAME_CLAIM | string | `"environment-specific"` | Specify claim used for the username extraction (required if OIDC_AUTH_ENABLED="true") |
| admin-backend.env.PGVECTOR_DATABASE | string | `"environment-specific"` | Database name for PGVector |
| admin-backend.env.PGVECTOR_HOST | string | `"environment-specific"` | Host for PGVector database |
| admin-backend.env.PGVECTOR_MSI_SCOPE | string | `"https://ossrdbms-aad.database.windows.net/.default"` | MSI scope for Azure PostgreSQL (used when PGVECTOR_USE_MSI is "true") |
| admin-backend.env.PGVECTOR_MSI_TOKEN_REFRESH_TIMEOUT | string | `"86400"` | MSI token refresh timeout in seconds (used when PGVECTOR_USE_MSI is "true") |
| admin-backend.env.PGVECTOR_PORT | string | `"environment-specific"` | Port for PGVector database |
| admin-backend.env.PGVECTOR_USE_MSI | string | `"false"` | Use Azure Managed Identity for PostgreSQL (set to "true" to use MSI instead of PGVECTOR_PASSWORD) |
| admin-backend.env.WEB_CONCURRENCY | string | `"1"` | Number of concurrent web processes |
| admin-backend.image.pullPolicy | string | `"Always"` | Image pull policy |
| admin-backend.image.registry | string | `"docker.io"` | Docker registry URL |
| admin-backend.image.repository | string | `"epam/statgpt-admin-backend"` | Image repository name |
| admin-backend.image.tag | string | `"0.21.0"` | Image tag or version |
| admin-backend.ingress | object | `{"annotations":{"nginx.ingress.kubernetes.io/proxy-connect-timeout":"600","nginx.ingress.kubernetes.io/proxy-read-timeout":"600","nginx.ingress.kubernetes.io/proxy-send-timeout":"600"},"enabled":false,"ingressClassName":"nginx","path":"/admin/api"}` | Example for data related variables DATA_PORTAL_API_KEY: "example" ## Ingress Configuration ### ref: https://kubernetes.io/docs/concepts/services-networking/ingress/ |
| admin-backend.ingress.annotations | object | `{"nginx.ingress.kubernetes.io/proxy-connect-timeout":"600","nginx.ingress.kubernetes.io/proxy-read-timeout":"600","nginx.ingress.kubernetes.io/proxy-send-timeout":"600"}` | NGINX annotations for proxy configuration |
| admin-backend.ingress.enabled | bool | `false` | Enable Ingress resource |
| admin-backend.ingress.ingressClassName | string | `"nginx"` | Specify the Ingress class name |
| admin-backend.ingress.path | string | `"/admin/api"` | Path for the Ingress resource |
| admin-backend.initContainers[0].env[0].name | string | `"ADMIN_MODE"` |  |
| admin-backend.initContainers[0].env[0].value | string | `"INIT"` |  |
| admin-backend.initContainers[0].env[10].name | string | `"DIAL_API_KEY"` |  |
| admin-backend.initContainers[0].env[10].valueFrom.secretKeyRef.key | string | `"DIAL_API_KEY"` |  |
| admin-backend.initContainers[0].env[10].valueFrom.secretKeyRef.name | string | `"{{ template \"dialExtension.names.fullname\" . }}"` |  |
| admin-backend.initContainers[0].env[10].valueFrom.secretKeyRef.optional | bool | `true` |  |
| admin-backend.initContainers[0].env[1].name | string | `"PGVECTOR_HOST"` |  |
| admin-backend.initContainers[0].env[1].value | string | `"{{ .Values.env.PGVECTOR_HOST}}"` |  |
| admin-backend.initContainers[0].env[2].name | string | `"PGVECTOR_PORT"` |  |
| admin-backend.initContainers[0].env[2].value | string | `"{{ .Values.env.PGVECTOR_PORT }}"` |  |
| admin-backend.initContainers[0].env[3].name | string | `"PGVECTOR_DATABASE"` |  |
| admin-backend.initContainers[0].env[3].value | string | `"{{ .Values.env.PGVECTOR_DATABASE }}"` |  |
| admin-backend.initContainers[0].env[4].name | string | `"PGVECTOR_USE_MSI"` |  |
| admin-backend.initContainers[0].env[4].value | string | `"{{ .Values.env.PGVECTOR_USE_MSI }}"` |  |
| admin-backend.initContainers[0].env[5].name | string | `"PGVECTOR_MSI_SCOPE"` |  |
| admin-backend.initContainers[0].env[5].value | string | `"{{ .Values.env.PGVECTOR_MSI_SCOPE }}"` |  |
| admin-backend.initContainers[0].env[6].name | string | `"PGVECTOR_MSI_TOKEN_REFRESH_TIMEOUT"` |  |
| admin-backend.initContainers[0].env[6].value | string | `"{{ .Values.env.PGVECTOR_MSI_TOKEN_REFRESH_TIMEOUT }}"` |  |
| admin-backend.initContainers[0].env[7].name | string | `"DIAL_URL"` |  |
| admin-backend.initContainers[0].env[7].value | string | `"{{ .Values.env.DIAL_URL }}"` |  |
| admin-backend.initContainers[0].env[8].name | string | `"PGVECTOR_USER"` |  |
| admin-backend.initContainers[0].env[8].valueFrom.secretKeyRef.key | string | `"PGVECTOR_USER"` |  |
| admin-backend.initContainers[0].env[8].valueFrom.secretKeyRef.name | string | `"{{ template \"dialExtension.names.fullname\" . }}"` |  |
| admin-backend.initContainers[0].env[9].name | string | `"PGVECTOR_PASSWORD"` |  |
| admin-backend.initContainers[0].env[9].valueFrom.secretKeyRef.key | string | `"PGVECTOR_PASSWORD"` |  |
| admin-backend.initContainers[0].env[9].valueFrom.secretKeyRef.name | string | `"{{ template \"dialExtension.names.fullname\" . }}"` |  |
| admin-backend.initContainers[0].env[9].valueFrom.secretKeyRef.optional | bool | `true` |  |
| admin-backend.initContainers[0].image | string | `"{{ .Values.image.registry }}/{{ .Values.image.repository }}:{{ .Values.image.tag }}"` |  |
| admin-backend.initContainers[0].imagePullPolicy | string | `"{{ .Values.image.pullPolicy }}"` |  |
| admin-backend.initContainers[0].name | string | `"alembic"` |  |
| admin-backend.livenessProbe.enabled | bool | `true` | Enable livenessProbe |
| admin-backend.livenessProbe.failureThreshold | int | `10` | Number of consecutive failures before the pod is restarted |
| admin-backend.livenessProbe.timeoutSeconds | int | `10` | Timeout in seconds for the liveness probe |
| admin-backend.metrics.enabled | bool | `false` | Enable metrics collection |
| admin-backend.metrics.serviceMonitor.enabled | bool | `false` | Enable Prometheus ServiceMonitor for metrics |
| admin-backend.readinessProbe.enabled | bool | `true` | Enable readinessProbe |
| admin-backend.readinessProbe.failureThreshold | int | `10` | Number of consecutive failures before the pod is marked as not ready |
| admin-backend.readinessProbe.timeoutSeconds | int | `10` | Timeout in seconds for the readiness probe |
| admin-backend.resources.limits.cpu | string | `"1000m"` | Maximum CPU limit for the container |
| admin-backend.resources.limits.memory | string | `"6Gi"` | Maximum memory limit for the container |
| admin-backend.resources.requests.cpu | string | `"100m"` | Minimum CPU request for resource scheduling |
| admin-backend.resources.requests.memory | string | `"2Gi"` | Minimum memory request for resource scheduling |
| admin-backend.secrets | object | `{}` |  |
| admin-frontend.commonLabels."app.kubernetes.io/component" | string | `"application"` | Kubernetes label to identify the component as an application |
| admin-frontend.containerPorts.http | int | `3000` | HTTP port for the application |
| admin-frontend.enabled | bool | `false` | Indicates whether the admin-frontend service is enabled |
| admin-frontend.env.API_URL | string | `"environment-specific"` | API URL for admin-backend |
| admin-frontend.env.AUTH_TRUST_HOST | string | `"true"` | Trust the Host and X-Forwarded-* headers from a reverse proxy or ingress. Auth.js treats any non-empty value, including "false", as enabled. To disable it, set it to null |
| admin-frontend.env.AUTH_URL | string | `"environment-specific"` | Public URL of the admin frontend, used by Auth.js. Enables user authentication. To run without authentication, set it to null and set admin-backend.env.OIDC_AUTH_ENABLED to "false" |
| admin-frontend.env.DIAL_API_URL | string | `"environment-specific"` | DIAL API URL |
| admin-frontend.env.ENABLE_DISCOVERY_DATASETS | string | `"false"` | Enable Grade C (discovery) datasets |
| admin-frontend.image.pullPolicy | string | `"Always"` | Image pull policy |
| admin-frontend.image.registry | string | `"docker.io"` | Docker registry URL |
| admin-frontend.image.repository | string | `"epam/statgpt-admin-frontend"` | Image repository name |
| admin-frontend.image.tag | string | `"0.6.1"` | Image tag or version |
| admin-frontend.ingress.annotations | object | `{"nginx.ingress.kubernetes.io/proxy-connect-timeout":"600","nginx.ingress.kubernetes.io/proxy-read-timeout":"600","nginx.ingress.kubernetes.io/proxy-send-timeout":"600"}` | NGINX annotations for proxy configuration |
| admin-frontend.ingress.enabled | bool | `false` | Enable Ingress resource |
| admin-frontend.ingress.ingressClassName | string | `"nginx"` | Specify the Ingress class name |
| admin-frontend.ingress.path | string | `"/"` | Path for the Ingress resource |
| admin-frontend.livenessProbe.enabled | bool | `true` | Enable livenessProbe |
| admin-frontend.livenessProbe.httpGet | object | `{"path":"/api/health"}` | HTTP GET request configuration for liveness probe |
| admin-frontend.livenessProbe.httpGet.path | string | `"/api/health"` | Health check endpoint path |
| admin-frontend.metrics.enabled | bool | `false` | Enable metrics collection |
| admin-frontend.metrics.serviceMonitor.enabled | bool | `false` | Enable Prometheus ServiceMonitor for metrics |
| admin-frontend.readinessProbe.enabled | bool | `true` | Enable readinessProbe |
| admin-frontend.readinessProbe.httpGet | object | `{"path":"/api/health"}` | HTTP GET request configuration for liveness probe |
| admin-frontend.readinessProbe.httpGet.path | string | `"/api/health"` | Health check endpoint path |
| admin-frontend.resources.limits.cpu | string | `"1000m"` | Maximum CPU limit for the container |
| admin-frontend.resources.limits.memory | string | `"6Gi"` | Maximum memory limit for the container |
| admin-frontend.resources.requests.cpu | string | `"500m"` | Minimum CPU request for resource scheduling |
| admin-frontend.resources.requests.memory | string | `"1Gi"` | Minimum memory request for resource scheduling |
| admin-frontend.secrets | object | `{}` |  |
| chat-backend.commonLabels."app.kubernetes.io/component" | string | `"application"` | Kubernetes label to identify the component as an application |
| chat-backend.containerPorts.http | int | `5000` | HTTP port for the application |
| chat-backend.enabled | bool | `false` | Indicates whether the chat-backend service is enabled |
| chat-backend.env.DIAL_APP_NAME | string | `"StatGPT"` | Name of the DIAL app for OpenTelemetry |
| chat-backend.env.DIAL_SHOW_DEBUG_STAGES | string | `"false"` | Show debug stages in DIAL |
| chat-backend.env.DIAL_SHOW_STAGE_SECONDS | string | `"false"` | Show stage seconds in DIAL |
| chat-backend.env.DIAL_URL | string | `"environment-specific"` | URL for DIAL application |
| chat-backend.env.ELASTIC_CONNECTION_STRING | string | `"environment-specific"` | Connection string for Elasticsearch |
| chat-backend.env.ELASTIC_INDICATORS_INDEX | string | `"environment-specific"` | Index for Elasticsearch indicators |
| chat-backend.env.ELASTIC_MATCHING_INDEX | string | `"environment-specific"` | Index for Elasticsearch matching |
| chat-backend.env.LANGCHAIN_DEBUG | string | `"false"` | Enable debug logging for Langchain |
| chat-backend.env.LANGCHAIN_DEFAULT_SEED | string | `"820288"` | Default seed for Langchain operations |
| chat-backend.env.LANGCHAIN_VERBOSE | string | `"false"` | Enable verbose logging for Langchain |
| chat-backend.env.PGVECTOR_DATABASE | string | `"environment-specific"` | Database name for PGVector |
| chat-backend.env.PGVECTOR_HOST | string | `"environment-specific"` | Host for PGVector database |
| chat-backend.env.PGVECTOR_MSI_SCOPE | string | `"https://ossrdbms-aad.database.windows.net/.default"` | MSI scope for Azure PostgreSQL (used when PGVECTOR_USE_MSI is "true") |
| chat-backend.env.PGVECTOR_MSI_TOKEN_REFRESH_TIMEOUT | string | `"86400"` | MSI token refresh timeout in seconds (used when PGVECTOR_USE_MSI is "true") |
| chat-backend.env.PGVECTOR_PORT | string | `"environment-specific"` | Port for PGVector database |
| chat-backend.env.PGVECTOR_USE_MSI | string | `"false"` | Use Azure Managed Identity for PostgreSQL (set to "true" to use MSI instead of PGVECTOR_PASSWORD) |
| chat-backend.env.WEB_CONCURRENCY | string | `"1"` | Number of concurrent web processes |
| chat-backend.image.pullPolicy | string | `"Always"` | Image pull policy |
| chat-backend.image.registry | string | `"docker.io"` | Docker registry URL |
| chat-backend.image.repository | string | `"epam/statgpt-chat-backend"` | Image repository name |
| chat-backend.image.tag | string | `"0.21.0"` | Image tag or version |
| chat-backend.livenessProbe.enabled | bool | `true` | Enable livenessProbe |
| chat-backend.livenessProbe.initialDelaySeconds | int | `180` | Initial delay in seconds before liveness probe starts (increased to prevent premature pod restarts during PostgreSQL initialization) |
| chat-backend.metrics.enabled | bool | `false` | Enable metrics collection |
| chat-backend.metrics.serviceMonitor.enabled | bool | `false` | Enable Prometheus ServiceMonitor for metrics |
| chat-backend.podSecurityContext.enabled | bool | `true` | Enable security context for the pod |
| chat-backend.podSecurityContext.runAsUser | int | `5678` | User ID under which the pod runs |
| chat-backend.readinessProbe.enabled | bool | `true` | Enable readinessProbe |
| chat-backend.resources.limits.cpu | string | `"1000m"` | Maximum CPU limit for the container |
| chat-backend.resources.limits.memory | string | `"4Gi"` | Maximum memory limit for the container |
| chat-backend.resources.requests.cpu | string | `"100m"` | Minimum CPU request for resource scheduling |
| chat-backend.resources.requests.memory | string | `"2Gi"` | Minimum memory request for resource scheduling |
| chat-backend.secrets | object | `{}` |  |
| elasticsearch.coordinating.replicaCount | int | `0` | Number of coordinating node replicas |
| elasticsearch.data.replicaCount | int | `0` | Number of data node replicas |
| elasticsearch.enabled | bool | `false` | Indicates whether the elasticsearch service is enabled |
| elasticsearch.image.registry | string | `"docker.io"` | Docker registry URL |
| elasticsearch.image.repository | string | `"bitnamilegacy/elasticsearch"` | Image repository name |
| elasticsearch.image.tag | string | `"8.14.3-debian-12-r0"` | Image tag or version |
| elasticsearch.ingest.replicaCount | int | `0` | Number of ingest node replicas |
| elasticsearch.kibanaEnabled | bool | `false` | Indicates whether Kibana is enabled |
| elasticsearch.master.masterOnly | bool | `false` | Specifies if master nodes are master-only |
| elasticsearch.master.replicaCount | int | `1` | Number of master replicas |
| elasticsearch.master.resources.limits.cpu | string | `"1500m"` | Maximum CPU limit for the container |
| elasticsearch.master.resources.limits.memory | string | `"1Gi"` | Maximum memory limit for the container |
| elasticsearch.master.resources.requests.cpu | string | `"500m"` | Minimum CPU request for resource scheduling |
| elasticsearch.master.resources.requests.memory | string | `"0.75Gi"` | Minimum memory request for resource scheduling |
| elasticsearch.metrics.image.repository | string | `"bitnamilegacy/elasticsearch-exporter"` | Fix: override deprecated repository with the updated one |
| elasticsearch.security.enabled | bool | `true` | Enable security features |
| elasticsearch.security.tls | object | `{"autoGenerated":true}` | Auto-generate TLS certificates |
| elasticsearch.sysctlImage.repository | string | `"bitnamilegacy/os-shell"` | Fix: override deprecated repository with the updated one |
| elasticsearch.volumePermissions.image.repository | string | `"bitnamilegacy/os-shell"` | Fix: override deprecated repository with the updated one |
| generic-rag.commonLabels."app.kubernetes.io/component" | string | `"application"` | Kubernetes label to identify the component as an application |
| generic-rag.containerPorts.http | int | `5000` | HTTP port for the application |
| generic-rag.enabled | bool | `false` | Indicates whether the generic-rag service is enabled |
| generic-rag.env.DB_HOST | string | `"environment-specific"` | Host of the PostgreSQL database (requires the pgvector extension) |
| generic-rag.env.DB_MSI_ENABLED | string | `"false"` | Use Azure Managed Identity for PostgreSQL (set to "true" to use MSI instead of DB_PASSWORD) |
| generic-rag.env.DB_NAME | string | `"environment-specific"` | Name of the PostgreSQL database (must not share schema with backend PGVECTOR_DATABASE) |
| generic-rag.env.DB_PORT | string | `"5432"` | Port of the PostgreSQL database |
| generic-rag.env.DIAL_URL | string | `"environment-specific"` | URL for DIAL application |
| generic-rag.env.ENABLE_DEBUG_STAGES | string | `"false"` | Report debug stages in the DIAL conversation |
| generic-rag.env.IN_MEMORY_CACHE_CAPACITY | string | `"128MiB"` | Capacity of the in-memory file cache (e.g. "128MiB", "1GiB") |
| generic-rag.env.IN_MEMORY_CACHE_ENABLED | string | `"true"` | Enable the in-memory file cache |
| generic-rag.image.pullPolicy | string | `"Always"` | Image pull policy |
| generic-rag.image.registry | string | `"docker.io"` | Docker registry URL |
| generic-rag.image.repository | string | `"epam/ai-dial-generic-rag-backend"` | Image repository name |
| generic-rag.image.tag | string | `"0.3.3"` | Image tag or version |
| generic-rag.ingress.annotations | object | `{"nginx.ingress.kubernetes.io/proxy-connect-timeout":"600","nginx.ingress.kubernetes.io/proxy-read-timeout":"600","nginx.ingress.kubernetes.io/proxy-send-timeout":"600"}` | NGINX annotations for proxy configuration |
| generic-rag.ingress.enabled | bool | `false` | Enable Ingress resource |
| generic-rag.ingress.ingressClassName | string | `"nginx"` | Specify the Ingress class name |
| generic-rag.ingress.path | string | `"/"` | Path for the Ingress resource |
| generic-rag.livenessProbe.enabled | bool | `true` | Enable livenessProbe |
| generic-rag.livenessProbe.httpGet | object | `{"path":"/health"}` | HTTP GET request configuration for liveness probe |
| generic-rag.livenessProbe.httpGet.path | string | `"/health"` | Health check endpoint path |
| generic-rag.livenessProbe.initialDelaySeconds | int | `180` | Initial delay in seconds before liveness probe starts (increased to prevent premature pod restarts during application startup) |
| generic-rag.metrics.enabled | bool | `false` | Enable metrics collection |
| generic-rag.metrics.serviceMonitor.enabled | bool | `false` | Enable Prometheus ServiceMonitor for metrics |
| generic-rag.readinessProbe.enabled | bool | `true` | Enable readinessProbe |
| generic-rag.readinessProbe.httpGet | object | `{"path":"/health"}` | HTTP GET request configuration for readiness probe |
| generic-rag.readinessProbe.httpGet.path | string | `"/health"` | Health check endpoint path |
| generic-rag.resources.limits.cpu | string | `"2000m"` | Maximum CPU limit for the container |
| generic-rag.resources.limits.memory | string | `"4Gi"` | Maximum memory limit for the container |
| generic-rag.resources.requests.cpu | string | `"500m"` | Minimum CPU request for resource scheduling |
| generic-rag.resources.requests.memory | string | `"1Gi"` | Minimum memory request for resource scheduling |
| generic-rag.secrets | object | `{}` |  |
| mcp-app-frontend.commonLabels."app.kubernetes.io/component" | string | `"application"` | Kubernetes label to identify the component as an application |
| mcp-app-frontend.containerPorts.http | int | `8080` | HTTP port for the application |
| mcp-app-frontend.enabled | bool | `false` | Indicates whether the mcp-app-frontend service is enabled |
| mcp-app-frontend.env.VITE_BASE_URL | string | `"environment-specific"` | Public origin for widget assets (must match MCP_APP_ORIGIN) |
| mcp-app-frontend.image.pullPolicy | string | `"Always"` | Image pull policy |
| mcp-app-frontend.image.registry | string | `"docker.io"` | Docker registry URL |
| mcp-app-frontend.image.repository | string | `"epam/statgpt-mcp-app-frontend"` | Image repository name |
| mcp-app-frontend.image.tag | string | `"0.2.5"` | Image tag or version |
| mcp-app-frontend.ingress.annotations | object | `{"nginx.ingress.kubernetes.io/proxy-connect-timeout":"600","nginx.ingress.kubernetes.io/proxy-read-timeout":"600","nginx.ingress.kubernetes.io/proxy-send-timeout":"600"}` | NGINX annotations for proxy configuration |
| mcp-app-frontend.ingress.enabled | bool | `false` | Enable Ingress resource |
| mcp-app-frontend.ingress.ingressClassName | string | `"nginx"` | Specify the Ingress class name |
| mcp-app-frontend.ingress.path | string | `"/"` | Path for the Ingress resource |
| mcp-app-frontend.livenessProbe.enabled | bool | `true` | Enable livenessProbe |
| mcp-app-frontend.livenessProbe.httpGet | object | `{"path":"/"}` | HTTP GET request configuration for liveness probe |
| mcp-app-frontend.livenessProbe.httpGet.path | string | `"/"` | Health check endpoint path (a static SPA, so there is no /health route) |
| mcp-app-frontend.metrics.enabled | bool | `false` | Enable metrics collection |
| mcp-app-frontend.metrics.serviceMonitor.enabled | bool | `false` | Enable Prometheus ServiceMonitor for metrics |
| mcp-app-frontend.readinessProbe.enabled | bool | `true` | Enable readinessProbe |
| mcp-app-frontend.readinessProbe.httpGet | object | `{"path":"/"}` | HTTP GET request configuration for readiness probe |
| mcp-app-frontend.readinessProbe.httpGet.path | string | `"/"` | Health check endpoint path (a static SPA, so there is no /health route) |
| mcp-app-frontend.resources.limits.cpu | string | `"500m"` | Maximum CPU limit for the container |
| mcp-app-frontend.resources.limits.memory | string | `"512Mi"` | Maximum memory limit for the container |
| mcp-app-frontend.resources.requests.cpu | string | `"50m"` | Minimum CPU request for resource scheduling |
| mcp-app-frontend.resources.requests.memory | string | `"128Mi"` | Minimum memory request for resource scheduling |
| mcp-app-frontend.secrets | object | `{}` |  |
| pgvector.auth.database | string | `"statgpt"` | Database name |
| pgvector.auth.username | string | `"statgpt"` | Custom database username |
| pgvector.enabled | bool | `false` | Indicates whether the pgvector service is enabled |
| pgvector.image.registry | string | `"docker.io"` | Docker registry URL |
| pgvector.image.repository | string | `"bitnamilegacy/postgresql"` | Image repository name |
| pgvector.image.tag | string | `"16.3.0-debian-12-r14"` | Image tag or version |
| pgvector.metrics.image.repository | string | `"bitnamilegacy/postgres-exporter"` | Fix: override deprecated repository with the updated one |
| pgvector.pgvectorVersion | string | `"v0.8.1"` | PGVector extension version to build and install |
| pgvector.postgresqlSharedPreloadLibraries | string | `"pgaudit,vector"` | PostgreSQL shared preload libraries including pgaudit for auditing and vector for pgvector extension |
| pgvector.primary.extraVolumeMounts | list | `[{"mountPath":"/opt/bitnami/postgresql/lib","name":"postgresql-files","subPath":"postgresql-files/lib"},{"mountPath":"/opt/bitnami/postgresql/share","name":"postgresql-files","subPath":"postgresql-files/share"}]` | Mount complete PostgreSQL directories (lib and share) with pgvector extension included |
| pgvector.primary.extraVolumes | list | `[{"emptyDir":{},"name":"postgresql-files"}]` | Shared volume for storing complete PostgreSQL directories with pgvector extension |
| pgvector.primary.initContainers | list | `[{"command":["/bin/bash","-c","set -e\necho \"=== Setting up PostgreSQL with pgvector extension ===\"\n\nPGVECTOR_VERSION=\"{{ .Values.pgvectorVersion }}\"\necho \"Installing pgvector version: $PGVECTOR_VERSION\"\n\n# Create directory structure in shared volume\nmkdir -p /shared/postgresql-files/lib /shared/postgresql-files/share\n\n# Copy entire existing PostgreSQL directories to preserve all libraries and extensions\necho \"Copying existing PostgreSQL directories...\"\ncp -r /opt/bitnami/postgresql/lib/* /shared/postgresql-files/lib/\ncp -r /opt/bitnami/postgresql/share/* /shared/postgresql-files/share/\n\n# Install build dependencies for compiling pgvector\necho \"Installing build dependencies...\"\ninstall_packages git build-essential\n\n# Clone and build pgvector from source\necho \"Building pgvector extension version $PGVECTOR_VERSION...\"\ncd /tmp\ngit clone --branch \"$PGVECTOR_VERSION\" https://github.com/pgvector/pgvector.git\ncd pgvector\nexport PG_CONFIG=/opt/bitnami/postgresql/bin/pg_config\nmake clean && make\n\n# Add compiled pgvector files to the copied PostgreSQL directories\necho \"Installing pgvector files...\"\ncp vector.so /shared/postgresql-files/lib/\ncp sql/vector--*.sql /shared/postgresql-files/share/extension/\ncp vector.control /shared/postgresql-files/share/extension/\n\n# Set proper ownership for Bitnami PostgreSQL user\nchown -R 1001:1001 /shared\n\n# Verify installation\necho \"Verifying pgvector installation...\"\nls -la /shared/postgresql-files/lib/vector.so\nls -la /shared/postgresql-files/share/extension/vector.control\n\necho \"=== pgvector $PGVECTOR_VERSION setup completed successfully ===\"\n"],"image":"{{ .Values.image.registry }}/{{ .Values.image.repository }}:{{ .Values.image.tag }}","name":"setup-pgvector","securityContext":{"runAsNonRoot":false,"runAsUser":0},"volumeMounts":[{"mountPath":"/shared","name":"postgresql-files"}]}]` | Build and install pgvector extension by copying existing PostgreSQL directories and adding pgvector files |
| pgvector.primary.initdb | object | `{"scriptsConfigMap":"{{ .Release.Name }}-pgvector-init"}` | Database initialization scripts for creating vector extensions and additional databases |
| pgvector.primary.initdb.scriptsConfigMap | string | `"{{ .Release.Name }}-pgvector-init"` | Mounts the templated ConfigMap generated from templates/pgvector-init-configmap.yaml |
| pgvector.primary.resources.limits.cpu | string | `"2000m"` | Maximum CPU limit for the container |
| pgvector.primary.resources.limits.memory | string | `"2Gi"` | Maximum memory limit for the container |
| pgvector.primary.resources.requests.cpu | string | `"1000m"` | Minimum CPU request for resource scheduling |
| pgvector.primary.resources.requests.memory | string | `"1Gi"` | Minimum memory request for resource scheduling |
| pgvector.volumePermissions.image.repository | string | `"bitnamilegacy/os-shell"` | Fix: override deprecated repository with the updated one |
| portal-frontend.commonLabels."app.kubernetes.io/component" | string | `"application"` | Kubernetes label to identify the component as an application |
| portal-frontend.containerPorts.http | int | `3000` | HTTP port for the application |
| portal-frontend.enabled | bool | `false` | Indicates whether the portal-frontend service is enabled |
| portal-frontend.env.AUTH_TRUST_HOST | string | `"true"` | Trust the Host and X-Forwarded-* headers from a reverse proxy or ingress. Auth.js treats any non-empty value, including "false", as enabled. To disable it, set it to null |
| portal-frontend.env.AUTH_URL | string | `"environment-specific"` | URL for NextAuth service |
| portal-frontend.env.CROSS_DATASET_MODE | string | `"false"` | Enable cross-dataset mode to allow viewing, filtering, and configuring grid views across multiple datasets |
| portal-frontend.env.DEFAULT_MODEL | string | `"environment-specific"` | Default model |
| portal-frontend.env.DIAL_API_URL | string | `"environment-specific"` | DIAL API URL |
| portal-frontend.env.DIAL_API_VERSION | string | `"environment-specific"` | DIAL API Version |
| portal-frontend.env.INFO_BANNER_MESSAGE | string | `"version: {{ .Values.image.tag }}"` | Markdown message displayed in the informational banner below the footer (leave empty to hide) |
| portal-frontend.image.pullPolicy | string | `"Always"` | Image pull policy |
| portal-frontend.image.registry | string | `"docker.io"` | Docker registry URL |
| portal-frontend.image.repository | string | `"epam/statgpt-global-trusted-data-commons"` | Image repository name |
| portal-frontend.image.tag | string | `"0.6.8"` | Image tag or version |
| portal-frontend.ingress.annotations | object | `{"nginx.ingress.kubernetes.io/proxy-connect-timeout":"600","nginx.ingress.kubernetes.io/proxy-read-timeout":"600","nginx.ingress.kubernetes.io/proxy-send-timeout":"600"}` | NGINX annotations for proxy configuration |
| portal-frontend.ingress.enabled | bool | `false` | Enable Ingress resource |
| portal-frontend.ingress.ingressClassName | string | `"nginx"` | Specify the Ingress class name |
| portal-frontend.ingress.path | string | `"/"` | Path for the Ingress resource |
| portal-frontend.livenessProbe.enabled | bool | `true` | Enable livenessProbe |
| portal-frontend.livenessProbe.httpGet | object | `{"path":"/api/health"}` | HTTP GET request configuration for liveness probe |
| portal-frontend.livenessProbe.httpGet.path | string | `"/api/health"` | Health check endpoint path |
| portal-frontend.metrics.enabled | bool | `false` | Enable metrics collection |
| portal-frontend.metrics.serviceMonitor.enabled | bool | `false` | Enable Prometheus ServiceMonitor for metrics |
| portal-frontend.readinessProbe.enabled | bool | `true` | Enable readinessProbe |
| portal-frontend.readinessProbe.httpGet | object | `{"path":"/api/health"}` | HTTP GET request configuration for liveness probe |
| portal-frontend.readinessProbe.httpGet.path | string | `"/api/health"` | Health check endpoint path |
| portal-frontend.resources.limits.cpu | string | `"1000m"` | Maximum CPU limit for the container |
| portal-frontend.resources.limits.memory | string | `"4Gi"` | Maximum memory limit for the container |
| portal-frontend.resources.requests.cpu | string | `"100m"` | Minimum CPU request for resource scheduling |
| portal-frontend.resources.requests.memory | string | `"0.5Gi"` | Minimum memory request for resource scheduling |
| portal-frontend.secrets | object | `{}` |  |
| sdmx-proxy-config-server.commonLabels."app.kubernetes.io/component" | string | `"application"` | Kubernetes label to identify the component as an application |
| sdmx-proxy-config-server.containerPorts.http | int | `8060` | HTTP port for the application |
| sdmx-proxy-config-server.enabled | bool | `false` | Indicates whether the sdmx-proxy-config-server service is enabled |
| sdmx-proxy-config-server.env.CONFIG_SERVER_FORCE_SEED | string | `"false"` | Force sdmx-proxy-config-server to overwrite stored DIAL Storage config from the bundled default on startup |
| sdmx-proxy-config-server.env.CONFIG_SERVER_SOURCE_CONFIG_PATH | string | `"environment-specific"` | Config Server Source Config Path |
| sdmx-proxy-config-server.env.CONFIG_SERVER_SOURCE_TYPE | string | `"DIAL_STORAGE"` | Config Server Source Type |
| sdmx-proxy-config-server.env.DIAL_STORAGE_BASE_URL | string | `"environment-specific"` | DIAL API URL |
| sdmx-proxy-config-server.image.pullPolicy | string | `"Always"` | Image pull policy |
| sdmx-proxy-config-server.image.registry | string | `"docker.io"` | Docker registry URL |
| sdmx-proxy-config-server.image.repository | string | `"epam/statgpt-sdmx-proxy-config-server"` | Image repository name |
| sdmx-proxy-config-server.image.tag | string | `"0.7.0"` | Image tag or version |
| sdmx-proxy-config-server.livenessProbe.enabled | bool | `true` | Enable livenessProbe |
| sdmx-proxy-config-server.livenessProbe.httpGet | object | `{"path":"/health"}` | HTTP GET request configuration for liveness probe |
| sdmx-proxy-config-server.livenessProbe.httpGet.path | string | `"/health"` | Health check endpoint path |
| sdmx-proxy-config-server.metrics.enabled | bool | `false` | Enable metrics collection |
| sdmx-proxy-config-server.metrics.serviceMonitor.enabled | bool | `false` | Enable Prometheus ServiceMonitor for metrics |
| sdmx-proxy-config-server.readinessProbe.enabled | bool | `true` | Enable readinessProbe |
| sdmx-proxy-config-server.readinessProbe.httpGet | object | `{"path":"/health"}` | HTTP GET request configuration for liveness probe |
| sdmx-proxy-config-server.readinessProbe.httpGet.path | string | `"/health"` | Health check endpoint path |
| sdmx-proxy-config-server.resources.limits.cpu | string | `"1000m"` | Maximum CPU limit for the container |
| sdmx-proxy-config-server.resources.limits.memory | string | `"2Gi"` | Maximum memory limit for the container |
| sdmx-proxy-config-server.resources.requests.cpu | string | `"500m"` | Minimum CPU request for resource scheduling |
| sdmx-proxy-config-server.resources.requests.memory | string | `"1Gi"` | Minimum memory request for resource scheduling |
| sdmx-proxy-config-server.secrets | object | `{}` |  |
| sdmx-proxy.commonLabels."app.kubernetes.io/component" | string | `"application"` | Kubernetes label to identify the component as an application |
| sdmx-proxy.containerPorts.http | int | `8050` | HTTP port for the application |
| sdmx-proxy.enabled | bool | `false` | Indicates whether the sdmx-proxy service is enabled |
| sdmx-proxy.env.SDMXPROXY_REGISTRY_CONFIG_SOURCE_CONFIGSERVER_POLLINTERVAL | string | `"PT180S"` | Poll interval for config server updates (ISO-8601 duration format) |
| sdmx-proxy.env.SDMXPROXY_REGISTRY_CONFIG_SOURCE_CONFIGSERVER_URL | string | `"environment-specific"` | API URL for sdmx-proxy-config-server |
| sdmx-proxy.env.SDMXPROXY_REGISTRY_CONFIG_SOURCE_TYPE | string | `"CONFIG_SERVER"` | SDMX Proxy Registry Type |
| sdmx-proxy.image.pullPolicy | string | `"Always"` | Image pull policy |
| sdmx-proxy.image.registry | string | `"docker.io"` | Docker registry URL |
| sdmx-proxy.image.repository | string | `"epam/statgpt-sdmx-proxy"` | Image repository name |
| sdmx-proxy.image.tag | string | `"0.7.0"` | Image tag or version |
| sdmx-proxy.ingress.annotations | object | `{"nginx.ingress.kubernetes.io/proxy-connect-timeout":"600","nginx.ingress.kubernetes.io/proxy-read-timeout":"600","nginx.ingress.kubernetes.io/proxy-send-timeout":"600"}` | NGINX annotations for proxy configuration |
| sdmx-proxy.ingress.enabled | bool | `false` | Enable Ingress resource |
| sdmx-proxy.ingress.ingressClassName | string | `"nginx"` | Specify the Ingress class name |
| sdmx-proxy.ingress.path | string | `"/"` | Path for the Ingress resource |
| sdmx-proxy.livenessProbe.enabled | bool | `true` | Enable livenessProbe |
| sdmx-proxy.livenessProbe.httpGet | object | `{"path":"/statgpt/sdmx-proxy/api/v0/health"}` | HTTP GET request configuration for liveness probe |
| sdmx-proxy.livenessProbe.httpGet.path | string | `"/statgpt/sdmx-proxy/api/v0/health"` | Health check endpoint path |
| sdmx-proxy.metrics.enabled | bool | `false` | Enable metrics collection |
| sdmx-proxy.metrics.serviceMonitor.enabled | bool | `false` | Enable Prometheus ServiceMonitor for metrics |
| sdmx-proxy.readinessProbe.enabled | bool | `true` | Enable readinessProbe |
| sdmx-proxy.readinessProbe.httpGet | object | `{"path":"/statgpt/sdmx-proxy/api/v0/health"}` | HTTP GET request configuration for liveness probe |
| sdmx-proxy.readinessProbe.httpGet.path | string | `"/statgpt/sdmx-proxy/api/v0/health"` | Health check endpoint path |
| sdmx-proxy.resources.limits.cpu | string | `"2000m"` | Maximum CPU limit for the container |
| sdmx-proxy.resources.limits.memory | string | `"4Gi"` | Maximum memory limit for the container |
| sdmx-proxy.resources.requests.cpu | string | `"1000m"` | Minimum CPU request for resource scheduling |
| sdmx-proxy.resources.requests.memory | string | `"2Gi"` | Minimum memory request for resource scheduling |
| sdmx-proxy.secrets | object | `{}` |  |

--------------------------------------------------
Generated from chart metadata using [helm-docs](https://github.com/norwoodj/helm-docs): `docker run --rm --volume "$(pwd):/helm-docs" -u $(id -u) jnorwood/helm-docs:latest`
