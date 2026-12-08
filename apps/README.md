# Apps

The `app` ApplicationSet discovers `apps/<app>/overlays/dev/app.yaml`.
Each marker configures the Application for its overlay. For example,
`apps/crossplane/overlays/dev/app.yaml` generates `crossplane-dev` in the
`crossplane-system` namespace configured in its `app.yaml`.

Set `destination.server` and `destination.namespace` in each `app.yaml` to a
cluster API URL and namespace allowed by the `dev` AppProject. Use `https://kubernetes.default.svc` for the
local cluster. The optional `annotations` map and `finalizers` list are applied
to the generated Application. Quote annotation values that look like numbers
or booleans so they stay strings.

Set `helm.chartPath` in each overlay's `app.yaml` to a chart under
`chart/`. Both ApplicationSets merge values in this order:

1. `values/global.yaml` for repository-wide settings.
2. `base/values.yaml` for application defaults.
3. `values/envs/dev.yaml` for shared dev settings.
4. `overlays/dev/values.yaml` for app-specific dev overrides.

Later files override earlier files. The ApplicationSet also passes the
folder name as the Helm `app` parameter. The demo bucket name combines
`org` from the global file, the `demo` folder name, and `env` from
`values/envs/dev.yaml`.

To render the demo locally, use:

```bash
helm template demo-dev chart/infra --namespace infra-dev \
  -f values/global.yaml \
  -f apps/demo/base/values.yaml \
  -f values/envs/dev.yaml \
  -f apps/demo/overlays/dev/values.yaml \
  --set-string app=demo
```
