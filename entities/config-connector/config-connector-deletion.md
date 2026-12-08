---
title: "Config Connector: Deletion and acquisition"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/config-connector]]"
sources:
  - id: research-idempotency
    hash: 4704ffd77903
    ingested: 2026-11-25
  - id: research-finalizers
    hash: ca11dffc241e
    ingested: 2026-11-25
  - id: research-owner-references-and-garbage-collection
    hash: bd4cc1219f2d
    ingested: 2026-11-25
  - id: research-managed-resource
    hash: 09ca2f9dcdc6
    ingested: 2026-11-25
  - id: research-gap-g1-leaked-resources-adoption
    hash: 472b18eb451a
    ingested: 2026-11-26
  - id: research-gap-o4-config-connector-ack
    hash: c0d708f1d445
    ingested: 2026-11-26
---

# Config Connector: Deletion and acquisition

## Idempotent create by acquisition

The managing-and-deleting-resources page says that if a resource does not exist Config Connector creates it, and if a resource with the same name already exists in the organization, project, or folder it acquires and manages it. Resources with service-generated IDs can be acquired only through the `resourceID` field. Deleting the Kubernetes object deletes the cloud resource unless `cnrm.cloud.google.com/deletion-policy: abandon` is set. The dossier read only this page for Config Connector. [sources/research-idempotency](../../sources/research-idempotency.md) See [examples/config-connector-acquires-an-existing-google-cloud-resource-by-name](../../examples/config-connector-acquires-an-existing-google-cloud-resource-by-name.md) and [findings/adopt-or-create-can-take-over-a-look-alike-resource](../../findings/adopt-or-create-can-take-over-a-look-alike-resource.md).

## Deletion policy and finalizer behavior

Deleting a Config Connector object deletes the Google Cloud resource by default. The annotation `cnrm.cloud.google.com/deletion-policy: abandon` keeps the resource, and it must be applied before the manifest is deleted. The official page does not discuss finalizers. Source shows `cnrm.cloud.google.com/finalizer` and a second `cnrm.cloud.google.com/deletion-defender` finalizer, see [findings/ack-config-connector-and-kro-each-name-their-finalizers-differently-and-remove-them-only-after-cleanup](../../findings/ack-config-connector-and-kro-each-name-their-finalizers-differently-and-remove-them-only-after-cleanup.md) and [findings/config-connector-has-a-second-deletion-defender-finalizer-and-removes-both-finalizers-with-an-abandon-setting-when-its-crd-is-uninstalled](../../findings/config-connector-has-a-second-deletion-defender-finalizer-and-removes-both-finalizers-with-an-abandon-setting-when-its-crd-is-uninstalled.md). A consultancy blog reports that the finalizer deletes a resource that production uses, and that deleting the GKE cluster stops the controller and orphans cloud resources that keep billing. [sources/research-finalizers](../../sources/research-finalizers.md) See [findings/deleting-the-cluster-first-orphans-cloud-resources-because-the-controller-is-gone](../../findings/deleting-the-cluster-first-orphans-cloud-resources-because-the-controller-is-gone.md) and [examples/crossplane-ack-and-config-connector-delete-the-cloud-resource-before-the-kubernetes-object](../../examples/crossplane-ack-and-config-connector-delete-the-cloud-resource-before-the-kubernetes-object.md).

## Abandon policy versus owner references

Deleting a Config Connector object deletes the real Google Cloud resource by default, and the annotation `cnrm.cloud.google.com/deletion-policy: abandon` keeps it. The page shows Kubernetes delete semantics reaching an external system through finalizer-style controller handling and not through owner references. [sources/research-owner-references-and-garbage-collection](../../sources/research-owner-references-and-garbage-collection.md) See [comparisons/how-tools-garbage-collect-owner-references-inventory-and-finalizers](../../comparisons/how-tools-garbage-collect-owner-references-inventory-and-finalizers.md).

## Acquire by name and the abandon annotation

Config Connector acquires an existing Google Cloud resource when the manifest name or ID matches it, so import is implicit and not flagged. Deleting the Kubernetes object deletes the cloud resource by default, and the annotation `cnrm.cloud.google.com/deletion-policy: abandon` must be set before deletion to keep it. The dossier read this page through a summarized fetch and found nothing on conflict handling when two objects target the same cloud resource. [sources/research-managed-resource](../../sources/research-managed-resource.md) See [comparisons/observe-only-and-keep-controls-across-crossplane-config-connector-and-ack](../../comparisons/observe-only-and-keep-controls-across-crossplane-config-connector-and-ack.md).

## Acquisition side effects and a failed create in the leaked-resources dossier

The dossier adds two dated Config Connector reports. Issue 14236 (2026-10-21, v1.117.0, open) says acquiring an existing StorageBucket removed its CSEK `FullyRestricted` enforcement config because the CRD has no field for it, a reporter claim not confirmed by maintainers in the text read ([examples/config-connector-issue-14236-acquiring-an-existing-storage-bucket-removed-its-encryption-enforcement-config](../../examples/config-connector-issue-14236-acquiring-an-existing-storage-bucket-removed-its-encryption-enforcement-config.md)). Issue 648 (2022, v1.76.0) shows a MonitoringAlertPolicy created on every reconcile although the create returned HTTP 400, which a Config Connector engineer attributed to the GCP API ([examples/config-connector-issue-648-an-alert-policy-was-created-on-every-reconcile-although-the-create-returned-http-400](../../examples/config-connector-issue-648-an-alert-policy-was-created-on-every-reconcile-although-the-create-returned-http-400.md)). Issue 12740 (open) proposes that server-generated-ID resources fail terminally instead of being re-created, and issue 13840 shows a 409 when the server-generated ID was not set. See [findings/acquiring-an-existing-cloud-resource-can-strip-settings-the-custom-resource-definition-does-not-model](../../findings/acquiring-an-existing-cloud-resource-can-strip-settings-the-custom-resource-definition-does-not-model.md). [sources/research-gap-g1-leaked-resources-adoption](../../sources/research-gap-g1-leaked-resources-adoption.md)

## Install modes, deletion policy, and known issues (o4 dossier)

The 2026-11-26 o4 dossier replaces the earlier "dossier did not confirm namespaced versus cluster mode details or deletion policies" statements in this page. Namespaced mode is the default in the operator CRD and Google's recommendation, it needs one `ConfigConnectorContext` per namespace, and cluster mode takes exactly one of `googleServiceAccount` or `credentialSecretName`, see [findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential](../../findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential.md). The deletion policy has two constants in source, `delete` and `abandon`, and only `abandon` changes the path, with the Terraform-based controller path unverified, see [findings/config-connector-deletion-policy-has-two-source-values-and-only-abandon-changes-the-delete-path-and-the-terraform-based-controller-path-is-unverified](../../findings/config-connector-deletion-policy-has-two-source-values-and-only-abandon-changes-the-delete-path-and-the-terraform-based-controller-path-is-unverified.md). A Google design document describes a child stuck on `DependencyNotFound` after its parent was deleted first, and no read documentation describes ordered teardown, see [findings/a-config-connector-design-document-says-a-child-whose-parent-was-deleted-first-sticks-on-dependencynotfound-and-no-read-documentation-describes-ordered-teardown](../../findings/a-config-connector-design-document-says-a-child-whose-parent-was-deleted-first-sticks-on-dependencynotfound-and-no-read-documentation-describes-ordered-teardown.md). Known issues for versions 1.132.0 to 1.134.1 are in [findings/config-connector-known-issues-record-a-webhook-tls-race-before-1-134-1-and-direct-reconciler-regressions-in-1-132-0-and-1-134-0](../../findings/config-connector-known-issues-record-a-webhook-tls-race-before-1-134-1-and-direct-reconciler-regressions-in-1-132-0-and-1-134-0.md), and the GKE add-on lag is in [findings/the-gke-config-connector-add-on-can-lag-the-latest-release-by-12-months-or-more-and-google-discourages-it-for-production](../../findings/the-gke-config-connector-add-on-can-lag-the-latest-release-by-12-months-or-more-and-google-discourages-it-for-production.md). Open issues 534, 479, and 2894 are reporter claims, see [examples/config-connector-issue-534-deleting-a-bigquerydataset-before-its-tables-left-both-in-failure-and-the-issue-has-been-open-since-2021](../../examples/config-connector-issue-534-deleting-a-bigquerydataset-before-its-tables-left-both-in-failure-and-the-issue-has-been-open-since-2021.md), [examples/config-connector-issue-479-a-containernodepool-delete-stuck-after-a-quota-error-on-kcc-1-46-0](../../examples/config-connector-issue-479-a-containernodepool-delete-stuck-after-a-quota-error-on-kcc-1-46-0.md), and [examples/config-connector-issue-2894-a-reporter-says-kcc-lacks-terraform-s-dependency-graph-and-owner-reference-cleanup-left-ghost-tag-bindings](../../examples/config-connector-issue-2894-a-reporter-says-kcc-lacks-terraform-s-dependency-graph-and-owner-reference-cleanup-left-ghost-tag-bindings.md). Direct comparison with Crossplane: [findings/no-neutral-comparison-of-config-connector-and-crossplane-was-found-so-the-evidence-is-two-vendor-positions](../../findings/no-neutral-comparison-of-config-connector-and-crossplane-was-found-so-the-evidence-is-two-vendor-positions.md). [sources/research-gap-o4-config-connector-ack](../../sources/research-gap-o4-config-connector-ack.md)
