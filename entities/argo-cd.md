---
title: Argo CD
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: skyscanner-namespace-deletion-postmortem
    hash: 4930a0cb876a
    ingested: 2026-11-26
  - id: research-universal-control-plane
    hash: 037575049a4c
    ingested: 2026-11-25
aliases: [ArgoCD]
tags: [tool, gitops]
---

# Argo CD

Argo CD is a CNCF GitOps delivery tool, listed in the dossier alongside [entities/flux](flux.md) as a controller layer that keeps the API server's contents in sync with Git. [sources/research-universal-control-plane](../sources/research-universal-control-plane.md)

## Ordering model

Argo CD orders a sync by phase (PreSync, Sync, PostSync), then by wave number, then by kind and name, and it advances to the next wave only when the current wave is healthy. If any resource in a wave fails, the whole sync stops and is marked failed. Flux expresses ordering differently, through `dependsOn` between objects. See [comparisons/ordering-models-flux-argo-cd-kro-crossplane](../comparisons/ordering-models-flux-argo-cd-kro-crossplane.md).

## Facets

- [Argo CD: Sync, polling and drift](argo-cd/argo-cd-sync-and-drift.md): Automated sync policy; Polling interval and jitter; Convergence behavior; Self-heal, diffing, and incremental adoption; Coverage gap in the operator-pattern dossier; Reconcile timing and failure policy in the reconciliation-loop dossier; Self-heal and retry as idempotency; Default polling across versions in the reconcile-defaults dossier; Polling jitter; Failure handling as an operator (m7 dossier); Automated-sync and deletion defaults re-read (o4 dossier)
- [Argo CD: Apply, health and status](argo-cd/argo-cd-apply-and-health.md): Missing CRDs and sync waves; Large CRDs and client-side apply; Health assessment from resource status; Server-side apply and Server-Side Diff; Health from conditions; Ordering and tuning for generated resources; Resource tracking and prune propagation; Status semantics beyond health in the m3 dossier; Resource identity in the m5 dossier; Admission behavior
- [Argo CD: Deletion and finalizers](argo-cd/argo-cd-deletion.md): Application finalizer and deletion cascade; Application finalizer instead of owner references; Guard rails against destructive syncs in the pitfalls dossier; Discrepancy on deletion ordering (practitioner post)
- [Argo CD: Scale and sharding](argo-cd/argo-cd-scale.md): Cluster cache, sharding, and processor counts; Cluster sharding and queue sizing in the scale dossier; Sharding algorithm maturity at v3.6.3; Reports from the operator loop dossier; Recheck on 2026-11-26
- [Argo CD: Integrations](argo-cd/argo-cd-integrations.md): Hosting Crossplane managed resources; Hosting composite resources; Delivery agent in the JFrog self-service pattern; Tracking kro children and the EKS capability; Secrets, OCI, multi-cluster, and ignore controls (o1 dossier); Provider-managed resources (o3 dossier); Argo CD as the multi-cluster delivery capability for kro resources on EKS
- [Argo CD: Architecture, pitfalls and adoption](argo-cd/argo-cd-adoption.md): Pitfalls; Architecture and best practices; Contrast with Flux in the Flux deep dive; Position in the tooling landscape; Incidents and adopters from the GitOps incidents dossier; Skyscanner 2021 outage

## To research

The dossier read the sync-waves page only through a summarizing fetch. Drift detection and self-heal behavior, application sets, and multi-cluster scale were not covered. See [open-knowledge-gaps](../open-knowledge-gaps.md).

