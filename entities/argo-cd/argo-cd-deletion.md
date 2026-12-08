---
title: "Argo CD: Deletion and finalizers"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/argo-cd]]"
sources:
  - id: medium-config-connector-pitfalls
    hash: c5b9825d753a
    ingested: 2026-11-26
  - id: research-gap-m1-finalizers
    hash: 014549e333b6
    ingested: 2026-11-26
  - id: research-finalizers
    hash: ca11dffc241e
    ingested: 2026-11-25
  - id: research-owner-references-and-garbage-collection
    hash: bd4cc1219f2d
    ingested: 2026-11-25
  - id: research-pitfalls-and-case-studies
    hash: 9407913c2448
    ingested: 2026-11-25
---

# Argo CD: Deletion and finalizers

## Application finalizer and deletion cascade

The `resources-finalizer.argocd.argoproj.io` finalizer on an Application makes deleting the Application also delete its deployed resources. Deleting an ApplicationSet cascades to its Applications, `--cascade=orphan` leaves Applications whose finalizer still deletes workloads later, and `syncPolicy.preserveResourcesOnDeletion` stops the finalizer from being added. Correction recorded 2026-11-26: the finalizer has three spellings (the bare name, `/foreground`, and `/background`), and a non-cascading delete removes it, see [findings/argo-cd-applications-use-three-cascade-finalizer-names-and-a-non-cascading-delete-removes-the-finalizer](../../findings/argo-cd-applications-use-three-cascade-finalizer-names-and-a-non-cascading-delete-removes-the-finalizer.md). [sources/research-gap-m1-finalizers](../../sources/research-gap-m1-finalizers.md) [sources/research-finalizers](../../sources/research-finalizers.md) See [examples/argo-cd-resources-finalizer-cascades-an-application-delete-to-its-workloads](../../examples/argo-cd-resources-finalizer-cascades-an-application-delete-to-its-workloads.md) and [comparisons/finalizer-gated-teardown-across-argo-cd-flux-kro-and-cluster-api](../../comparisons/finalizer-gated-teardown-across-argo-cd-flux-kro-and-cluster-api.md).

## Application finalizer instead of owner references

Argo CD cascades an Application delete to its managed resources only when the Application carries the `resources-finalizer.argocd.argoproj.io` finalizer. Cascade uses foreground propagation by default, and background and non-cascading deletes are also selectable. The `PrunePropagationPolicy` sync option governs pruning during a sync and not Application deletion, see [findings/argo-cd-applications-use-three-cascade-finalizer-names-and-a-non-cascading-delete-removes-the-finalizer](../../findings/argo-cd-applications-use-three-cascade-finalizer-names-and-a-non-cascading-delete-removes-the-finalizer.md). The tracking methods were not read. [sources/research-owner-references-and-garbage-collection](../../sources/research-owner-references-and-garbage-collection.md) See [examples/gitops-tools-garbage-collect-through-inventory-and-finalizers-not-owner-references](../../examples/gitops-tools-garbage-collect-through-inventory-and-finalizers-not-owner-references.md).

## Guard rails against destructive syncs in the pitfalls dossier

The pitfalls dossier catalogues Argo CD's sync options against accidental damage: `Prune=false` and `Prune=confirm`, `Delete=false` and `Delete=confirm` (confirmation recommended for Namespaces), a `PrunePropagationPolicy` that is foreground by default, `PruneLast`, `FailOnSharedResource`, and `ApplyOutOfSyncOnly`. `Replace=true` and `Force=true` can recreate resources and cause outages. With `ServerSideApply=true` Argo CD runs `--force-conflicts` and moves client-side apply managers to `argocd-controller`, and `RespectIgnoreDifferences` makes `ignoreDifferences` apply at sync time. See [findings/argo-cd-replace-and-force-sync-options-can-recreate-resources-and-cause-outages](../../findings/argo-cd-replace-and-force-sync-options-can-recreate-resources-and-cause-outages.md), [findings/unintended-deletion-through-prune](../../findings/unintended-deletion-through-prune.md), [comparisons/flux-ignore-rules-versus-argo-cd-ignoredifferences-and-force-conflicts-for-drift-fights](../../comparisons/flux-ignore-rules-versus-argo-cd-ignoredifferences-and-force-conflicts-for-drift-fights.md), and [sources/research-pitfalls-and-case-studies](../../sources/research-pitfalls-and-case-studies.md). URL: https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/.

## Discrepancy on deletion ordering (practitioner post)

Discrepancy note: a 2023 Medium post says Argo CD "does not support deletion ordering" and cites Argo CD issue 14505, so a Config Connector child can enter `DeleteFailed` when its parent is removed first. This page records that wave order is reversed during pruning. The two statements may describe different deletes, for example pruning a resource versus cascading an Application delete, but the post does not say which it means and issue 14505 was not read here. The page's statement stands because it comes from the Argo CD documentation, and the post stays a secondary report. See [findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering](../../findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering.md). [sources/medium-config-connector-pitfalls](../../sources/medium-config-connector-pitfalls.md)
