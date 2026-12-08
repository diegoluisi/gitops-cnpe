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

For Helm-backed applications, set `helm.chartPath` in the overlay's
`app.yaml` to a chart under `chart/`. Argo CD loads `base/values.yaml`
first and `overlays/dev/values.yaml` second. Helm applies environment
overrides last. The network and storage apps under `infra/` use the shared
`chart/infra` chart to enable their respective resources.

To render the network stack locally:

```bash
helm template infra-network-dev chart/infra --namespace infra-dev \
  -f infra/network/base/values.yaml \
  -f infra/network/overlays/dev/values.yaml
```

Apps without `helm.chartPath` deploy the Kustomize overlay in the same directory
as their `app.yaml`. The ApplicationSet reads `app.yaml` separately.
