# Gangplank Helm Chart

This directory contains a Kubernetes Helm chart to deploy Gangplank.

## Install from the OCI registry

```sh
helm upgrade --install gangplank oci://registry.sighup.io/fury/charts/gangplank
```

Add `--version X.Y.Z` to pin a chart release.

## Release the chart

Set `version` in `deployments/helm/Chart.yaml` to the new chart version and
merge the change. From the commit to release, create and push the matching
tag, replacing `X.Y.Z` with that version:

```sh
git tag helm-chart-vX.Y.Z
git push origin helm-chart-vX.Y.Z
```

Drone lints the chart, checks the tag against `version` (independent of
`appVersion`), then packages and publishes it if that version is missing. To release
a correction, bump the chart version and push a new tag.
