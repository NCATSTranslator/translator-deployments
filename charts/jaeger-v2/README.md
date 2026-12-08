# jaeger-v2

Helm chart for [Jaeger v2](https://www.jaegertracing.io/) (all-in-one) with a
single-node [OpenSearch](https://opensearch.org/) backend. It wraps the
upstream Jaeger and OpenSearch charts and adds an ALB ingress, a login for
the UI, and a NetworkPolicy around OpenSearch.

- **Published at** `oci://ghcr.io/ncatstranslator/charts/jaeger-v2`
- **Versions**: Jaeger chart `4.16.1` (Jaeger `2.22.0`), OpenSearch chart `3.9.0` (OpenSearch `3.9.0`)
- **Trace ingestion**: OTLP gRPC on port 4317, OTLP HTTP on port 4318

How it is deployed at ci, test and prod, and the secrets it needs, are in
[`apps/jaeger/`](../../apps/jaeger/).

## Files

| File | Purpose |
|---|---|
| `Chart.yaml`, `Chart.lock` | Pinned upstream chart versions |
| `values.yaml` | Defaults shared by every deployment |
| `templates/itrb-ingress.yaml` | ALB ingress for the NCATS environments |
| `templates/opensearch-networkpolicy.yaml` | Lets only the Jaeger pod and the index cleaner reach OpenSearch |
| `templates/ui-auth-proxy-configmap.yaml` | nginx config for the sidecar that puts the UI behind a login |

The upstream charts are not committed. They are fetched from the versions in
`Chart.lock` when the chart is published, and are included in the published
package, so a deployment does not fetch them.

## What a deployment must provide

- **A release named `jaeger`.** Other applications reach it by the Service
  names `jaeger` and `jaeger-otel-collector`.
- **Two Secrets in the release's namespace**, created before the first
  install: `jaeger-opensearch-credentials` (key `password`) and, when the UI
  login is enabled, `jaeger-ui-auth` (key `htpasswd`). See
  [`apps/jaeger/README.md`](../../apps/jaeger/README.md).
- **An ingress.** For NCATS, `itrb.ingress.enabled`, `host` and
  `annotations`. Elsewhere, the upstream chart's `jaeger.jaeger.ingress`.
- **A storage class**, if the cluster's default is not suitable:
  `opensearch.persistence.storageClass`. OpenSearch needs a 30Gi
  ReadWriteOnce volume.

## Making changes

Every change to this chart needs a new `version` in `Chart.yaml`. A published
version is never replaced, and a change merged without a version bump is not
published.

- **Change a default**: edit `values.yaml`.
- **Upgrade an upstream chart**: change its version in `Chart.yaml` and run
  `helm dependency update`. Set `appVersion` to the new Jaeger version and
  update **Versions** above. Commit `Chart.yaml` and `Chart.lock`. The Jaeger
  and OpenSearch image tags follow their charts.
- **Upgrade the UI login sidecar**: change the nginx tag in
  `jaeger.jaeger.oAuthSidecar.image`.
- **Retention**: `jaeger.esIndexCleaner.numberOfDays` (10 days). The cleaner
  runs nightly at 23:55, cluster time (usually UTC).

To render the chart locally:

```bash
helm dependency build charts/jaeger-v2    # fetches the upstream charts into charts/jaeger-v2/charts/
helm template jaeger charts/jaeger-v2 -f apps/jaeger/values-ci.yaml
```

Once the new version is published, pin it with `chartVersion` in
`apps/jaeger/values-ci.yaml`, then promote it to test and prod.

## Sending traces

- **Same namespace**: `http://jaeger:4317` (gRPC) or `http://jaeger:4318` (HTTP).
- **Other namespaces**: `http://jaeger.<namespace>:4317`. Any NetworkPolicy on the Jaeger namespace must allow it.
- **Apps still set up for v1** can keep sending to `jaeger-otel-collector` or `jaeger-otel-collector.<namespace>`. This is a transitional alias Service (`jaeger.extraObjects` in `values.yaml`); remove it once every app uses `jaeger`.

App requirements:

- **OTLP only.** The Service also lists legacy Jaeger and Zipkin ports, but nothing listens on them. Jaeger Thrift/agent clients, `opentelemetry-exporter-jaeger` and Zipkin exporters won't work.
- **Plaintext.** The receivers don't use TLS. For gRPC exporters, set `OTEL_EXPORTER_OTLP_INSECURE=true` (or `insecure=True` in python). An `http://` endpoint implies plaintext as well and is often enough.
- **Keep spans small.** gRPC export requests (a batch of spans) over 4 MiB are rejected. Don't put full request or response bodies in attributes.

## Scaling later

- **More OpenSearch nodes**: set `opensearch.singleNode: false` and `opensearch.replicas` to 3+. Raise the index `replicas` (and `shards` as needed) in `jaeger.userconfig`, and allow port 9300 between OpenSearch pods in the NetworkPolicy. OpenSearch then won't start unless the nodes' `vm.max_map_count` is at least 262144 (or `node.store.allow_mmap: false` is set; see the values files in `apps/jaeger/`).
- **Size-based index rollover** instead of daily indices: switch each index's `rotation` from `periodic` to `manual_rollover` (with `jaeger.esRollover.enabled: true`) or `auto_rollover` (an OpenSearch ISM policy). Also add `rollover: true` to the cleaner's `cmdlineParams`. Don't use the deprecated `use_aliases` / `use_ilm`; Jaeger 2.22 rejects them.
- **Higher trace volume**: split Jaeger into separate collector and query deployments, and tune `processors.batch` in `jaeger.userconfig`.
- **Archive storage**: add a second OpenSearch backend with its own `index_prefix`, and set it as `jaeger_query.storage.traces_archive`. The UI's "Archive Trace" then keeps traces past retention.
- **SSO for the UI**: replace the nginx sidecar (`jaeger.jaeger.oAuthSidecar`) with [OAuth2 Proxy](https://oauth2-proxy.github.io/oauth2-proxy/), which that setting is designed for.
