# GANDALF

A TRAPI server for fast path finding in large biomedical knowledge graphs. 
Consisting of a web server, queue workers, a Redis queue between them, 
and a loader Job that downloads the graph onto a shared volume. 

Source and chart: [ranking-agent/gandalf](https://github.com/ranking-agent/gandalf).

## Secrets

None are required. `app.gandalf.slack_webhook_url` is a secret, and the
chart cannot yet read it from a Kubernetes Secret, so leave it unset. GANDALF
then posts no Slack alerts; events still show on `/status`.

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
