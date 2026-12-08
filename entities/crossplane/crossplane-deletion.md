---
title: "Crossplane: Deletion and ownership"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/crossplane]]"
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
  - id: research-owner-references-and-garbage-collection
    hash: bd4cc1219f2d
    ingested: 2026-11-25
  - id: research-managed-resource
    hash: 09ca2f9dcdc6
    ingested: 2026-11-25
  - id: research-pitfalls-and-case-studies
    hash: 9407913c2448
    ingested: 2026-11-25
---

# Crossplane: Deletion and ownership

## Finalizers, deletion policy, and teardown ordering

A managed resource holds a finalizer until the external resource is fully gone, and `deletionPolicy` is Delete by default, with Orphan keeping the cloud resource. Enabled `managementPolicies` interact with `deletionPolicy` on legacy managed resources through a combining resolver (correction recorded 2026-11-26, see below). Issue 7801 describes a failure in which, on namespace deletion, a credentials Secret without a finalizer disappears before managed resources finish cleanup and leaves them stuck Terminating. Its resolution was not confirmed. [sources/research-finalizers](../../sources/research-finalizers.md) As of 2026-11-26 the issue is still open with no maintainer reply and no linked fix, while ProviderConfig protection merged on 2026-09-08, see [findings/crossplane-protects-providerconfigs-while-managed-resources-terminate-but-the-credentials-secret-behind-them-is-still-unprotected](../../findings/crossplane-protects-providerconfigs-while-managed-resources-terminate-but-the-credentials-secret-behind-them-is-still-unprotected.md). [sources/research-gap-m1-finalizers](../../sources/research-gap-m1-finalizers.md) See [examples/crossplane-ack-and-config-connector-delete-the-cloud-resource-before-the-kubernetes-object](../../examples/crossplane-ack-and-config-connector-delete-the-cloud-resource-before-the-kubernetes-object.md), [findings/a-credentials-secret-without-a-finalizer-can-vanish-before-managed-resources-finish-cleanup](../../findings/a-credentials-secret-without-a-finalizer-can-vanish-before-managed-resources-finish-cleanup.md), and [decisions/protect-shared-credentials-with-finalizers-caching-or-ordered-teardown](../../decisions/protect-shared-credentials-with-finalizers-caching-or-ordered-teardown.md).

## Owner references and composite deletion policy

Composed resources carry owner references to their composite resource. The composite deletion policy is Background by default, with Foreground and Pipeline as options for ordered teardown, and a composed resource that a function stops returning is deleted. Claims order deletion through `compositeDeletePolicy` because the composite has no owner reference to the claim. Issue 6084 on per-resource deletion behavior was closed as stale in April 2025. [sources/research-owner-references-and-garbage-collection](../../sources/research-owner-references-and-garbage-collection.md) See [examples/crossplane-foreground-and-pipeline-deletion-policies-order-composed-resource-teardown](../../examples/crossplane-foreground-and-pipeline-deletion-policies-order-composed-resource-teardown.md) and [decisions/choose-foreground-or-a-pipeline-policy-for-ordered-composite-teardown](../../decisions/choose-foreground-or-a-pipeline-policy-for-ordered-composite-teardown.md).

## Managed resource management policies, usages, and scale

The managed resource dossier adds the operating details of Crossplane's lowest layer. `spec.managementPolicies` lists the permitted verbs (Observe, Create, Update, Delete, LateInitialize, or `*`), so import, read-only reference, orphan-on-delete, and pause are all one field, and the import recipe sets the external-name annotation and Observe before promoting to `["*"]`. Usages block deletion of a resource that is in use, which gives deletion ordering and accidental-deletion protection. Crossplane v2 represents each managed resource type as a ManagedResourceDefinition and activates only the needed ones through activation policies, which answers the CRD-count scale problem. Self-reported adopters range from thousands of managed resources to Akamai's reported 200,000. [sources/research-managed-resource](../../sources/research-managed-resource.md) See [concepts/managed-resource](../../concepts/managed-resource.md), [examples/crossplane-import-of-an-existing-gcp-database-observes-first-then-takes-control](../../examples/crossplane-import-of-an-existing-gcp-database-observes-first-then-takes-control.md), [examples/crossplane-usages-order-deletion-and-guard-against-accidental-removal](../../examples/crossplane-usages-order-deletion-and-guard-against-accidental-removal.md), [examples/crossplane-managed-resource-activation-policies-install-only-the-resource-types-a-cluster-needs](../../examples/crossplane-managed-resource-activation-policies-install-only-the-resource-types-a-cluster-needs.md), [examples/crossplane-adopters-report-managed-resource-counts-from-thousands-to-two-hundred-thousand](../../examples/crossplane-adopters-report-managed-resource-counts-from-thousands-to-two-hundred-thousand.md), and [findings/synced-false-with-ready-true-is-a-silent-failure-where-drift-correction-stops](../../findings/synced-false-with-ready-true-is-a-silent-failure-where-drift-correction-stops.md).

## Deletion and drift guard rails in the pitfalls dossier

The pitfalls dossier, reading the v1.20 managed resources page, records that `deletionPolicy` defaults to Delete and removes the cloud resource, that Orphan leaves it, and that `managementPolicies` (beta) override `deletionPolicy` when set. It adds that `forProvider` is the source of truth so console edits are reverted, `initProvider` holds create-only values such as an autoscaled `desiredSize`, immutable-field edits are not applied, and a paused resource cannot be deleted. The external-create annotations detect leaked creates, and the provider waits for a human instead of risking duplicates. Crossplane issue 5283 shows that `deletionPolicy` was announced as deprecated around v1.12 but never formally deprecated, and it was still open when read. The page is flagged as older than v2.5. See [findings/a-paused-crossplane-resource-cannot-be-deleted-until-it-is-unpaused](../../findings/a-paused-crossplane-resource-cannot-be-deleted-until-it-is-unpaused.md), [concepts/pitfalls-and-case-studies](../../concepts/pitfalls-and-case-studies.md), and [sources/research-pitfalls-and-case-studies](../../sources/research-pitfalls-and-case-studies.md). URLs: https://docs.crossplane.io/v1.20/concepts/managed-resources/ and https://github.com/crossplane/crossplane/issues/5283.

## Namespace deletion and the owner-reference cascade

The v2.5 docs say a managed resource stays until the external resource is fully deleted, and that uninstalling out of order can leave cloud resources running. Namespace deletion with the provider absent is not documented; a managed resource staying Terminating and holding its namespace is an inference and is unverified. Two open reports describe the neighboring case with the provider running: [examples/crossplane-issue-7801-asks-how-to-protect-provider-credentials-during-namespace-deletion-and-is-open-with-no-maintainer-reply](../../examples/crossplane-issue-7801-asks-how-to-protect-provider-credentials-during-namespace-deletion-and-is-open-with-no-maintainer-reply.md) and [examples/crossplane-runtime-issue-1150-reports-a-rejected-providerconfigusage-create-in-a-terminating-namespace-blocking-managed-resource-deletion-for-hours](../../examples/crossplane-runtime-issue-1150-reports-a-rejected-providerconfigusage-create-in-a-terminating-namespace-blocking-managed-resource-deletion-for-hours.md). How `managementPolicies` interact with the cascade is not stated in the docs. [sources/research-gap-m2-ownership-gc](../../sources/research-gap-m2-ownership-gc.md)
