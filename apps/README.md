# Apps

The `lab` ApplicationSet discovers `apps/<app>/overlays/dev/app.yaml`.
Each marker enables the Kustomize overlay in its directory. For example,
`apps/crossplane/overlays/dev/app.yaml` generates `crossplane-dev` in the
`crossplane-system` namespace configured in its `app.yaml`.

Set `destination.server` and `destination.namespace` in each `app.yaml` to a
cluster API URL and namespace allowed by the `lab` AppProject. Use `https://kubernetes.default.svc` for the
local cluster. The optional `annotations` map and `finalizers` list are applied
to the generated Application. Quote annotation values that look like numbers
or booleans so they stay strings.

Set `helm.chartPath` in each overlay's `app.yaml` to a chart under
`chart/`. Both ApplicationSets merge values in this order:

1. `values/global.yaml` for repository-wide settings.
2. `base/values.yaml` for application defaults.
3. `overlays/dev/values.yaml` for environment overrides.

Later files override earlier files. The demo bucket name is assembled from
`org` in the global file, `app` in the base file, and `environment` in the
dev file.

To render the demo locally, use:

```bash
helm template demo-dev chart/infra --namespace infra-dev \
  -f values/global.yaml \
  -f apps/demo/base/values.yaml \
  -f apps/demo/overlays/dev/values.yaml
```
