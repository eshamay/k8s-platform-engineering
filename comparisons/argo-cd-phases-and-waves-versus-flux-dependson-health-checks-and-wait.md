---
title: Argo CD phases and waves versus Flux dependsOn, health checks, and wait
type: comparison
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-sync-phases-waves-and-hooks
    hash: 543bc858d66b
    ingested: 2026-12-10
aliases: []
tags: [argo-cd, flux, ordering, sync-waves, hooks, dependson, health-checks]
confidence: medium
---

# Argo CD phases and waves versus Flux dependsOn, health checks, and wait

Both tools hold a later step back until an earlier one is healthy. They differ in what is ordered, where the order is written, and what a failure does. The Argo CD column comes from [[sources/argo-cd-sync-phases-waves-and-hooks]]. The Flux column comes from [[entities/flux/flux-apply-and-status]] and [[examples/flux-dependson-and-health-checks-gate-rollout]]. For kro and Crossplane see [[comparisons/ordering-models-flux-argo-cd-kro-crossplane]].

| Question | Argo CD | Flux |
|---|---|---|
| What is ordered | Resources inside one Application's sync | Whole Kustomization objects, between each other |
| Where the order is written | Annotations on each resource: `hook` for the phase, `sync-wave` for an integer, default 0, negative allowed | `spec.dependsOn` on the dependent Kustomization |
| Coarse stage | Phases: `PreSync`, `Sync`, `PostSync`, plus `SyncFail`, `PreDelete`, `PostDelete` and `Skip` | None in the pages read; the stage is whatever a dependency chain makes it |
| Run-to-completion steps | Hooks: a Job or Workflow runs and the phase waits for it | Not described for Kustomizations in the pages read |
| Sort order inside a step | Phase, then wave, then kind (namespaces first, custom resources last), then name | Not described in the pages read; `healthChecks` and `wait` decide when a Kustomization is Ready |
| What "ready to continue" means | The current wave is synced and healthy, using built-in or Lua health checks; `SkipHealthCheck=true` lets later waves go on | The depended-on Kustomization is Ready, which `wait`, `healthChecks` and CEL `healthCheckExprs` define |
| Pause between steps | A wave delay, 2 seconds by default, set by `ARGOCD_SYNC_WAVE_DELAY` | No fixed delay in the pages read; the next attempt follows `interval` and `retryInterval` |
| A failed step | A failed `PreSync` hook stops the sync and marks it failed; `SyncFail` hooks can run cleanup | The dependent does not apply; the failed one retries after `retryInterval` |
| A stuck step | An unhealthy resource in an early wave can keep the app from ever becoming healthy | A circular `dependsOn` never reconciles, see [[findings/circular-dependson-chains-between-flux-resources-never-reconcile]] |
| Deletion order | Prune runs in reverse wave order; `PreDelete` and `PostDelete` hooks wrap Application deletion | The pages read do not state an order for prune |

## Reading the comparison

Argo CD gives a sync a timeline: phases are fixed stages, waves order work inside a stage, and a hook is a run-to-completion step in that timeline. Flux gives a set of objects a dependency graph and lets each Kustomization reconcile on its own interval once its dependencies are Ready. A migration that Argo CD expresses as a `PreSync` Job is, in Flux, most naturally a separate Kustomization that the application depends on, and the pages read here do not show a Flux hook phase, so that mapping is an inference and not something a source states.

Both tools inherit the same health problem: a custom resource whose status the tool cannot read keeps later work waiting. For Argo CD that is the Lua health check, see [[findings/argo-cd-ships-built-in-lua-health-checks-for-config-connector-ack-crossplane-upbound-kro-and-cluster-api-kinds-and-an-unhealthy-provider-object-blocks-later-sync-waves]], and for Flux it is the kstatus or CEL check, see [[findings/premature-readiness-in-kstatus-based-tools]]. The Argo CD hook guide adds that a Job that exits 0 counts as success whatever it did to external state, see [[findings/argo-cd-presync-hooks-run-before-the-same-application-s-secrets-and-on-every-sync-and-only-the-hook-resource-decides-success]].
