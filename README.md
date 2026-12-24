# argocd

Argo CD GitOps repo for the devops-training AKS clusters. It ran side by
side with Flux ([mmirceta/fluxcd](https://github.com/mmirceta/fluxcd), now
retired) until all apps moved here. Infrastructure
(AKS, Gateway, cert-manager, external-dns, Argo CD itself) lives in
[devops-training-project](https://github.com/mmirceta/devops-training-project).

Argo CD owns **nginx** (dev and prod), **apache** and **external-dns**
(dev).

## Layout (hub and spoke: ApplicationSet → app of apps per environment → apps)

One Argo CD, on aks-dev-training (the hub), deploys to both clusters.

```
bootstrap/envs.yaml     ApplicationSet: one <env>-apps per environment (read by the root app)
<env>/<app>.yaml        Argo CD Application for one app (read by <env>-apps)
<env>/<app>/            That app's manifests (read only by its Application)
```

```
root (Terraform) ─► bootstrap/ ─► envs (ApplicationSet) ─┬─► dev-apps  ─► dev/*.yaml  ─► apache, external-dns, nginx  (aks-dev-training)
                                                         └─► prod-apps ─► prod/*.yaml ─► prod-nginx                   (aks-prod-training)
```

| Folder | Status |
|---|---|
| `bootstrap/` | `envs` (ApplicationSet → `dev-apps`, `prod-apps`) |
| `dev/` | aks-dev-training: `apache`, `external-dns` (Helm chart), `nginx`; `whoami/` manifests only (no Application) |
| `prod/` | aks-prod-training: `prod-nginx` |

There are three levels, and each does one thing:

1. **root** (made by Terraform, the only Argo CD object not in this repo)
   syncs `bootstrap/` and so creates the `envs` ApplicationSet.
2. **envs** generates one app of apps per list element: `dev-apps`,
   `prod-apps`. A new environment is one more element plus its folder.
3. **`<env>-apps`** syncs the top-level files of `<env>/`, which are the
   Application objects of that environment's apps.

Every Application object lives in the `argocd` namespace on the hub, also
the prod ones, so their names must be unique across environments: prod
apps are named `prod-<app>` and set `destination.name: aks-prod-training`.
`envs` and the `<env>-apps` always target the hub (`in-cluster`), because
what they create are Application objects.

Every environment is self-contained: no shared base, an app is copied into
`prod/` when prod gets it (prod nginx has no HTTPRoute, for example). Each
level syncs only the **top-level files** of its folder (not recursive), so
the manifest folders next to them are never applied by the app of apps.

**Add an app:** create `<env>/<app>/` (plain YAML; every file in it is
applied) and `<env>/<app>.yaml` (an Application with `project: <env>`, like
`dev/apache.yaml`; or,
for a Helm chart from another repo, like `dev/external-dns.yaml`, with no
folder). **Remove an app:** delete `<env>/<app>.yaml`; `<env>-apps` prunes
the Application and its resources-finalizer deletes the app's objects.

**Deleting levels:** `envs` and the `<env>-apps` have **no**
resources-finalizer on purpose (`envs` sets `preserveResourcesOnDeletion`,
otherwise the ApplicationSet controller adds the finalizer to every
generated Application by default). Deleting `envs` (or removing an
environment from its list) deletes `<env>-apps`, but the apps under it
keep running. The apps themselves do have the finalizer, so deleting an
app's Application deletes the app.

**whoami (demo).** `dev/whoami/` has manifests but **no**
`dev/whoami.yaml`, so nothing applies it. Adding that one file (an
Application with `project: dev`, `source.path: dev/whoami`, namespace
`whoami`) makes
`dev-apps` create it; whoami.mapko.dev then comes up through the Gateway.

**History.** nginx and apache came from Flux; their manifests are copies of
what Flux applied, so Argo CD adopted the running objects without a
rollout. nginx ran from its own ApplicationSet (`nginx` + `prod-nginx`) for
a while; with `envs` it became two ordinary Applications, `dev/nginx.yaml`
and `prod/nginx.yaml`, so every app is added the same way.

Compared with Flux (as it was set up here): one Kustomization applied
`<env>/` and apps were listed in `<env>/kustomization.yaml`; here every app
is its own Application with its own sync status, history and rollback in
the UI.

## Projects (bootstrap/projects.yaml)

Every Application belongs to an AppProject that limits what it may read,
where it may deploy and what it may create:

| Project | Applications | Sources | Destinations | Cluster-scoped |
|---|---|---|---|---|
| `platform` | `dev-apps`, `prod-apps` | this repo | hub, `argocd` | none (namespaced: only `Application`) |
| `dev` | `dev/*.yaml` | this repo, external-dns Helm repo | hub, any namespace except `kube-system`, `argocd` | Namespace, ClusterRole, ClusterRoleBinding, CRD |
| `prod` | `prod/*.yaml` | this repo | `aks-prod-training`, `nginx` only | Namespace |

`platform` is separate because an Application object picks its own
project: only the app of apps may create Application objects, and `dev`
and `prod` may not create any Argo CD object. A prod app in a new
namespace needs that namespace in `prod`'s destinations first (a PR on
purpose); a new dev app usually needs nothing.

Roles: Entra group `argocd-dev-developers` is `developer` on `dev`
(everything) and `viewer` on `prod` (read-only). The SSO roles from
Terraform still apply: `argocd-dev-admins` is admin everywhere,
`argocd-dev-readonly` reads everything.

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
