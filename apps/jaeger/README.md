# Jaeger

[Jaeger v2](https://www.jaegertracing.io/) with a single-node OpenSearch
backend: where Translator applications send their traces. Its chart is in
this repository at [`charts/jaeger-v2/`](../../charts/jaeger-v2/), and that
chart's README covers the chart itself.

## Secrets

The chart reads two Kubernetes Secrets by name. Create both in the `sri`
namespace once per cluster, before the first deploy.

**OpenSearch credentials.** The password for OpenSearch's `admin` user, used
by OpenSearch, Jaeger and the index cleaner. Nobody needs to know it. The
`-Aa1` suffix meets OpenSearch's password strength rules. OpenSearch only
reads it on first start, so do not change or delete the Secret afterwards.

```bash
kubectl create secret generic jaeger-opensearch-credentials -n sri \
  --from-literal=password="$(openssl rand -base64 24)-Aa1"
```

**Jaeger UI login.** A username and password of your choice, shared with the
people who use the UI.

```bash
htpasswd -nbB <username> '<password>' > htpasswd
kubectl create secret generic jaeger-ui-auth -n sri --from-file=htpasswd
rm htpasswd
```

To change the login later, delete the Secret and create it again. It takes
effect within a minute or two, without a restart.

## Values & Configuration

- **`vm.max_map_count`.** OpenSearch wants at least 262144 on the nodes, and
  the chart cannot raise it. A lower value only logs a warning at startup,
  but OpenSearch can later fail with "Map failed" errors as indices grow. If
  that happens, have the value raised on the nodes, or uncomment the
  `node.store.allow_mmap: false` block at the bottom of the values file.

## Checking a deployment

Jaeger may restart a few times on the first install while OpenSearch starts.

```bash
# All pods should be Running
kubectl get pods -n sri | grep jaeger

# OpenSearch health
kubectl exec -n sri jaeger-opensearch-master-0 -- \
  sh -c 'curl -sk -u "admin:$OPENSEARCH_INITIAL_ADMIN_PASSWORD" "https://localhost:9200/_cat/health?v"'

# Run the index cleaner once; it should complete without errors
kubectl create job --from=cronjob/jaeger-es-index-cleaner cleaner-test -n sri
kubectl wait --for=condition=complete job/cleaner-test -n sri --timeout=2m
kubectl logs job/cleaner-test -n sri
kubectl delete job cleaner-test -n sri
```

Then open the Jaeger UI at the maturity level's host and log in with the
`jaeger-ui-auth` credentials.
