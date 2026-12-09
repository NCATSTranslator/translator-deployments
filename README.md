# translator-deployments

What is deployed for each Translator application at the ci, test and prod
maturity levels: a pinned chart version, image tags, and values.

Applications keep their source, their chart and their dev deployment in their
own repositories, and publish versioned charts and images. This repository
records which versions run at each maturity level and with what
configuration. Everything here is public; secrets are never written here.

## Layout

This repository holds:
  - /apps/ (deployment configurations for Translator applications)
  - /charts/ (Helm charts themselves when there isn't a more natural home for them)

```
apps/<app>/
  app.yaml                 where the app's chart and images are published
  values-ci.yaml           managed by the application's developers
  values-test.yaml         managed by ITRB
  values-prod.yaml         managed by ITRB
  README.md                README containing any additional deployment instructions ie secrets
charts/<chart>/            source of a chart that has no repository of its own
helmfile.yaml.gotmpl       deploys each app from the files above
```

Each application has one directory. 

`app.yaml` says where to pull from and where to deploy to:

```yaml
chart: oci://ghcr.io/ranking-agent/charts/gandalf
namespace: sri                             # the Kubernetes namespace of the release
images:
  - repo: ranking-agent/gandalf            # GitHub releases produce the image
    image: ghcr.io/ranking-agent/gandalf   # where it is published
    tagPath: .image.gandalf.tag            # the values key holding its tag (default .image.tag)
```

The Helm release name for the deployment follows the name of the apps directory 
by default, or can be overridden by an optional `release` field in `app.yaml`. 
Do not change a release's name once it is deployed without consulting ITRB and
completely removing the old release.

Differences across maturity levels are expressed through the values files. 
Each values file says which version runs, and how:

- it pins the chart with a top-level `chartVersion` key;
- it sets every application image tag explicitly, to a release version or a
  git SHA, never `latest`;
- it holds that maturity level's environment configuration (ingress,
  hostnames, node placement, storage, resources).

## Deploying

Deployments are run with [Helmfile](https://helmfile.readthedocs.io/), from
the root of this repository. Helmfile needs [Helm](https://helm.sh/docs/)
and, for `diff` and `apply`, the
[helm-diff](https://github.com/databus23/helm-diff) plugin; see its README to
install it. This repository currently uses Helm v4.3.2 and Helmfile 1.8.4.
Charts and images are public, so no registry login is needed.

[`helmfile.yaml.gotmpl`](helmfile.yaml.gotmpl) defines one release for each
directory under `apps/`, from that application's `app.yaml` and its values
file for the chosen maturity level.

```bash
helmfile -e ci -l app=gandalf template   # render, without touching a cluster
helmfile -e ci -l app=gandalf diff       # what a deploy would change
helmfile -e ci -l app=gandalf apply      # deploy
helmfile -e ci list                      # every application at ci
```

- `-e` is the maturity level: `ci`, `test` or `prod`. It selects the values
  file, not the cluster.
- `-l app=<app>` selects one application by its directory name. **Without
  it, a command acts on every application.**
- `apply` runs `diff` first and changes nothing when there is no difference.

Before deploying:

- **Check which cluster you are pointed at.** The commands above act on your 
  current kubeconfig context, no matter what `-e` is set to. Check it with
  `kubectl config current-context`, or name it with `--kube-context`.
- **Read the application's README**, `apps/<app>/README.md`, for anything
  that must exist before the first deploy, such as Secrets.
- **The namespace must already exist.** It is named in `app.yaml`, and
  Helmfile does not create it.

The chart's own defaults are packaged inside it, so the maturity level's
values file is the only one passed.

Rolling back is reverting the pull request and deploying again.

The same deployment with Helm alone, using [yq](https://github.com/mikefarah/yq):

```bash
APP=gandalf LEVEL=ci
RELEASE=$(yq ".release // \"$APP\"" "apps/$APP/app.yaml")
helm upgrade --install "$RELEASE" "$(yq '.chart' "apps/$APP/app.yaml")" \
  --version "$(yq '.chartVersion' "apps/$APP/values-$LEVEL.yaml")" \
  -f "apps/$APP/values-$LEVEL.yaml"
```

Add `--namespace` with the value from `app.yaml` when it has one.

## Releasing a new version

1. **The application publishes a chart and image(s).** For GANDALF, a GitHub Release publishes the
   image `ghcr.io/ranking-agent/gandalf:<version>`, and a merge to `main`
   that bumps `version` in the chart's `Chart.yaml` publishes the chart.
2. **ci.** A developer opens a pull request here that changes the image tag
   and, if the chart changed, `chartVersion` in `apps/<app>/values-ci.yaml`.
   Any changes to values corresponding to the new image or chart should be 
   included in the same PR.
3. **test, then prod.** A pull request copies the same `chartVersion`,
   image tag, and/or values forward into `values-test.yaml`, and later into
   `values-prod.yaml`. Nothing else is copied: environment configuration
   stays as it is in the target file. These pull requests need ITRB's
   approval.
4. **Deploy** the changed maturity level with the command above.

Before opening a pull request, render each values file you changed with
`helmfile -e <level> -l app=<app> template` and read the result.

## Checks on pull requests

The [Validate workflow](.github/workflows/validate.yaml) runs on every pull
request. For each application the pull request touches, at each maturity
level, it:

- checks that every image listed in `app.yaml` has an explicit tag, not
  `latest` or empty;
- renders the pinned chart with the values, which fails if the `chartVersion`
  does not exist;
- checks the rendered manifests with
  [kubeconform](https://github.com/yannh/kubeconform);
- checks that every image listed in `app.yaml` is used by the rendered
  manifests, and that the exact image and tag they use exists in the
  registry;
- posts a diff of the rendered manifests against `main` as a comment on the
  pull request, updated on every push, so a reviewer can see what the change
  does. The same diff is on the run's summary page.

A change to `helmfile.yaml.gotmpl` validates every application.

It does not check that a deployment works in a specific cluster.

## Charts kept in this repository

Most applications keep their chart in their own repository. A chart with no
repository of its own, such as a wrapper around third-party charts, lives in
`charts/<chart>/`. [`charts/jaeger-v2/`](charts/jaeger-v2/) is one.

These charts are published and pinned like any other. On a merge to `main`,
the [Charts workflow](.github/workflows/charts.yaml) publishes each chart to
`oci://ghcr.io/ncatstranslator/charts/<chart>`, once per `version` in its
`Chart.yaml`. Nothing is deployed from the `charts/` directory itself: a
chart change reaches a maturity level only when that level's values file
pins the new `chartVersion`.

So a chart change takes two pull requests: one that changes the chart and
bumps its version, and, once that is published, one that pins the new
version in `values-ci.yaml`.

## Adding an application

The [developer guide](docs/developer-guide.md) covers publishing a chart and
images, bringing values over from `translator-devops`, and adding the
application's directory here. There are two worked examples:

- [`apps/gandalf/`](apps/gandalf/): an application with its own repository,
  chart and image.
- [`apps/jaeger/`](apps/jaeger/): third-party software, with its chart in
  [`charts/jaeger-v2/`](charts/jaeger-v2/) and its secrets created outside
  this repository.

## Not in place yet

These are planned and will arrive in later pull requests:

- **Ownership rules**: `CODEOWNERS` giving ITRB the test and prod values
  files and every `app.yaml`, and branch protection on `main` with the
  Validate check required. Until then, ITRB's approval of those changes is
  by convention, and a failing check does not block a merge.
- **Promotion tooling** that opens the test and prod pull requests.
- **Automated ci updates** that open a pull request when an application
  publishes a release.
- **Deployment from ITRB's tooling.** The commands above are what that
  tooling will run; today they are run by hand.
- **Several releases of one application.** Each would get a directory,
  `apps/<app>/releases/<release>/`, whose values files hold only what
  differs from the application's shared ones. Until then, a second release
  of the same chart is a second directory under `apps/`.
- **Secrets** through a secrets manager. Today a chart reads its secrets
  from Kubernetes Secrets that are created by hand in each cluster, as
  [`apps/jaeger/README.md`](apps/jaeger/README.md) describes.
