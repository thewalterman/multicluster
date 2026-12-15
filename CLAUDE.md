# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A GitOps multi-cluster Kubernetes setup using [Flux CD](https://fluxcd.io/) and [Cluster API](https://cluster-api.sigs.k8s.io/). A hub cluster creates and manages two remote clusters (staging and production) from this single Git repository. Locally, the hub is a [k3d](https://k3d.io/) instance; the spokes are k3s clusters provisioned by Cluster API with the Docker infrastructure provider (CAPD).

## Commands

Tools are managed via [mise](https://mise.jdx.dev/). Install them with:

```bash
mise trust && mise install
```

| Command | Description |
|---|---|
| `mise fleet-up` | Generate TLS certificates via mkcert, create the k3d hub cluster (`k3d/hub.yaml`, `kind` network, Docker socket mounted), install flux-operator, bootstrap Flux, then run `fleet-lb` |
| `mise fleet-lb` | Wait for the spokes' `apps` Kustomizations, generate `k3d/upstreams.conf` from the CAPD node containers, (re)start the nginx load balancer |
| `mise fleet-kubeconfig` | Write spoke kubeconfigs to `k3d/kubeconfigs/<cluster>.kubeconfig` (from the CAPI `<cluster>-kubeconfig` secret via `clusterctl`, server rewritten to the `<cluster>-lb` port published on 127.0.0.1) |
| `mise fleet-down` | Stop Flux, delete the Cluster API clusters, delete the hub, remove TLS certs (`--ca` also removes mkcert CA from system trust store) |

**Managed tools** (pinned versions in `mise.toml`): `clusterctl 1.14`, `helm 3`, `k3d latest`, `kubectl 1.35`, `mkcert latest`

**Environment setup**: `fleet-up` needs `GITHUB_USER` and `GITHUB_TOKEN`, both set in `mise.toml` `[env]` (override in `mise.local.toml`). `GITHUB_TOKEN` is age-encrypted (mise experimental `age` env values); mise decrypts it with the identity in `~/.config/mise/age.txt` or the `age.key_file` setting. Re-encrypt with `mise set --age-encrypt --age-key-file ~/.config/mise/age.txt --prompt GITHUB_TOKEN`. Never print the decrypted value. If the token is unset, `fleet-up` prompts for it (input is hidden).

**Prerequisites:** Docker must be running (nginx load balancer runs via docker-compose in `k3d/`).

**Useful kubectl commands during development:**
```bash
# Check Flux reconciliation status on hub
kubectl --context k3d-hub get kustomizations -A
kubectl --context k3d-hub get helmreleases -A

# Force reconciliation
kubectl --context k3d-hub -n flux-system annotate gitrepository flux-system reconcile.fluxcd.io/requestedAt="$(date +%s)" --overwrite

# Check Cluster API status
kubectl --context k3d-hub get clusters.cluster.x-k8s.io,machines -A
kubectl --context k3d-hub get coreproviders,bootstrapproviders,controlplaneproviders,infrastructureproviders -A

# Check resources on a remote cluster directly (run `mise fleet-kubeconfig` first)
kubectl --kubeconfig k3d/kubeconfigs/staging.kubeconfig get all -A
kubectl --kubeconfig k3d/kubeconfigs/production.kubeconfig get all -A
```

## Architecture

```
GitHub (source of truth)
  └─ Flux on hub cluster (also the Cluster API management cluster)
       ├─ hub/capi.yaml   ──► capi-operator → capi-providers → capi-clustertemplates → capi-clusterclasses
       └─ hub/spokes.yaml ──► ResourceSet `spokes` (inputs: staging, production)
                                └─ per spoke: Namespace + cluster/tenants/infrastructure/configurations/apps Kustomizations
```

Flux runs on the hub cluster. Cluster API creates each spoke from a `Cluster` in the hub's `staging` / `production` namespace and writes the `<cluster>-kubeconfig` secret (key `value`) next to it; Flux uses that secret to reconcile manifests to the spoke.

### Cluster API

- **`capi-operator`** — cert-manager and [cluster-api-operator](https://github.com/kubernetes-sigs/cluster-api-operator) HelmReleases.
- **`capi-providers`** — operator CRs: CoreProvider `cluster-api`, BootstrapProvider/ControlPlaneProvider `k3s` (not in the operator's built-in list, so they need `fetchConfig.url`), InfrastructureProvider `docker`. `ClusterTopology` is still an alpha feature gate in CAPI 1.14 and is enabled on core and docker. `healthCheckExprs` wait for each provider's `Ready` condition (kstatus alone treats them as ready immediately). There is deliberately no `failed` expression: the operator sets `PreflightCheckPassed=False` on non-core providers while waiting for the core provider, which would fail the Kustomization early.
- **`capi-clustertemplates`** — the `cluster-classes` namespace and the templates referenced by the ClusterClass.
- **`capi-clusterclasses`** — the `k3s-docker` ClusterClass. It must be a separate Kustomization applied after the templates: kustomize-controller applies `*Class` kinds in their own stage and waits for them to be healthy before applying the other objects, so a ClusterClass in the same Kustomization as its templates deadlocks. Spoke Clusters reference it via `topology.classRef.namespace`. Cluster and ClusterClass use the `cluster.x-k8s.io/v1beta2` API (v1beta1 is deprecated since CAPI 1.11 and unserved from 1.16; `healthCheckExprs` are evaluated against v1beta2 status).

The spokes ResourceSet `dependsOn` `capi-clusterclasses`.

Flux is bootstrapped via [flux-operator](https://fluxoperator.dev/): `fleet-up` installs the operator with Helm and applies `hub/flux-instance.yaml` (a `FluxInstance` CR).

### Deployment stages (ordered by dependency)

Each cluster gets five stages with the following dependency chain:

0. **Cluster** — Cluster API `Cluster` from `deploy/cluster` (name via `postBuild.substitute`), applied on the hub. A `healthCheckExprs` waits for the Cluster's `Available` condition.
1. **Tenants** — Namespace, ServiceAccount (`flux-cluster-admin`), and ClusterRoleBinding. This identity is used by Flux to apply all subsequent manifests on the remote cluster.
2. **Infrastructure** — Envoy Gateway installed via HelmRelease referencing an OCIRepository (`oci://docker.io/envoyproxy/gateway-helm`). Depends on tenants.
3. **Configurations** — GatewayClass, Gateway, and HTTPRoute for HTTP routing (`*.multicluster.localhost`). Depends on infrastructure.
4. **Apps** — Homepage dashboard HelmRelease. Depends on infrastructure (not configurations — stages 3 and 4 run in parallel).

### Directory layout

- **`hub/`** — Manifests reconciled on the hub: `capi.yaml` (Cluster API Kustomizations), `spokes.yaml` (ResourceSet generating per-spoke Kustomizations pointing to `clusters/<name>` with remote kubeconfig references), `resourceset.yaml` (flux-operator self-management), and `flux-instance.yaml`, the `FluxInstance` CR applied during bootstrap.
- **`capi/`** — Cluster API on the hub: operator, providers, ClusterClass.
- **`clusters/{staging,production}/`** — Per-cluster Kustomize overlays. Each subdirectory references a base in `deploy/` and adds environment-specific patches (e.g., hostname, kubeConfig secret reference, serviceAccountName).
- **`deploy/`** — Shared base definitions (DRY). Patches in `clusters/` overlay these to customize per environment.
- **`k3d/`** — Local infrastructure only (hub k3d config, nginx docker-compose + config). Excluded from Flux sync via `.sourceignore`, along with `*.md`, `*.toml`, `.env*`, `.claude/`, and `*.kubeconfig`.

### How remote cluster deployment works

There are two distinct patterns for targeting remote clusters, depending on the resource type:

- **`tenants` and `configurations`** — The Flux Kustomization itself carries `spec.kubeConfig.secretRef`, so Flux applies the raw manifests directly to the remote cluster's API server.
- **`infrastructure` and `apps`** — These contain HelmReleases. The Kustomization runs on the hub, but each HelmRelease is patched (via `spec.patches` in the `hub/spokes.yaml` ResourceSet) to inject `spec.kubeConfig` and `spec.serviceAccountName`. This is required because the Helm controller must connect directly to the remote cluster to perform Helm operations.

`tenants` and `configurations` set `deletionPolicy: Orphan`, so removing a spoke does not block on pruning a cluster that is being deleted.

The `tenants` stage also uses `postBuild.substitute` to inject `CLUSTER_NAME` into tenant manifests (used for the Flux namespace name on the remote cluster), allowing the same base to be reused across environments.

### Local networking

The hub and all CAPD containers share the `kind` Docker network; the kubeconfig secrets point at each spoke's `<cluster>-lb` container IP, reachable from the hub.

The nginx load balancer (started by `fleet-lb`, attached to the `kind` network) terminates TLS and routes:
- `https://staging.multicluster.localhost:8443` → staging node containers, port 80 (Envoy Gateway via k3s servicelb)
- `https://production.multicluster.localhost:8443` → production node containers, port 80

Node container names are generated by CAPD, so `fleet-lb` writes them into `k3d/upstreams.conf` (gitignored); rerun it if nodes are replaced.

nginx publishes host ports 8080 (HTTP, redirects to HTTPS on 8443) and 8443 (HTTPS); unprivileged ports so it works with rootless Docker. TLS certificates are generated locally by mkcert (`*.multicluster.localhost`) and stored in `k3d/certs/` (gitignored). `.localhost` resolves to `127.0.0.1` on most systems — no `/etc/hosts` changes needed.
