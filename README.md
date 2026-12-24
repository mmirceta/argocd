# argocd

Argo CD GitOps repo for the devops-training AKS clusters. It ran side by
side with Flux ([mmirceta/fluxcd](https://github.com/mmirceta/fluxcd), now
retired) until all apps moved here. Infrastructure
(AKS, Gateway, cert-manager, external-dns, Argo CD itself) lives in
[devops-training-project](https://github.com/mmirceta/devops-training-project).

Argo CD owns **nginx** (dev and prod), **apache** and **external-dns**
(dev). nginx and apache came from Flux: their manifests here are copies of
what Flux applied, so Argo CD adopted the running objects without a
rollout.

## Layout (hub and spoke: app of apps per environment + ApplicationSets)

One Argo CD, on aks-dev-training (the hub), deploys to both clusters.

```
bootstrap/<env>.yaml    App of apps for one environment (read by the root app)
bootstrap/<app>-appset.yaml  ApplicationSet for an app on several clusters (read by the root app)
<env>/<app>.yaml        Argo CD Application for one app (read by <env>-apps)
<env>/<app>/            That app's manifests (read only by its Application)
examples/               Examples only, read by nothing
```

```
root (Terraform) ─► bootstrap/ ─┬─► dev-apps  ─► dev/*.yaml  ─► external-dns, apache (aks-dev-training)
                                ├─► prod-apps ─► prod/*.yaml ─► (none yet)           (aks-prod-training)
                                └─► nginx (ApplicationSet) ─┬─► nginx       ─► dev/nginx/   (aks-dev-training)
                                                            └─► prod-nginx  ─► prod/nginx/  (aks-prod-training)
```

| Folder | Status |
|---|---|
| `bootstrap/` | `dev-apps`, `prod-apps` (app of apps), `nginx` (ApplicationSet) |
| `dev/` | aks-dev-training: `external-dns`, `apache` (app of apps), `nginx/` manifests (ApplicationSet), `whoami` (standalone) |
| `prod/` | aks-prod-training: `prod/nginx/` manifests (ApplicationSet) |

Every Application object lives in the `argocd` namespace on the hub, also
the prod ones, so their names must be unique across environments: prod
apps are named `prod-<app>` and set `destination.name: aks-prod-training`.
The `<env>-apps` Applications themselves always target the hub
(`in-cluster`), because what they create are Application objects.

Every environment is self-contained: no shared base, an app is copied into
`prod/` when prod gets it. Each level syncs only the **top-level files** of
its folder (not recursive), so the manifest folders next to them are never
applied by the app of apps.

Add an app: create `<env>/<app>/` (plain YAML; every file in it is applied)
and `<env>/<app>.yaml` (an Application like `dev/external-dns.yaml`, with
`source.path: <env>/<app>` instead of a chart). Remove an app: delete
`<env>/<app>.yaml`; `<env>-apps` prunes the Application and its finalizer
deletes the app's objects.

**ApplicationSet: nginx.** Where an app runs on both clusters, one
`bootstrap/<app>-appset.yaml` replaces the per-environment
`<env>/<app>.yaml` files: a list generator has one element per cluster
(Application name, env folder, cluster) and the template is the
Application. `bootstrap/nginx-appset.yaml` generates `nginx` (dev) and
`prod-nginx` (prod) from `dev/nginx/` and `prod/nginx/`; the manifests
stay per environment. Add nginx to another cluster: add an element.
Difference from app of apps: removing an element (or deleting the
ApplicationSet) deletes the Application but **keeps** nginx running
(`preserveResourcesOnDeletion`); to remove nginx from a cluster, delete its
Application in the UI with cascade. The generated Applications are
read-only in practice: edits in the UI are reverted by the ApplicationSet
controller, change the template instead.

**Standalone example: whoami.** `dev/whoami/` has manifests but there is
**no** `dev/whoami.yaml`, so the root app doesn't know about it. Its
Application was created by hand in the UI (repo this one, path
`dev/whoami`, namespace `whoami`). Difference from nginx: the Application
itself lives only in the cluster, not in git. Nobody recreates it if it is
deleted or Argo CD is reinstalled, and changing its settings (sync policy,
path) is a UI click, not a PR. Delete it in the UI with "Foreground" or
"Background" cascade to also remove its objects.

Compared with Flux (as it was set up here): one Kustomization applied `<env>/` and apps were
listed in `<env>/kustomization.yaml`; here every app is its own Application
with its own sync status, history and rollback in the UI.

**Example: ApplicationSet that generates app of apps.**
`examples/envs-appset.yaml` (not applied, nothing reads `examples/`) shows
that one ApplicationSet could replace `bootstrap/dev.yaml` and
`bootstrap/prod.yaml`, generating `dev-apps` and `prod-apps` from a list of
environments. Its destination is always the hub (it creates Application
objects) and it has no resources-finalizer, so deleting it would not
cascade through whole environments. Moving to it needs the same
prune-off migration as nginx (argocd#10 → #12).

## Clusters

| Cluster | Role | Registered by |
|---|---|---|
| aks-dev-training | hub, runs Argo CD, https://argo.mapko.dev | built in (`in-cluster`) |
| aks-prod-training | spoke | Terraform: ServiceAccount `argocd-manager` on prod + cluster Secret in `argocd` on dev |

Initial admin password (dev AKS API is private, so run it via AKS):

```bash
az aks command invoke -g rg-devops-training-dev -n aks-dev-training \
  --command "kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d"
```
