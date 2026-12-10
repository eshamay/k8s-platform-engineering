---
title: "Flux: Deletion and pruning"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/flux]]"
sources:
  - id: research-gap-m1-finalizers
    hash: 014549e333b6
    ingested: 2026-11-26
  - id: research-finalizers
    hash: ca11dffc241e
    ingested: 2026-11-25
  - id: research-owner-references-and-garbage-collection
    hash: bd4cc1219f2d
    ingested: 2026-11-25
  - id: research-managed-resource
    hash: 09ca2f9dcdc6
    ingested: 2026-11-25
  - id: research-gap-o3-gitops-provider-managed
    hash: 55252dbb507a
    ingested: 2026-11-26
  - id: research-gap-o4-config-connector-ack
    hash: c0d708f1d445
    ingested: 2026-11-26
---

# Flux: Deletion and pruning

## Deletion policy and finalizers

The Kustomization reference says garbage collection also runs when a Kustomization is deleted. `spec.deletionPolicy` takes MirrorPrune (default), Delete, WaitForTermination, or Orphan, and WaitForTermination waits for children to leave etcd, bounded by the Kustomization timeout, and the finalizer is removed even when the wait fails (correction recorded 2026-11-26). The per-object `kustomize.toolkit.fluxcd.io/prune: disabled` annotation opts an object out of pruning. The finalizer name `finalizers.fluxcd.io` is confirmed from the kustomize-controller source, see [[findings/flux-kustomization-uses-finalizers-fluxcd-io-and-removes-it-even-when-waitfortermination-times-out]]. [[sources/research-gap-m1-finalizers]] [[sources/research-finalizers]] See [[examples/flux-kustomization-deletion-policy-chooses-between-mirror-prune-delete-wait-and-orphan]] and [[comparisons/finalizer-gated-teardown-across-argo-cd-flux-kro-and-cluster-api]].

## Pruning without owner references

Flux garbage collection is its own mechanism. With `.spec.prune: true`, objects missing from the current source revision are removed using the inventory in `.status.inventory`, the annotation `kustomize.toolkit.fluxcd.io/prune: disabled` exempts an object, and `.spec.deletionPolicy` (MirrorPrune, Delete, WaitForTermination, Orphan) governs deletion of the Kustomization itself. Whether Flux ever relies on owner references was not stated in the part of the page that the dossier read. [[sources/research-owner-references-and-garbage-collection]] See [[examples/gitops-tools-garbage-collect-through-inventory-and-finalizers-not-owner-references]].

## Prune cascades into managed resource deletion

With `spec.prune: true`, a Kustomization deletes objects that disappeared from Git, tracked through `.status.inventory`, and the annotation `kustomize.toolkit.fluxcd.io/prune: disabled` exempts an object. For managed resources a Git removal becomes a prune of the object followed by a provider delete of the cloud resource, unless Delete is excluded from `managementPolicies`. The dossier read only the first 100,000 of about 121,000 characters of the Flux page. [[sources/research-managed-resource]] See [[findings/unintended-deletion-through-prune]] and [[decisions/choose-management-policies-for-an-imported-resource]].

## Provider-managed resources (o3 dossier)

Flux has no per-provider health logic. Provider objects are judged through kstatus compatibility or CEL `healthCheckExprs`, and the Flux CEL cheatsheet lists Crossplane and no Config Connector or ACK entry on the page read, see [[findings/flux-judges-provider-managed-resources-through-kstatus-or-cel-health-check-expressions-and-its-cel-cheatsheet-lists-crossplane-but-not-config-connector-or-ack]]. Prune is an ordinary delete, so the provider's default applies. The per-object opt-out is `kustomize.toolkit.fluxcd.io/prune: disabled` and `.spec.deletionPolicy` offers MirrorPrune (default), Delete, WaitForTermination, and Orphan. ACK issue 2361 is a SECONDARY-ONLY report that Flux server-side apply reverts controller-rewritten reference fields, see [[findings/flux-server-side-apply-reverts-ack-reference-fields-that-the-controller-rewrote-according-to-issue-2361]]. No Flux postmortem was found, see [[findings/the-o3-pass-found-no-flux-postmortem-and-no-new-named-gitops-outage-and-the-ack-3152-and-3153-reproductions-ran-on-kind-with-moto]]. [[sources/research-gap-o3-gitops-provider-managed]]

## Deletion and apply edges re-read (o4 dossier)

The o4 dossier re-read the kustomize-controller reference (release v1.10.2, 2026-11-20). `WaitForTermination` gives up at `.spec.timeout` and still lets the Kustomization be deleted, see [[findings/a-flux-waitfortermination-deletion-policy-gives-up-at-spec-timeout-and-lets-the-kustomization-be-deleted-while-a-provider-resource-may-still-be-finalizing]]. `ssa: Merge` cannot preserve edits to atomic list fields, and forcing a StatefulSet may lose data. [[sources/research-gap-o4-config-connector-ack]]
