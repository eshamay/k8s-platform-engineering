---
title: Argo CD
type: entity
status: active
created: 2026-11-25
updated: 2026-12-10
sources:
  - id: skyscanner-namespace-deletion-postmortem
    hash: 4930a0cb876a
    ingested: 2026-11-26
  - id: research-universal-control-plane
    hash: 037575049a4c
    ingested: 2026-11-25
  - id: argo-cd-sync-phases-waves-and-hooks
    hash: 543bc858d66b
    ingested: 2026-12-10
aliases: [ArgoCD]
tags: [tool, gitops]
---

# Argo CD

Argo CD is a CNCF GitOps delivery tool, listed in the dossier alongside [[entities/flux]] as a controller layer that keeps the API server's contents in sync with Git. [[sources/research-universal-control-plane]]

## Ordering model

Argo CD orders a sync by phase, then by wave number, then by kind and name, and it moves to the next wave only when the current wave is synced and healthy. The phases are `PreSync`, `Sync` and `PostSync`, assigned with the `argocd.argoproj.io/hook` annotation, plus `SyncFail`, `PreDelete`, `PostDelete` and `Skip`. A wave is an integer in `argocd.argoproj.io/sync-wave`, lowest first, default 0, negative allowed, with a pause between waves of 2 seconds unless `ARGOCD_SYNC_WAVE_DELAY` changes it. A failed `PreSync` or `Sync` hook stops the sync and marks it failed, and pruning runs in reverse wave order. Flux expresses ordering differently, through `dependsOn` between objects. [[sources/argo-cd-sync-phases-waves-and-hooks]] See [[comparisons/argo-cd-phases-and-waves-versus-flux-dependson-health-checks-and-wait]], [[comparisons/ordering-models-flux-argo-cd-kro-crossplane]], and [[findings/argo-cd-presync-hooks-run-before-the-same-application-s-secrets-and-on-every-sync-and-only-the-hook-resource-decides-success]].

## Facets

- [[entities/argo-cd/argo-cd-sync-and-drift|Argo CD: Sync, polling and drift]]: Automated sync policy; Polling interval and jitter; Convergence behavior; Self-heal, diffing, and incremental adoption; Coverage gap in the operator-pattern dossier; Reconcile timing and failure policy in the reconciliation-loop dossier; Self-heal and retry as idempotency; Default polling across versions in the reconcile-defaults dossier; Polling jitter; Failure handling as an operator (m7 dossier); Automated-sync and deletion defaults re-read (o4 dossier)
- [[entities/argo-cd/argo-cd-apply-and-health|Argo CD: Apply, health and status]]: Missing CRDs and sync waves; Large CRDs and client-side apply; Health assessment from resource status; Server-side apply and Server-Side Diff; Health from conditions; Ordering and tuning for generated resources; Resource tracking and prune propagation; Status semantics beyond health in the m3 dossier; Resource identity in the m5 dossier; Admission behavior
- [[entities/argo-cd/argo-cd-deletion|Argo CD: Deletion and finalizers]]: Application finalizer and deletion cascade; Application finalizer instead of owner references; Guard rails against destructive syncs in the pitfalls dossier; Discrepancy on deletion ordering (practitioner post)
- [[entities/argo-cd/argo-cd-scale|Argo CD: Scale and sharding]]: Cluster cache, sharding, and processor counts; Cluster sharding and queue sizing in the scale dossier; Sharding algorithm maturity at v3.6.3; Reports from the operator loop dossier; Recheck on 2026-11-26
- [[entities/argo-cd/argo-cd-integrations|Argo CD: Integrations]]: Hosting Crossplane managed resources; Hosting composite resources; Delivery agent in the JFrog self-service pattern; Tracking kro children and the EKS capability; Secrets, OCI, multi-cluster, and ignore controls (o1 dossier); Provider-managed resources (o3 dossier); Argo CD as the multi-cluster delivery capability for kro resources on EKS
- [[entities/argo-cd/argo-cd-adoption|Argo CD: Architecture, pitfalls and adoption]]: Pitfalls; Architecture and best practices; Contrast with Flux in the Flux deep dive; Position in the tooling landscape; Incidents and adopters from the GitOps incidents dossier; Skyscanner 2021 outage

## To research

The sync-waves and hooks page has since been read in full, see [[sources/argo-cd-sync-phases-waves-and-hooks]]. Drift detection and self-heal behavior, application sets, and multi-cluster scale were not covered by the original dossier. See [[open-knowledge-gaps]].
