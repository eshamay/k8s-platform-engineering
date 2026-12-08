---
title: "kro (kube-resource-orchestrator): Deletion and ownership"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/kro]]"
sources:
  - id: research-gap-m2-ownership-gc
    hash: 62aafaded9c0
    ingested: 2026-11-26
  - id: research-gap-m1-finalizers
    hash: 014549e333b6
    ingested: 2026-11-26
  - id: research-finalizers
    hash: ca11dffc241e
    ingested: 2026-11-25
  - id: research-gap-o3-gitops-provider-managed
    hash: 55252dbb507a
    ingested: 2026-11-26
  - id: research-gap-o4-config-connector-ack
    hash: c0d708f1d445
    ingested: 2026-11-26
---

# kro (kube-resource-orchestrator): Deletion and ownership

## Instance deletion

kro keeps the instance finalizer until all managed resources are gone, finds them from a persisted ApplySet inventory, and deletes them in reverse dependency order in waves, each fully gone before the next. A stuck instance shows `ResourcesReady=Unknown` with reason `UnderDeletion`, and the fix is to find finalizers on children in the active wave. [sources/research-finalizers](../../sources/research-finalizers.md) The instance finalizer is `kro.run/finalizer`, and it is removed by a merge patch only when no deletion candidates remain, see [findings/ack-config-connector-and-kro-each-name-their-finalizers-differently-and-remove-them-only-after-cleanup](../../findings/ack-config-connector-and-kro-each-name-their-finalizers-differently-and-remove-them-only-after-cleanup.md). [sources/research-gap-m1-finalizers](../../sources/research-gap-m1-finalizers.md) See [examples/kro-deletes-instance-resources-in-reverse-dependency-waves](../../examples/kro-deletes-instance-resources-in-reverse-dependency-waves.md) and [comparisons/finalizer-gated-teardown-across-argo-cd-flux-kro-and-cluster-api](../../comparisons/finalizer-gated-teardown-across-argo-cd-flux-kro-and-cluster-api.md).

## Ownership of child resources

Correction 2026-11-26: the earlier "not covered" statement is superseded. The v0.10.0 docs and source say kro does not set owner references on instance children by default, because owner references delete without ordering and a namespaced owner cannot own a cluster-scoped child. It stamps labels (`kro.run/owned`, instance identity labels, `app.kubernetes.io/managed-by: kro`, `applyset.kubernetes.io/part-of`) and tracks children in an ApplySet inventory. It does set an RGD owner reference on the generated CRD and on GraphRevision objects. The alpha annotation `kro.run/deletion-policy: Orphaned`, behind the `DeletionPolicy` gate, releases a resource by stripping kro's labels, and a later instance can adopt it. KREP-004 and KREP-014 were not read. [sources/research-gap-m2-ownership-gc](../../sources/research-gap-m2-ownership-gc.md) See [findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory](../../findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory.md), [findings/kro-deletion-policy-orphaned-releases-a-resource-by-stripping-kro-labels-but-leaves-template-owner-references-in-place](../../findings/kro-deletion-policy-orphaned-releases-a-resource-by-stripping-kro-labels-but-leaves-template-owner-references-in-place.md), [examples/kro-moves-a-resource-between-graphs-by-orphaning-it-and-letting-a-later-instance-adopt-it](../../examples/kro-moves-a-resource-between-graphs-by-orphaning-it-and-letting-a-later-instance-adopt-it.md), and [decisions/give-kro-children-manual-owner-references-or-leave-them-to-applyset-labels](../../decisions/give-kro-children-manual-owner-references-or-leave-them-to-applyset-labels.md).

## Wrapping ACK objects and the deletion-policy annotation (o3 dossier)

The ACK documentation includes a kro guide that composes ACK Bucket and Table objects with a Deployment, waits for ACK readiness before creating dependents, and on deletion removes the Deployment first and then the AWS resources following ACK's deletion policy, see [examples/the-ack-docs-kro-guide-composes-an-s3-bucket-a-dynamodb-table-and-a-deployment-and-deletes-the-deployment-before-the-aws-resources](../../examples/the-ack-docs-kro-guide-composes-an-s3-bucket-a-dynamodb-table-and-a-deployment-and-deletes-the-deployment-before-the-aws-resources.md). kro's alpha, feature-gated `kro.run/deletion-policy` annotation (Delete or Orphaned) applies whenever kro would remove a resource, and owner references defeat Orphaned. How it combines with ACK's own annotation is not documented in the pages read. Without `readyWhen`, a resource is ready once created and its CEL references resolve. [sources/research-gap-o3-gitops-provider-managed](../../sources/research-gap-o3-gitops-provider-managed.md) See [findings/crossplane-function-auto-ready-and-kro-readywhen-gate-on-the-provider-ready-condition-and-no-worked-example-of-crossplane-composing-ack-or-config-connector-was-found](../../findings/crossplane-function-auto-ready-and-kro-readywhen-gate-on-the-provider-ready-condition-and-no-worked-example-of-crossplane-composing-ack-or-config-connector-was-found.md).

## v0.10.0 fixes and the alpha deletion policy (o4 dossier)

kro v0.10.0 (2026-11-10) fixes Graph cleanup after partial apply failures, rejects duplicate RGD identities before adopting objects, and fails closed on schema changes, and pull request 1445 (merged 2026-10-29) adds an alpha per-resource `deletionPolicy` behind an off-by-default gate, see [findings/kro-v0-10-0-fixes-partial-apply-cleanup-and-duplicate-rgd-identities-and-pull-request-1445-adds-an-alpha-deletion-policy-behind-an-off-by-default-gate](../../findings/kro-v0-10-0-fixes-partial-apply-cleanup-and-duplicate-rgd-identities-and-pull-request-1445-adds-an-alpha-deletion-policy-behind-an-off-by-default-gate.md). [sources/research-gap-o4-config-connector-ack](../../sources/research-gap-o4-config-connector-ack.md)
