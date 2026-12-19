# Kustomize Dev/Prod Drift Prevention (Problem → Solution)

## The Problem
Teams often maintain separate, copy-pasted YAML files for `dev` and `prod`. Over time, configurations drift silently:
- Missing resource requests/limits in production
- Inconsistent environment variables or probes
- Downtime during cluster node maintenance due to missing PodDisruptionBudgets

## The Solution
Use a minimal **Kustomize** structure to keep a single source of truth (`base/`) and apply only explicit, reviewable differences per environment (`overlays/`).

## Repository Structure
- `base/` — Shared `Deployment` (with readiness/liveness probes), `Service`, and `ConfigMap`.
- `overlays/dev/` — 1 replica, minimal CPU/memory, `LOG_LEVEL=debug`.
- `overlays/prod/` — 3 replicas, higher CPU/memory, `LOG_LEVEL=warn`, and a `PodDisruptionBudget` (`minAvailable: 2`).

## Usage
Preview the rendered manifests before applying:
```bash
oc kustomize overlays/dev
oc kustomize overlays/prod
```

## Apply to a namespace:

```bash
oc apply -k overlays/dev -n my-app-dev
oc apply -k overlays/prod -n my-app-prod
```

## Compare dev vs prod drift instantly:

```bash
diff -u <(oc kustomize overlays/dev) <(oc kustomize overlays/prod)
```
