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

Put shared chart definitions and values in `apps/<app>/base/`.
Reference the base and add environment-specific patches in
`apps/<app>/overlays/dev/kustomization.yaml`. Keep `app.yaml` out of
the Kustomize resources list because the ApplicationSet reads it separately.

To render an overlay locally, use:

```bash
kubectl kustomize apps/crossplane/overlays/dev --enable-helm
```
