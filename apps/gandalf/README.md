# GANDALF

A TRAPI server for fast path finding in large biomedical knowledge graphs.
Consisting of a web server, queue workers, a Redis queue between them,
and a loader Job that downloads the graph onto a shared volume.

Source and chart: [ranking-agent/gandalf](https://github.com/ranking-agent/gandalf).

## Secrets

Slack alerts are optional. They are on in ci, which needs a Secret named
`gandalf-slack` with the key `webhook-url` in the `sri` namespace, and off in
test and prod, which need no secrets. With Slack off GANDALF posts no alerts,
and events still show on `/status`.

The Slack webhook URL is read from a Kubernetes Secret made outside this repository 
and named in `app.gandalf.slackWebhook.existingSecret` (the key defaults to `webhook-url`).
Create the Secret in the namespace before setting the name: if the Secret or
key is missing, new API and worker pods do not start. Pods read the URL when
they start, so restart them after changing the Secret. Chart `0.2.0` cannot
read the URL from a Secret; leave `app.gandalf.slack_webhook_url` unset there.

## Values & Configuration

- **`app.gandalf.sharedData.graphDir` currently changes together with
  `app.gandalf.loader.sources`.** It must name the directory the graph
  tarball unpacks to, under `sharedData.mountPath`. If it is wrong, the pods
  fail when they open the graph. We plan on changing this for future builds so
  that this coordination is not necessary.
- **Worker autoscaling** (`app.gandalf_worker.autoscaling`) needs the KEDA
  operator in the cluster.

## Upgrading the chart

- **0.1.0 to 0.2.0:** add `app.gandalf.sharedData.graphDir`. Version `0.1.0`
  had the directory name `gandalf_mmap` in a template.
- **0.2.0 to 0.3.0:** replace the `app.gandalf.autoscaling` block with
  `app.gandalf.replicaCount`, the number of API pods. Under `0.2.0` that key
  was read but not defined, so the Deployment rendered an empty `replicas`.
  Remove the top-level `replicaCount`, which no template reads. Never set
  `app.gandalf.slack_webhook_url`: the chart now refuses to render with it.
  See "Secrets" for its replacement.
