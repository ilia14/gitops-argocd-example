# GitOps with ArgoCD — reference example

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A small, self-contained example of how we run application delivery and the
monitoring stack on Kubernetes with **ArgoCD** and **pull-based GitOps**.

Everything here is generic (org `acme-platform`, registry `ghcr.io/acme`,
client `demo`) — it's a pattern reference, not a runnable cluster.

## The model: pull-based GitOps

We don't *push* deployments from a CI job. Git is the single source of truth.
ArgoCD runs **inside the cluster**, continuously watches this repo, and makes
the cluster match git. Because sync is automated and self-healing:

- **Deploying** = merging a git change.
- ArgoCD picks it up within a couple of minutes and rolls it out.
- **Rollback** = revert the commit.
- **Drift** (someone `kubectl edit`s a live resource) is automatically reverted
  back to what git says.

```
                 ┌──────────────────────────────────────┐
   git push ───▶ │  Git repo (this repo) = source of truth│
                 └──────────────────┬───────────────────┘
                                    │ ArgoCD polls / webhook
                                    ▼
                 ┌──────────────────────────────────────┐
                 │  ArgoCD (in-cluster)  → sync + selfHeal│
                 └──────────────────┬───────────────────┘
                                    ▼
                        Kubernetes cluster state
```

There are **two delivery patterns** in here, both ArgoCD, grouped differently:

| | Pattern | Used for | Lives in |
|---|---|---|---|
| 1 | **ApplicationSet** generating Apps from `config.json` pointers | Our microservices | [`apps/`](apps/) |
| 2 | **Kustomize**-grouped Application CRs | The monitoring stack | [`monitoring/`](monitoring/) |

---

## Pattern 1 — Applications via ApplicationSet

A single ArgoCD `ApplicationSet` per environment scans the repo for per-app
[`config.json`](apps/env-config/staging/payments/config.json) files and
generates one ArgoCD `Application` from each. Adding a service = adding a
folder with a `config.json` + `values.yaml`. No new ArgoCD wiring.

Each `config.json` is a tiny pointer to a Helm chart + version:

```json
{
  "name": "payments",
  "namespace": "applications",
  "repoUrl": "ghcr.io/acme",
  "chart": "charts/payments",
  "chartVersion": "1.4.2",
  "priority": "1",
  "type": "application"
}
```

Helm values are layered: a **shared** `base/<app>/values.yaml` plus a
**per-environment** override `staging/<app>/values.yaml` merged on top.

### What triggers a deploy

- Bump `chartVersion` in `config.json` (new app version), **or**
- Change a `values.yaml` (config change).

Version bumps are automated by [**Renovate**](renovate.json): it watches the
container/chart registry and opens a PR bumping `chartVersion` whenever a new
chart is published.

```
new chart in registry → Renovate PR → merge to main → ArgoCD auto-sync → live
```

---

## Pattern 2 — Monitoring via Kustomize

The observability stack (Prometheus/Grafana, Loki, Tempo, etc.) is delivered as
a **Kustomize-grouped set of ArgoCD Applications**. Instead of `config.json`
pointers, we keep one `Application` CR per component in a folder and let
[`kustomization.yaml`](monitoring/kustomization.yaml) stamp shared metadata
(name suffix, labels, finalizers) across all of them.

Each component is a **2-source** Application: the chart + sensible defaults come
from a **central shared charts repo** (`acme-platform/helm-charts`), and only a
tiny per-environment overrides file is layered on top — see
[`loki.yaml`](monitoring/loki.yaml) and
[`values/loki-overrides.yaml`](monitoring/values/loki-overrides.yaml).

```
monitoring/observability-stack.yaml   ← parent "app of apps" Application
        │  (points ArgoCD at the monitoring/ folder)
        ▼
monitoring/kustomization.yaml          ← renders + labels the children
        ├── kube-prometheus-stack.yaml
        └── loki.yaml ───────────────► chart from acme-platform/helm-charts
                                        + values/loki-overrides.yaml (deltas only)
```

This keeps all the real chart logic and defaults in **one** place (the shared
charts repo) and reuses it across every environment/client; the per-environment
files carry only deltas like bucket names, IAM role ARNs, and hostnames.
`sync-wave` annotations order the rollout (CRDs before the things that need them).

---

## Why this approach

- **Auditable** — every change to the cluster is a reviewed git commit.
- **Reproducible** — the repo *is* the desired state; rebuild a cluster by
  pointing ArgoCD at it.
- **Safe** — self-heal reverts manual drift; rollback is `git revert`.
- **Low-toil** — Renovate proposes upgrades; humans just review and merge.
