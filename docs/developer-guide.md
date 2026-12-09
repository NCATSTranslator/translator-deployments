# Developer guide

How to get an application deployed from this repository, and how to release
new versions of it afterward.

In short:

1. Your application repository publishes a versioned image and a versioned Helm chart.
2. You add a directory here that says where they are published and which
   versions run at ci, test and prod, with helm values files for each.
3. From then on, a deployment request is a pull request here that changes the version(s) 
   and/or values.

If we need Helm charts for applications that don't have their own repository, 
or we don't own/manage the source repository, they can live here. They are still 
versioned, published, and utilized like the others (ex. Jaeger). For those, skip to 
the `If the chart has no repository of its own` section.

## 1. Prepare your application

### Publish your images

Your repository builds and publishes its own images.

- **Public.** The image can be pulled without credentials.
- **Immutable tags.** Each release gets a tag that never moves: a version
  such as `v2.3.1`, or a git SHA. Additional moving tags such as `latest` or
  `2.3` can exist, but they should never be used here.

For example, GANDALF publishes to the GitHub Container Registry (GHCR) when a GitHub
Release is published ([`release-docker.yml`](https://github.com/ranking-agent/gandalf/blob/main/.github/workflows/release-docker.yml)) like:

```yaml
on:
  release:
    types: [published]

permissions:
  contents: read
  packages: write

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=ref,event=tag                 # v2.3.1, the release's tag name
            type=semver,pattern={{version}}    # 2.3.1
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

Publish the release's tag name (`v2.3.1`) as one of the tags. The planned
automation workflow will look for an image tagged exactly as the release is.

### Publish your chart

The Helm chart is also published from your repository. This repository only 
pins a published version of it, so each chart version has to be published as an artifact.

- **Public**, like the images.
- **Versioned.** Every change to the chart bumps `version` in your `Chart.yaml`.
- **Immutable.** A published version is never replaced. To change the chart,
  publish a new version.

For example, GANDALF pushes its chart to GHCR as an OCI artifact on each merge to `main`
that changes the chart, and skips a version that already exists ([`helm-chart.yml`](https://github.com/ranking-agent/gandalf/blob/main/.github/workflows/helm-chart.yml)).

```yaml
env:
  CHART_DIR: deploy/helm/gandalf
  CHART_REPOSITORY: oci://ghcr.io/${{ github.repository_owner }}/charts

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: azure/setup-helm@v4
      - name: Log in to GHCR
        run: |
          echo "${{ secrets.GITHUB_TOKEN }}" |
            helm registry login ghcr.io -u "${{ github.actor }}" --password-stdin
      - name: Package and push
        run: |
          helm package "$CHART_DIR" --destination dist
          helm push dist/*.tgz "$CHART_REPOSITORY"
```

The chart is then usable at `oci://ghcr.io/<owner>/charts/<chart name>`.

```bash
helm show chart oci://ghcr.io/ranking-agent/charts/gandalf --version 0.2.0
```

### If the chart has no repository of its own

A chart that wraps third-party software, or that otherwise has no natural
home, can live in this repository under `charts/<chart name>/`.
For example, [`charts/jaeger-v2/`](../charts/jaeger-v2/), is a wrapper around the upstream
Jaeger and OpenSearch charts and images which we do not own.

- The [Charts workflow](../.github/workflows/charts.yaml) lints every chart
  on pull requests and, on a merge to `main`, publishes each one to
  `oci://ghcr.io/ncatstranslator/charts/<chart name>`. You do not need a
  publishing workflow of your own.
- The same rules apply as for any chart: changes need to bump `version` in
  `Chart.yaml`, and a published version is never replaced. A change merged
  without a version bump is not published.
- Pin upstream charts as `dependencies` in `Chart.yaml` and commit
  `Chart.lock`. Do not commit the downloaded `charts/*.tgz` files; they are
  fetched when the chart is published and included in the published package.
- A chart here is not deployed from the directory. Your application's
  `app.yaml` points at the published chart and its values files pin
  `chartVersion`, like any other application. Changing the chart and pinning
  the new version are therefore two pull requests: the chart version does not
  exist until the first one is merged.
- Give the chart a `README.md` covering what a deployment must provide and
  how to change it.

### GHCR settings to check

- **Visibility.** A new package can start out private. Set the image and the
  chart packages to public in each package's settings.
- **Actions access.** You may need to give your repository Write access under the
  package's "Manage Actions access".

### What the chart needs

- **It accepts a top-level `chartVersion` value.** The values files here use
  that key to pin the chart. Templates ignore it, but a chart with a
  `values.schema.json` must allow it.
- **Image repository and tag come from values**, preferably
  `image.repository` and `image.tag`, or `<component>.image.*` when there
  are several images.
- **No secret is a plain value.** Values files here are public. A chart
  takes a secret by the name of a Kubernetes Secret, not as a value.
- **Third-party images are pinned** to a version, in the chart's values.
- **The chart's own `values.yaml` holds the defaults.** Only one more values
  file, the maturity level's, is passed at deploy time.
- **Nothing depends on the old deployment pipeline**, such as a placeholder tag 
  that Jenkins replaced or a values file that existed only in Jenkins.

## 2. Add your application here

Add a directory under `apps/`. Its name is the Helm release name. 
Use the same name ITRB used to release the application previously.

### `app.yaml`

```yaml
# apps/gandalf/app.yaml
chart: oci://ghcr.io/ranking-agent/charts/gandalf
namespace: sri                             # the Kubernetes namespace of the release
images:
  - repo: ranking-agent/gandalf            # GitHub releases of this repository produce the image
    image: ghcr.io/ranking-agent/gandalf   # where the image is published
    tagPath: .image.gandalf.tag            # the key in the values files that holds its tag
```

- `chart` is where your chart is published.
- `release` is the Helm release name. It is optional and if left out the directory
  name will be used. If ITRB already deploys the application, use the same release name. 
  Do not change it once the application is deployed from here without consulting ITRB.
- `namespace` is the namespace the release is deployed to, at every maturity level.
- `images` lists each image your application releases. `tagPath` can be left
  out when the tag is at `.image.tag`. Do not list third-party images.

Nothing else needs registering. The repository's `helmfile.yaml.gotmpl`
picks up every directory under `apps/`. Because it reads all of them, each
application needs an `app.yaml` and all three values files.

### `values-ci.yaml`, `values-test.yaml`, `values-prod.yaml`

Each file has:

- `chartVersion`, a published version of your chart;
- an explicit tag for each of your images;
- that maturity level's configuration.

If the application is already deployed by ITRB, start from its current
values in `translator-devops/helm/<app>/`, as GANDALF did:

| translator-devops | here |
|---|---|
| `ncats-dev-values.yaml` | `values-ci.yaml` |
| `ncats-test-values.yaml` | `values-test.yaml` |
| `ncats-prod-values.yaml` | `values-prod.yaml` |

Then, in each file:

1. Add `chartVersion`.
2. Point the image repository at where you publish, in place of ITRB's
   private copy.
3. Replace the `DOCKER_IMAGE_VERSION` placeholder with an explicit tag.
4. Remove every secret. See [Secrets](#secrets).
5. Add any value your published chart needs that the old chart did not.
   Charts that were copied out of translator-devops and then changed can
   differ from the copy ITRB deploys.

Leave the rest as it is. Ingress annotations, hostnames, node affinity,
tolerations and storage classes are ITRB's environment configuration, and
they differ between levels on purpose.

### `README.md`

Add a README but keep it short. It should only hold what someone editing values 
or deploying the application should know and cannot quickly see otherwise:

- a sentence or two saying what the application is;
- **Secrets**: the Kubernetes Secrets that must exist in the cluster and how
  to create them, or "None";
- **Values & Configuration**: constraints the chart does not
  enforce or are not obvious, such as keys that must change together;
- **Upgrading the chart**: values that must be added or renamed with a chart
  version. Add this the first time it happens.

### Check it

Render each level and read the result. Helm ignores unknown and misspelled
keys, so check that the values you set appear in the output.

```bash
helmfile -e ci -l app=gandalf template
helmfile -e test -l app=gandalf template
helmfile -e prod -l app=gandalf template
```

If the application is already deployed, compare the output with what the
old chart renders from the old values. Every difference should be one you
can explain.

The Validate workflow runs the same render on your pull request, checks the
manifests with kubeconform, checks that image tags are explicit and that
each image listed in `app.yaml` exists in the registry at the tag the render
uses, and posts a diff of the rendered manifests as a comment on the pull
request.

## 3. Release a new version

1. **Publish** the image, and the chart if it changed, from your repository.
2. **Open a pull request here** that changes `values-ci.yaml`: the image
   tag, `chartVersion` if the chart changed, and any values the new version
   needs. Render it first.
3. **Promote.** Once the version is good in ci, a pull request copies the
   same `chartVersion`, image tags and accompanying values into
   `values-test.yaml`, and later into `values-prod.yaml`. Environment
   configuration in the target file is not touched. These need ITRB's
   approval.

Merging a pull request does not deploy anything. Each maturity level is
deployed afterwards with the commands under
[Deploying](../README.md#deploying) in the README, which today are run by
hand.

When a chart version needs new or renamed values, note it in your
application's `README.md` here, so whoever promotes it knows what must move
with the version.

## Secrets

Never put a secret in this repository: not in a values file, not in a
comment, not in a pull request description.

How secrets will be supplied to charts deployed from here is not settled
yet. Until it is:

- write your chart so each secret is read from a Kubernetes Secret, by name;
- say in your application's `README.md` here which Secrets must exist;
- coordinate with ITRB to set up secrets before your application is deployed.

Jaeger shows the pattern in use: its chart reads two Secrets by name, and
[`apps/jaeger/README.md`](../apps/jaeger/README.md) gives the commands that
create them in the cluster.
