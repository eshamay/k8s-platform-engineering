---
title: Flux
type: entity
status: active
created: 2026-11-25
updated: 2026-12-10
sources:
  - id: krm-platform-vocabulary
    hash: 731a6941f9db
    ingested: 2026-11-25
  - id: research-universal-control-plane
    hash: 037575049a4c
    ingested: 2026-11-25
  - id: flux-ocirepository-docs
    hash: c82ad7bd43e8
    ingested: 2026-12-10
aliases: [Flux CD, FluxCD]
tags: [tool, gitops]
---

# Flux

A GitOps tool that runs in-cluster and pulls KRM manifests from Git, then applies them to the API server. The seed note uses it as the example of [[concepts/gitops-pull-based-delivery]] and of a co-manager that relies on [[concepts/server-side-apply-and-field-ownership]]. [[sources/krm-platform-vocabulary]]

## Components and Kustomization behavior

Flux is a set of single-purpose controllers (source, kustomize, helm, notification, and image automation) that communicate through CRDs. In the documentation's words, "The APIs comprise Kubernetes custom resources, which can be created and updated by a cluster user, or by other automation tooling." The Kustomization API provides `dependsOn` (apply after dependencies are Ready), `prune` (delete objects removed from Git), `healthChecks` and `wait` (readiness gating), and `force` (recreate on immutable-field change, risky for StatefulSets). Drift is corrected on an interval through server-side apply dry runs, and CRDs and their controllers must be reconciled before the custom resources that use them. [[sources/research-universal-control-plane]]

See [[findings/destructive-deletion-of-external-resources]], [[findings/immutable-fields-and-drift-collisions]], [[comparisons/ordering-models-flux-argo-cd-kro-crossplane]], and [[entities/argo-cd]].
Sources are not limited to Git. The source controller also has an OCIRepository kind that pulls an OCI artifact, optionally verifies its Cosign or Notation signature, and stores it as an Artifact in the same way as a Git source. See [[entities/flux/flux-architecture-and-scale]] and [[entities/flux/flux-adoption]]. [[sources/flux-ocirepository-docs]]

## Facets

- [[entities/flux/flux-reconciliation|Flux: Reconciliation and drift]]: Declarative behavior details; Interval, retry, and suspend; Convergence behavior; Helm drift detection and field ownership; Interval, retry, and timing in the reconciliation-loop dossier; Repeated apply as idempotency; Ignore rules for drift fights in the pitfalls dossier; Interval default and drift wording in the reconcile-defaults dossier; Interval jitter, five-minute wording, and helm-controller from the Flux and Kubernetes recheck
- [[entities/flux/flux-apply-and-status|Flux: Apply, ordering and status]]: Ordering around CRDs and discovery; CRD policies in HelmRelease; Status and readiness semantics; Server-side apply and field ownership; Admission webhooks and dry-run; Conditions and health checks; Ordering and pruning of manifest sets in the Compositions dossier; Condition and generation practice in the m3 dossier; helm-controller and kustomize-controller takeover order (m4 dossier)
- [[entities/flux/flux-deletion|Flux: Deletion and pruning]]: Deletion policy and finalizers; Pruning without owner references; Prune cascades into managed resource deletion; Provider-managed resources (o3 dossier); Deletion and apply edges re-read (o4 dossier)
- [[entities/flux/flux-architecture-and-scale|Flux: Architecture and scale]]: Components, sources, and tenancy; One controller per concern; Concurrency and cache knobs; Architecture, tenancy, and scale in the Flux deep dive; Sharding and vertical scaling in the scale dossier; Caches and sharding in the m5 dossier; Internals and edges from the o2 dossier
- [[entities/flux/flux-adoption|Flux: Landscape, security and adoption]]: Position in the tooling landscape; Incident from the GitOps incidents dossier; Adopters page re-read; Secrets, OCI verification, ignore rules, and remote clusters (o1 dossier)

## Related concepts

[[concepts/declarative-vs-imperative]], [[concepts/self-healing-and-drift-detection]], [[concepts/conditions]]

## To research

Component architecture, multi-tenancy, health checking, dependency ordering, scale behavior, and a ramp-up tutorial. See [[open-knowledge-gaps]] for the lifecycle trace.

