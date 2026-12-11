# Name Resolution

NameRes looks up biomedical entities by name or synonym (`/lookup`,
`/bulk-lookup`, `/synonyms`) in an Elasticsearch index.

Source and chart: [biothings/NameResolutionAPI](https://github.com/biothings/NameResolutionAPI).

## Secrets

None.

## Values & Configuration

- **Elasticsearch and OpenTelemetry settings come from the image.** The
  service reads them from the `config.json` built into the image, not from
  environment variables. `containers.es_host` and `containers.OPENTELEMETRY_*`
  are therefore ignored by the service: changing the Elasticsearch host or
  the Jaeger endpoint needs a new image. The `ncats.labels` connection labels
  (`appconn1host`, `appconn1port`) describe that connection and are not read
  by it.
- **Each level sets the ALB security group and tags.** The chart does not
  set `alb.ingress.kubernetes.io/security-groups` or
  `alb.ingress.kubernetes.io/tags`; add them under `ingress.annotations`.
- **`ingress.host` is required when `ingress.enabled` is true.** A rule
  without a host would match every host on the ALB, so the chart refuses to
  render without it.
