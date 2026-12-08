---
title: "Config Connector: Platforms and integrations"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/config-connector]]"
sources:
  - id: research-gitops-pull-based-delivery
    hash: 335ba8f50b2b
    ingested: 2026-11-25
  - id: research-composite-resource
    hash: 8640896d06b9
    ingested: 2026-11-25
  - id: research-composition
    hash: f57d89652816
    ingested: 2026-11-25
  - id: research-provider
    hash: 7e43edcd71be
    ingested: 2026-11-25
  - id: research-kro-and-abstraction-models
    hash: d43d3775cbbd
    ingested: 2026-11-25
  - id: research-gap-o3-gitops-provider-managed
    hash: 55252dbb507a
    ingested: 2026-11-26
---

# Config Connector: Platforms and integrations

## Role in platforms

The kro announcement uses Config Connector to build a self-service GKE cluster API. See [examples/self-service-gke-cluster-with-kro](../../examples/self-service-gke-cluster-with-kro.md). It is a [concepts/provider](../../concepts/provider.md) in the vocabulary of this wiki, and its objects are [concepts/managed-resource](../../concepts/managed-resource.md) instances.

## Credentials and GitOps role

Config Connector installs CRDs and controllers that reconcile Kubernetes objects into Google Cloud resources asynchronously, using the controller's own IAM service account instead of individual developers' identities. This centralizes cloud authorization behind Kubernetes RBAC, the same credential-concentration trade-off GitOps agents raise. The dossier did not read deletion or abandon behavior. [sources/research-gitops-pull-based-delivery](../../sources/research-gitops-pull-based-delivery.md) See [findings/blast-radius-and-privilege-centralization](../../findings/blast-radius-and-privilege-centralization.md) and [concepts/gitops-pull-based-delivery](../../concepts/gitops-pull-based-delivery.md).

## Leaf provider beneath composite layers

The composite resources dossier shows Config Connector as a leaf provider. The Google Cloud kro announcement describes a platform admin exposing a GKE cluster API whose underlying resources are Config Connector objects for the cluster, node pools, IAM service account and policy member, and policies, with only cluster name, node pool name, max nodes, location, and optional networks exposed to users. The dossier read none of Config Connector's own pages on readiness, deletion, or abandon semantics. [sources/research-composite-resource](../../sources/research-composite-resource.md) See [examples/self-service-gke-cluster-with-kro](../../examples/self-service-gke-cluster-with-kro.md) and [comparisons/helm-versus-kro-versus-crossplane-as-platform-abstraction-layers](../../comparisons/helm-versus-kro-versus-crossplane-as-platform-abstraction-layers.md).

## Permission model beneath compositions

Config Connector reconciles with its own service account identity, not the submitter's, so the right to create objects in a Config Connector namespace is effectively the right to change cloud resources. Google recommends tightly controlling who can create them, for example by applying them from a trusted repository. The dossier states this for Config Connector only and calls its extension to Crossplane and kro an inference. It also describes Config Connector as a managed-resource layer that compositions and kro graphs wrap, and says nothing about readiness or deletion-policy interplay when wrapped. [sources/research-composition](../../sources/research-composition.md) See [findings/blast-radius-and-privilege-centralization](../../findings/blast-radius-and-privilege-centralization.md).

## Provider behavior in the Providers dossier

The Providers dossier read the overview in full. Reconciliation runs as the Config Connector IAM service account, so creating the Kubernetes object is effectively permission to change cloud resources, see [findings/anyone-who-can-create-a-provider-managed-object-gets-the-controllers-cloud-permissions](../../findings/anyone-who-can-create-a-provider-managed-object-gets-the-controllers-cloud-permissions.md). Namespaced mode binds namespaces to separate service accounts and projects, see [examples/config-connector-namespaced-mode-maps-namespaces-to-projects-and-service-accounts](../../examples/config-connector-namespaced-mode-maps-namespaces-to-projects-and-service-accounts.md). Terraform and DCL controllers use a default 2-minute maximum backoff, and setting the `reconcile-interval-in-seconds` annotation to 0 disables drift correction. Deleting stateful resources such as Spanner instances can lose data, see [findings/deleting-stateful-resources-through-a-provider-can-lose-data](../../findings/deleting-stateful-resources-through-a-provider-can-lose-data.md). [sources/research-provider](../../sources/research-provider.md)

## Named as a kro-compatible leaf provider

The kro overview says kro works with any CRD and names ACK, Azure Service Operator, and Config Connector as examples, and the engineer's blog comparison says kro relies on them because it orchestrates only Kubernetes objects. The dossier read no primary Config Connector page. See [entities/kro](../kro.md) and [comparisons/crossplane-versus-kro-packaging-distribution-and-governance-according-to-an-engineers-blog](../../comparisons/crossplane-versus-kro-packaging-distribution-and-governance-according-to-an-engineers-blog.md). [sources/research-kro-and-abstraction-models](../../sources/research-kro-and-abstraction-models.md)

## Under a GitOps agent (o3 dossier)

Deleting the object deletes the Google Cloud resource by default, and `cnrm.cloud.google.com/deletion-policy: abandon` must be present before the delete, which is the documented default that Argo CD prune and Flux prune trigger as ordinary deletes. The `state-into-spec` default is `Absent` for resources created from 1.123.1 and earlier versions defaulted to `Merge`, and `Merge` populates unspecified fields that Config Sync and Argo CD treat as drift because both treat lists as atomic, see [findings/config-connector-state-into-spec-merge-populates-unspecified-fields-that-argo-cd-and-config-sync-treat-as-drift-and-absent-is-the-default-from-1-123-1](../../findings/config-connector-state-into-spec-merge-populates-unspecified-fields-that-argo-cd-and-config-sync-treat-as-drift-and-absent-is-the-default-from-1-123-1.md). Argo CD ships a built-in health script for the group, and issue 30164 shows a kind stuck in Progressing, see [findings/argo-cd-ships-built-in-lua-health-checks-for-config-connector-ack-crossplane-upbound-kro-and-cluster-api-kinds-and-an-unhealthy-provider-object-blocks-later-sync-waves](../../findings/argo-cd-ships-built-in-lua-health-checks-for-config-connector-ack-crossplane-upbound-kro-and-cluster-api-kinds-and-an-unhealthy-provider-object-blocks-later-sync-waves.md) and [examples/argo-cd-issue-30164-config-connector-customize-kinds-stayed-progressing-because-the-health-script-did-not-handle-status-healthy](../../examples/argo-cd-issue-30164-config-connector-customize-kinds-stayed-progressing-because-the-health-script-did-not-handle-status-healthy.md). Issue 837 is a SECONDARY-ONLY report of Argo CD 2.7.6 replacing DNSRecordSet objects, see [examples/config-connector-issue-837-argo-cd-2-7-6-kept-replacing-dnsrecordset-objects-until-the-default-annotations-were-added-explicitly](../../examples/config-connector-issue-837-argo-cd-2-7-6-kept-replacing-dnsrecordset-objects-until-the-default-annotations-were-added-explicitly.md). Flux has no Config Connector entry in its CEL cheatsheet, see [findings/flux-judges-provider-managed-resources-through-kstatus-or-cel-health-check-expressions-and-its-cel-cheatsheet-lists-crossplane-but-not-config-connector-or-ack](../../findings/flux-judges-provider-managed-resources-through-kstatus-or-cel-health-check-expressions-and-its-cel-cheatsheet-lists-crossplane-but-not-config-connector-or-ack.md). No test prunes a Config Connector object end to end under either agent. [sources/research-gap-o3-gitops-provider-managed](../../sources/research-gap-o3-gitops-provider-managed.md)
