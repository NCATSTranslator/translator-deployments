# Guidance for agents

This repository records what is deployed for each Translator application at
the ci, test and prod maturity levels. It holds configuration, and the
charts of the few applications that have no repository of their own. 
Read [README.md](README.md) first for the layout and the release flow. 
Parts of the intended design are not built yet; the README's "Not in place yet" 
section lists them.

## What is here

```
helmfile.yaml.gotmpl           one release per apps/ directory; reads the files below
apps/<app>/app.yaml            the app's chart, release name, namespace and images
apps/<app>/values-<level>.yaml chartVersion, image tags and environment config
apps/<app>/README.md           additional deployment instructions for that app
charts/<chart>/                source of a chart with no repository of its own
.github/workflows/charts.yaml  lints and publishes the charts in charts/
.github/workflows/validate.yaml renders and checks changed apps on pull requests
```

Read `apps/<app>/README.md` before editing that app's values. It lists
constraints the chart does not enforce and anything, such as secrets, that
must be set up outside this repository.

## Rules

- **Never write a secret here.** The repository is public. That includes
  webhook URLs, tokens, passwords and private keys. If a source you are
  copying from contains one, leave it out and say so. Values reference
  secrets by name only.
- **Image tags are explicit and immutable**: a release version or a git SHA.
  Never `latest`, never a moving tag such as `2.3`, never a placeholder.
- **Every values file has a top-level `chartVersion`** naming a published
  chart version. Confirm the version exists before pinning it.
- **`values-test.yaml` and `values-prod.yaml` belong to ITRB.** Change them
  only when asked to, and only by copying forward from the level below (ci
  to test, test to prod): `chartVersion`, image tags, and any values that
  changed together with them. Do not copy environment configuration between
  levels: hostnames, ingress annotations, security groups and maturity
  labels differ on purpose.
- **Do not change a deployed level's environment configuration** (ingress,
  node affinity, tolerations, storage class, resources) unless that is the
  task. These values came from ITRB's running deployments.
- **One branch.** Maturity levels are files, not branches. All changes go
  through a pull request to `main`.
- **Keep an application inside its directory.** Do not add shared files that
  list applications.
- **Never change a deployed release's name.** It is `release` in `app.yaml`,
  or the directory name when that is not set. A new name is a new release.
- **Every change to a chart in `charts/` bumps `version` in its
  `Chart.yaml`.** A published version is never replaced, and a change
  without a bump is not published. Do not pin the new version in a
  values file in the same pull request: it does not exist until the chart
  change is merged and published. Do not commit `charts/*/charts/*.tgz`.
- **Do not describe planned tooling as existing.** The README's "Not in place
  yet" section is the list. Update it when something lands.

## Checking a change

Render every values file you changed and read the output before opening a
pull request. The Validate workflow renders and checks the same files on the
pull request, but it cannot tell whether the change does what was intended.
Charts are public; no login is needed.

```bash
helmfile -e ci -l app=gandalf template     # -e is ci, test or prod; app is the directory name
```

Without Helmfile, pass the chart from `app.yaml`, the `chartVersion` and the
values file to `helm template` directly.

Only ever run `template`, `list` or `build`. `diff`, `apply`, `sync` and
`destroy` act on whatever cluster the current kubeconfig points at; do not
run them unless explicitly asked to.

- A render that succeeds proves little on its own: Helm ignores unknown and
  misspelled keys. Check that the value you changed appears in the output.
- When bumping `chartVersion`, render the old and new versions with the same
  values file and diff them. Explain every difference in the pull request.
- Report what you rendered and what you could not check. Nothing here can
  verify that a deployment works in a cluster.

## Common tasks

**Release a new image to ci.** Confirm the tag exists in the registry, then
change the key named by `tagPath` in `app.yaml` in `values-ci.yaml`.

**Move to a new chart version.** Read the chart's changes in the
application's repository, update `chartVersion`, add or rename any values it
needs in the same pull request, and record the change under "Upgrading the
chart" in the app's `README.md`.

**Promote.** Copy `chartVersion`, each `tagPath` value, and any values that
were changed for that chart or image version from the lower level's file
into the higher one. Change nothing else.

**Add an application.** Follow [docs/developer-guide.md](docs/developer-guide.md).
