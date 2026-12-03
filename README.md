# JupyterHub on local minikube

Local deployment of the JupyterHub app from
[`ska-src-aussrc-services-cd/apps/jupyterhub`](https://gitlab.com/ska-telescope/src/deployments/aussrc/ska-src-aussrc-services-cd)
adapted for a single-node minikube cluster on macOS (Docker driver, Cilium CNI,
ingress-nginx).

The production app is deployed with ArgoCD (`application.yaml`), pointing at
the SKA IAM OAuth provider and OCI block storage on OKE. None of that exists on
minikube, so locally we install the same pinned Helm chart directly with a
values overlay that swaps in:

| Production (OCI/OKE)            | Local (minikube)                              |
|---------------------------------|-----------------------------------------------|
| SKA IAM OAuth (`generic-oauth`) | `dummy` authenticator (any user/password)     |
| `oci-bv` / `oci-bv-retain` PVCs | `standard` hostpath StorageClass               |
| Ingress `jupyterhub.aussrc.org` + TLS | Ingress on `localhost` / `jupyterhub.local`, no TLS |
| ArgoCD Application              | Plain `helm upgrade --install`               |
| Chart NetworkPolicies           | Disabled (broken under Cilium, see below)     |

## Files

| File                 | Purpose                                                              |
|----------------------|----------------------------------------------------------------------|
| `namespace.yaml`     | `jhub` namespace                                                     |
| `values-minikube.yaml` | Helm values overlay for the `jupyterhub` chart 4.4.4                |

## Prerequisites

- minikube running, with the ingress-nginx addon (or any `nginx` IngressClass):

  ```bash
  minikube status
  kubectl get ingressclass        # must list one with CONTROLLER k8s.io/ingress-nginx
  kubectl -n ingress-nginx get svc ingress-nginx-controller
  ```

- `minikube tunnel` running in a separate terminal (not strictly required,
  see [Access](#access) — we use `minikube service` instead because MetalLB
  grabs the LoadBalancer IPs with unreachable 192.168.58.x addresses on the
  Docker driver).
- Helm 3 (`helm version`).

## Deploy

JupyterHub is deployed with Argo CD (the same instance that manages the
oci-observability stack in the `argocd` namespace).

### Option A — Argo CD (preferred)

```bash
# once per cluster: register the Application
kubectl -n argocd apply -f application.yaml
```

Argo CD pulls the `jupyterhub` chart (4.4.4) from the upstream Helm repository
and the values overlay from this repo's `main` branch. Sync is automated with
prune + self-heal: push a change to `values-minikube.yaml` and it deploys
within ~3 minutes.

### Option B — plain Helm (no Argo CD)

```bash
# 1. namespace
kubectl apply -f namespace.yaml

# 2. chart repo (once)
helm repo add jupyterhub https://hub.jupyter.org/helm-chart/
helm repo update

# 3. install / upgrade — same chart version as the Argo CD app pins (4.4.4)
helm -n jhub upgrade --install jhub jupyterhub/jupyterhub \
  --version 4.4.4 \
  -f values-minikube.yaml \
  --timeout 15m
```

Note: if the Argo CD Application is active, do not run `helm upgrade` — Argo CD
will revert the change on the next sync. Use Option A for day-2 changes.

Watch the rollout:

```bash
kubectl -n jhub get pods -w
# expect: hub, proxy, 2x user-scheduler, continuous-image-puller all Running
```

## Access

The chart creates an Ingress (`ingressClassName: nginx`, hosts `localhost`
and `jupyterhub.local`). On the Docker driver on macOS the ingress controller
is a NodePort service and `minikube ip` (192.168.58.x) is not routable from the
host, so expose it on 127.0.0.1 with `minikube service` (keep this running in
its own terminal):

```bash
minikube service -n ingress-nginx ingress-nginx-controller --url
# prints e.g.:
#   http://127.0.0.1:51688     <- HTTP
#   http://127.0.0.1:51689     <- HTTPS (ignore, no TLS configured)
```

Then open `http://127.0.0.1:51688/` — use **http://localhost:51688/** in the
browser address bar so the `Host: localhost` header matches the Ingress rule.
The port is dynamic; re-run the command to get the current one.

Alternative without ingress:

```bash
kubectl -n jhub port-forward svc/proxy-public 8000:80
# then open http://localhost:8000/
```

### Log in

- Any username works, e.g. `admin` (admin user) or any other name (regular user).
- Any password.
- Pick an image and a resource profile (Micro/Small) on the spawn form; the
  notebook opens at `/lab`.

## Verify

```bash
# hub is healthy
curl -H "Host: localhost" http://127.0.0.1:51688/hub/api
# {"version": "5.5.4"}

# after logging in and spawning, the user server runs:
kubectl -n jhub get pods -l component=singleuser-server
kubectl -n jhub get pvc   # hub-db-dir, claim-<user>
```

## Known issue: Cilium vs. chart NetworkPolicies

With Cilium as CNI, the NetworkPolicies shipped by the chart (enabled by
default) block the hub pod's calls to the Kubernetes API. Symptom in
`kubectl -n jhub logs deploy/hub`:

```
Attempting to create pvc claim-<user>, with timeout 3
...
TimeoutError: Could not create PVC claim-<user>
2 consecutive spawns failed. Hub will exit if failure count reaches 5
```

The `jhub` ServiceAccount does have RBAC permission, and creating the PVC
manually works — it is the egress policy that breaks under Cilium. Fix (already
in `values-minikube.yaml`):

```yaml
hub:
  networkPolicy:
    enabled: false
proxy:
  chp:
    networkPolicy: { enabled: false }
  traefik:
    networkPolicy: { enabled: false }
singleuser:
  networkPolicy:
    enabled: false
```

Note the nesting: `proxy` has **no** `networkPolicy` key itself (only
`proxy.chp` and `proxy.traefik` do) — putting it under `proxy` fails the chart
schema check with `additional properties 'networkPolicy' not allowed`.

If you ever hit this on an already-running release, you can confirm the cause
by deleting the policies and retrying the spawn:

```bash
kubectl -n jhub delete netpol hub proxy singleuser
```

## Day-2 operations

With Argo CD active, all changes go through git:

```bash
# change values, then:
git commit -am "tweak singleuser memory" && git push

# watch Argo CD pick it up (or force it):
argocd app sync jupyterhub
```

Plain-Helm equivalents (only if Argo CD is not managing the app):

```bash
# change values, re-apply
helm -n jhub upgrade --install jhub jupyterhub/jupyterhub \
  --version 4.4.4 -f values-minikube.yaml

# stop a user's notebook server
kubectl -n jhub delete pod jupyter-<user>
# (or from the hub UI: File -> Hub Control Panel -> Stop My Server)

# remove everything
helm -n jhub uninstall jhub
kubectl delete namespace jhub
```

To remove via Argo CD instead:

```bash
kubectl -n argocd delete application jupyterhub   # keeps resources
# or with the finalizer pruning everything, then:
kubectl delete namespace jhub
```

## Production differences to remember

- In production the app is applied as an ArgoCD `Application`
  (`apps/jupyterhub/application.yaml`) with values from the same Git repo;
  locally it is plain Helm, so `helm upgrade` replaces ArgoCD self-heal.
- Production uses `hub.existingSecret: ska-iam-oauth` plus
  `GenericOAuthenticator` against `ska-iam.stfc.ac.uk`; locally the secret does
  not exist and the dummy authenticator is used instead.
- Locally the app is itself an Argo CD Application (`application.yaml` in this
  repo), just like production — the difference is only that Argo CD runs in
  the local minikube cluster's `argocd` namespace.
- Production profiles Medium/Large/XL set `node_selector: jhub-tier: ...`;
  those node labels do not exist on minikube so the overlay drops the selector
  and caps profiles at Micro/Small.
- `minikube service` port changes between runs; nothing persists the URL.
