---
title: Flux
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: krm-platform-vocabulary
    hash: 731a6941f9db
    ingested: 2026-11-25
  - id: research-universal-control-plane
    hash: 037575049a4c
    ingested: 2026-11-25
aliases: [Flux CD, FluxCD]
tags: [tool, gitops]
---

# Flux

A GitOps tool that runs in-cluster and pulls KRM manifests from Git, then applies them to the API server. The seed note uses it as the example of [concepts/gitops-pull-based-delivery](../concepts/gitops-pull-based-delivery.md) and of a co-manager that relies on [concepts/server-side-apply-and-field-ownership](../concepts/server-side-apply-and-field-ownership.md). [sources/krm-platform-vocabulary](../sources/krm-platform-vocabulary.md)

## Components and Kustomization behavior

Flux is a set of single-purpose controllers (source, kustomize, helm, notification, and image automation) that communicate through CRDs. In the documentation's words, "The APIs comprise Kubernetes custom resources, which can be created and updated by a cluster user, or by other automation tooling." The Kustomization API provides `dependsOn` (apply after dependencies are Ready), `prune` (delete objects removed from Git), `healthChecks` and `wait` (readiness gating), and `force` (recreate on immutable-field change, risky for StatefulSets). Drift is corrected on an interval through server-side apply dry runs, and CRDs and their controllers must be reconciled before the custom resources that use them. [sources/research-universal-control-plane](../sources/research-universal-control-plane.md)

See [findings/destructive-deletion-of-external-resources](../findings/destructive-deletion-of-external-resources.md), [findings/immutable-fields-and-drift-collisions](../findings/immutable-fields-and-drift-collisions.md), [comparisons/ordering-models-flux-argo-cd-kro-crossplane](../comparisons/ordering-models-flux-argo-cd-kro-crossplane.md), and [entities/argo-cd](argo-cd.md).

## Facets

- [Flux: Reconciliation and drift](flux/flux-reconciliation.md): Declarative behavior details; Interval, retry, and suspend; Convergence behavior; Helm drift detection and field ownership; Interval, retry, and timing in the reconciliation-loop dossier; Repeated apply as idempotency; Ignore rules for drift fights in the pitfalls dossier; Interval default and drift wording in the reconcile-defaults dossier; Interval jitter, five-minute wording, and helm-controller from the Flux and Kubernetes recheck
- [Flux: Apply, ordering and status](flux/flux-apply-and-status.md): Ordering around CRDs and discovery; CRD policies in HelmRelease; Status and readiness semantics; Server-side apply and field ownership; Admission webhooks and dry-run; Conditions and health checks; Ordering and pruning of manifest sets in the Compositions dossier; Condition and generation practice in the m3 dossier; helm-controller and kustomize-controller takeover order (m4 dossier)
- [Flux: Deletion and pruning](flux/flux-deletion.md): Deletion policy and finalizers; Pruning without owner references; Prune cascades into managed resource deletion; Provider-managed resources (o3 dossier); Deletion and apply edges re-read (o4 dossier)
- [Flux: Architecture and scale](flux/flux-architecture-and-scale.md): Components, sources, and tenancy; One controller per concern; Concurrency and cache knobs; Architecture, tenancy, and scale in the Flux deep dive; Sharding and vertical scaling in the scale dossier; Caches and sharding in the m5 dossier; Internals and edges from the o2 dossier
- [Flux: Landscape, security and adoption](flux/flux-adoption.md): Position in the tooling landscape; Incident from the GitOps incidents dossier; Adopters page re-read; Secrets, OCI verification, ignore rules, and remote clusters (o1 dossier)

## Related concepts

[concepts/declarative-vs-imperative](../concepts/declarative-vs-imperative.md), [concepts/self-healing-and-drift-detection](../concepts/self-healing-and-drift-detection.md), [concepts/conditions](../concepts/conditions.md)

## To research

Component architecture, multi-tenancy, health checking, dependency ordering, scale behavior, and a ramp-up tutorial. See [open-knowledge-gaps](../open-knowledge-gaps.md) for the lifecycle trace.

