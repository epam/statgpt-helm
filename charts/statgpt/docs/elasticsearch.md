# Elasticsearch

StatGPT uses Elasticsearch for full-text search over indicators and for the `generic-rag` text index. The applications need Elasticsearch 8.x.

The chart can still deploy that server itself. Set `elasticsearch.enabled: true` and the chart installs a Bitnami Elasticsearch subchart.

That bundled server will be removed in a future release, together with the bundled PostgreSQL (see [postgresql.md](postgresql.md)). StatGPT will then require Elasticsearch as an external dependency. New production installs should use an external server now. The bundled subchart remains supported until the release that removes it.

Two options are recommended: a managed Elasticsearch service, or the [Elastic Cloud on Kubernetes (ECK)](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s) operator running Elasticsearch in the same cluster.

## What the applications expect

`chat-backend` and `admin-backend` read:

| Variable | Purpose |
|----------|---------|
| `ELASTIC_CONNECTION_STRING` | Server URL, for example `http://host:9200` |
| `ELASTIC_INDICATORS_INDEX` | Prefix of the indicators indices |
| `ELASTIC_MATCHING_INDEX` | Prefix of the matching indices |
| `ELASTIC_AUTH_USER` / `ELASTIC_AUTH_PASSWORD` | Basic authentication. Optional when the server has security disabled |

Backend index names are the prefix plus `_<channel id>`.

`generic-rag` reads:

| Variable | Purpose |
|----------|---------|
| `ELASTICSEARCH_URL` | Server URL. Only the scheme, host, and port are used |
| `ELASTICSEARCH_INDEX_PREFIX` | Prefix added to every index `generic-rag` creates |
| `ELASTICSEARCH_USERNAME` / `ELASTICSEARCH_PASSWORD` | Basic authentication. Required when `ELASTICSEARCH_URL` is set |

Neither application has a setting for a custom CA certificate. Use plain HTTP inside the cluster, or HTTPS with a publicly trusted certificate.

The applications use ordinary text search, bulk indexing, and scrolling. They do not use vectors or other paid features, so the free Basic license is enough. Both applications use Elasticsearch client version 8, so stay on Elasticsearch 8.x and do not upgrade the server to 9.x.

With the bundled subchart, the Service name is the subchart full name. That is `<release>-elasticsearch` unless `elasticsearch.fullnameOverride` is set.

## Managed Elasticsearch

Use a managed Elasticsearch 8.x service, set `elasticsearch.enabled: false`, and point the variables above at it. See [Elastic Cloud](https://www.elastic.co/cloud).

Create a user with basic authentication, because the applications cannot use API keys. Give it full access to the indices that start with your index prefixes.

## Elastic Cloud on Kubernetes (ECK)

ECK runs Elasticsearch inside the cluster. Manifests below go in the chart's `extraDeploy` list. They are examples: replace names, sizes, and credentials before use. Do not commit real passwords.

### Prerequisites

Install these in the cluster before the StatGPT release. They are cluster-level components, not part of this chart.

| Component | Required | Notes |
|-----------|----------|-------|
| [ECK operator](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s) | Yes | Use a release that supports your Elasticsearch version. Installing it creates CRDs, which needs cluster-wide permissions. The operator must watch the StatGPT namespace. |
| A StorageClass | Yes | Used by the Elasticsearch data volume. |
| Nodes that can run Elasticsearch | Yes | Elasticsearch requires `vm.max_map_count` of at least 262144 on the node. The examples below set `node.store.allow_mmap: false` instead, which works without node changes but is slower. For production, set `vm.max_map_count` on the nodes and remove that setting. |
| At least 2Gi of memory for the Elasticsearch pod | Yes | The examples request 2Gi. |

The operator can be installed with Helm:

```bash
helm repo add elastic https://helm.elastic.co
helm install elastic-operator elastic/eck-operator -n elastic-system --create-namespace
```

Check it before installing StatGPT:

```bash
kubectl get crd elasticsearches.elasticsearch.k8s.elastic.co
kubectl -n elastic-system get pods
```

For an `Elasticsearch` resource named `my-release`, ECK creates these objects:

| Object | Name |
|--------|------|
| Service (applications connect here, port 9200) | `my-release-es-http` |
| Pod | `my-release-es-default-0` (for a node set named `default`) |
| Secret with the built-in `elastic` superuser password, key `elastic` | `my-release-es-elastic-user` |

None of them collide with the names the bundled subchart uses.

ECK always enables security. The example below creates a dedicated user that can only access StatGPT indices, and turns off TLS on the HTTP port, because the applications cannot trust a self-signed certificate. Traffic stays inside the cluster. Use a NetworkPolicy if you need to restrict who can reach the Service.

### New cluster, no data

Use this when StatGPT has no data yet. Disable the bundled subchart and let ECK create the server.

```yaml
elasticsearch:
  enabled: false

chat-backend:
  env:
    ELASTIC_CONNECTION_STRING: &esUrl "http://my-release-es-http:9200"
    ELASTIC_INDICATORS_INDEX: &esIndicatorsIndex statgpt-indicators
    ELASTIC_MATCHING_INDEX: &esMatchingIndex statgpt-matching
  secrets:
    ELASTIC_AUTH_USER: &esUser statgpt
    ELASTIC_AUTH_PASSWORD: &esPassword "change-me"

admin-backend:
  env:
    ELASTIC_CONNECTION_STRING: *esUrl
    ELASTIC_INDICATORS_INDEX: *esIndicatorsIndex
    ELASTIC_MATCHING_INDEX: *esMatchingIndex
  secrets:
    ELASTIC_AUTH_USER: *esUser
    ELASTIC_AUTH_PASSWORD: *esPassword

generic-rag:
  env:
    ELASTICSEARCH_URL: *esUrl
    ELASTICSEARCH_INDEX_PREFIX: statgpt-generic-rag
  secrets:
    ELASTICSEARCH_USERNAME: *esUser
    ELASTICSEARCH_PASSWORD: *esPassword

extraDeploy:
  - apiVersion: v1
    kind: Secret
    metadata:
      name: &esUserSecret my-release-es-statgpt-user
    type: kubernetes.io/basic-auth
    stringData:
      username: *esUser
      password: *esPassword
      roles: statgpt
  - apiVersion: v1
    kind: Secret
    metadata:
      name: &esRolesSecret my-release-es-roles
    stringData:
      roles.yml: |-
        statgpt:
          cluster: ["monitor"]
          indices:
            - names: ["statgpt-*"]
              privileges: ["all"]
  - apiVersion: elasticsearch.k8s.elastic.co/v1
    kind: Elasticsearch
    metadata:
      name: my-release
    spec:
      version: 8.19.0
      http:
        tls:
          selfSignedCertificate:
            disabled: true
      auth:
        roles:
          - secretName: *esRolesSecret
        fileRealm:
          - secretName: *esUserSecret
      nodeSets:
        - name: default
          count: 1
          config:
            node.store.allow_mmap: false
          podTemplate:
            spec:
              containers:
                - name: elasticsearch
                  resources:
                    requests:
                      cpu: 500m
                      memory: 2Gi
                    limits:
                      memory: 2Gi
          volumeClaimTemplates:
            - metadata:
                name: elasticsearch-data
              spec:
                accessModes:
                  - ReadWriteOnce
                resources:
                  requests:
                    storage: 8Gi
```

Replace `version` with the latest 8.19 patch release. The role gives access to indices whose names start with `statgpt-`, so it covers the index prefixes in this example. If you use other prefixes, change `names` to match them.

Store the password in a secret manager and reference it from values.

After install:

```bash
kubectl -n my-namespace get elasticsearch my-release
```

Wait until `HEALTH` is `green` or `yellow` and `PHASE` is `Ready`. A single-node cluster reports `yellow` when an index has replicas that cannot be placed.

### Migrate an existing bundled server

Use this when the Bitnami subchart already holds indices. The indices are copied once with [elasticdump](https://github.com/elasticsearch-dump/elasticsearch-dump), from the bundled server to the new cluster. The bundled server must stay up until the copy finishes.

Do not switch the applications to the new cluster before the copy is done, and do not create the new cluster and switch in the same Helm upgrade. The steps below are three upgrades: create the cluster, switch, then remove the bundled server. Elasticsearch and PostgreSQL migrations are independent. You can do them in any order.

**1. Create the new cluster and copy the data.** In the first upgrade, keep `elasticsearch.enabled: true`, add the three `extraDeploy` manifests from the previous section (two Secrets and the `Elasticsearch` resource) with a new password for the `statgpt` user, and stop the applications that write to Elasticsearch: set `replicaCount: 0` on `admin-backend` and `generic-rag`. If `admin-backend.autoUpdateCronJob.enabled` is `true`, set it to `false` for now. Scaling the Deployments with `kubectl` is not enough: the next Helm upgrade sets the chart replica count again. `chat-backend` only reads, so it can keep running against the bundled server.

Do not change the application hosts or credentials in this upgrade. The applications keep using the bundled server until step 2.

Wait for the new cluster:

```bash
kubectl -n my-namespace wait elasticsearch/my-release --for=jsonpath='{.status.phase}'=Ready --timeout=15m
```

Then run the copy as a one-off Job. Save the manifest below as `es-copy.yaml` and apply it with `kubectl`, not through `extraDeploy`, so that a later Helm upgrade never runs it again. The Job dumps the indices from the bundled server to a temporary volume and loads them into the new cluster as the built-in `elastic` user.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: es-copy
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      volumes:
        - name: dump
          emptyDir: {}
      containers:
        - name: copy
          image: elasticdump/elasticsearch-dump:v6.124.2
          env:
            - name: SOURCE_HOST
              value: my-release-elasticsearch:9200
            - name: SOURCE_USER
              value: elastic
            - name: SOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: my-release-elasticsearch
                  key: elasticsearch-password
            - name: TARGET_HOST
              value: my-release-es-http:9200
            - name: TARGET_USER
              value: elastic
            - name: TARGET_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: my-release-es-elastic-user
                  key: elastic
            - name: INDEX_MATCH
              value: "^(statgpt-indicators|statgpt-matching|statgpt-generic-rag)"
          volumeMounts:
            - name: dump
              mountPath: /data
          command: ["/bin/bash", "-c"]
          args:
            - |
              set -e
              TYPES='data,mapping,analyzer,alias,settings,template'
              multielasticdump \
                --direction=dump \
                --input="http://${SOURCE_USER}:${SOURCE_PASSWORD}@${SOURCE_HOST}" \
                --output=/data/es_dump \
                --match="${INDEX_MATCH}" \
                --includeType="${TYPES}" \
                --limit=1000
              multielasticdump \
                --direction=load \
                --input=/data/es_dump \
                --output="http://${TARGET_USER}:${TARGET_PASSWORD}@${TARGET_HOST}" \
                --includeType="${TYPES}" \
                --limit=1000 \
                --parallel=4
              echo "Copy complete."
```

Adjust before applying:

- `INDEX_MATCH` is a regular expression for index names. Use your own index prefixes, and leave out system indices, whose names start with a dot.
- The bundled subchart stores the `elastic` password in the Secret `<release>-elasticsearch`, key `elasticsearch-password`. If you set the password with `elasticsearch.security.elasticPassword` or `elasticsearch.security.existingSecret`, use that value. If the bundled server has security disabled, remove the user and password from the source URL.
- If the bundled server uses HTTPS, change the source URL to `https` and add the environment variable `NODE_TLS_REJECT_UNAUTHORIZED=0` for this Job, because its certificate is self-signed.
- Passwords are placed in a URL. If a password contains characters such as `@ : / ? #`, URL-encode it or choose another one.

Apply the Job and wait for it to finish:

```bash
kubectl -n my-namespace apply -f es-copy.yaml
kubectl -n my-namespace logs -f job/es-copy
```

The log ends with `Copy complete.` Then compare the indices on both servers:

```bash
PASSWORD=$(kubectl -n my-namespace get secret my-release-es-elastic-user -o go-template='{{.data.elastic | base64decode}}')
kubectl -n my-namespace exec my-release-es-default-0 -- curl -s -u "elastic:$PASSWORD" "localhost:9200/_cat/indices?v&h=index,docs.count"
kubectl -n my-namespace exec my-release-elasticsearch-master-0 -- curl -s "localhost:9200/_cat/indices?v&h=index,docs.count"
```

The first command lists the new cluster, the second one the bundled server. If the bundled server has security enabled, add `-u elastic:<password>` to the second command. The index names and document counts should match. Delete the Job when you are done:

```bash
kubectl -n my-namespace delete job es-copy
```

**2. Switch the applications.** In the next upgrade, point the variables at the new cluster, and remove `replicaCount: 0` so that the chart default (1) applies again. Re-enable `autoUpdateCronJob` if you disabled it.

- `ELASTIC_CONNECTION_STRING` and `ELASTICSEARCH_URL`: `http://my-release-es-http:9200`
- `ELASTIC_AUTH_USER` / `ELASTIC_AUTH_PASSWORD` and `ELASTICSEARCH_USERNAME` / `ELASTICSEARCH_PASSWORD`: the user from the example above

The application settings are the same as in the example in the previous section. Writers stay stopped until this upgrade rolls them out against the new host.

**3. Remove the bundled server.** When the applications have been running on the new cluster long enough to trust it, set `elasticsearch.enabled: false` in a later upgrade. That removes the bundled server, its Services, and its Secret. Helm does not delete the bundled volume. Keep that volume until you no longer need to roll back.

The new cluster can run a newer 8.x version than the bundled server (8.14.3 by default). The copy is logical, not a binary upgrade.

### Backups

Plan for backups of anything you cannot easily recreate. Two approaches work:

- [Elasticsearch snapshots](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore) to object storage. This is the native way. Repository credentials are configured on the `Elasticsearch` resource, as described in the ECK documentation.
- A scheduled logical dump with the same `multielasticdump` command and index selection as the copy Job above, uploaded to storage of your choice. Restore it with `--direction=load`.

Test a restore before you rely on a backup.
