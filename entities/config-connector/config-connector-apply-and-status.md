---
title: "Config Connector: Apply, status and admission"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/config-connector]]"
sources:
  - id: research-spec-status-split
    hash: 598e6132ea4f
    ingested: 2026-11-25
  - id: research-conditions
    hash: 97b224c63502
    ingested: 2026-11-25
  - id: research-gap-m3-status-conditions
    hash: 07099fedb0c0
    ingested: 2026-11-26
  - id: research-gap-m4-ssa-conflict-policy
    hash: 28e595eae3e0
    ingested: 2026-11-26
  - id: research-gap-m6-admission-crds
    hash: 7cac38f11490
    ingested: 2026-11-26
---

# Config Connector: Apply, status and admission

## Status semantics

The spec and status dossier fetched no primary source on Config Connector, so its condition vocabulary and `observedGeneration` behavior were unknown then. They are now read from source: see the Conditions section and the m3 section at the end of this page. [sources/research-spec-status-split](../../sources/research-spec-status-split.md)

## Conditions

Config Connector uses a single `Ready` condition: `False` with reason `Updating` while it calls Google APIs (the message names the first changed field), `True` with reason `UpToDate`, and `False` with reason `UpdateFailed` carrying the error. Correction note: this section previously said `UpdateFailure` and "the message names the first changed field", both taken from the design document. The shipped code uses `UpdateFailed`, and the first-field-path message and the operation-ID reason are not in code. [sources/research-conditions](../../sources/research-conditions.md) See [examples/config-connector-ready-condition-moves-through-updating-uptodate-and-updatefailure](../../examples/config-connector-ready-condition-moves-through-updating-uptodate-and-updatefailure.md) and [concepts/conditions](../../concepts/conditions.md).

## Status semantics read from source in the m3 dossier

The docs say `status` is read-only and that the `Ready` condition conveys readiness plus error or information through its reason and message, and important changes also appear as Kubernetes events. The lifecycle handler replaces the whole conditions list with one `Ready` entry and keeps `lastTransitionTime` unless the status value changes. Shipped reasons include `Updating`, `UpToDate`, `UpdateFailed`, `DependencyNotReady`, `DependencyNotFound`, `DependencyInvalid`, `ManagementConflict`, and `Unmanaged`. The docs label these as event types, but the same strings are used as `Ready` reasons in code. A top-level `status.observedGeneration` is written on every status update, and the per-condition line is commented out with a TODO. [sources/research-gap-m3-status-conditions](../../sources/research-gap-m3-status-conditions.md) See [findings/config-connector-shipped-updatefailed-with-a-single-ready-condition-and-the-first-field-path-message-and-operation-id-reason-are-not-in-code](../../findings/config-connector-shipped-updatefailed-with-a-single-ready-condition-and-the-first-field-path-message-and-operation-id-reason-are-not-in-code.md), [examples/config-connector-direct-controllers-write-a-top-level-observedgeneration-and-leave-the-per-condition-line-commented-out](../../examples/config-connector-direct-controllers-write-a-top-level-observedgeneration-and-leave-the-per-condition-line-commented-out.md), and [examples/argo-cd-s-config-connector-health-script-maps-uptodate-to-healthy-updatefailed-to-degraded-and-gates-on-observedgeneration](../../examples/argo-cd-s-config-connector-health-script-maps-uptodate-to-healthy-updatefailed-to-degraded-and-gates-on-observedgeneration.md).

## Server-side apply and field managers (m4 dossier)

Config Connector does not apply with server-side apply. Its lifecycle handler writes with `Update` and `Status().Update` under the field owner `cnrm-controller-manager`, skips entries from that manager when it computes the spec fields owned by others, and so reads fields set by a GitOps tool as user intent. A helper sends a tiny server-side apply patch under the manager `supports-ssa` only to create `managedFields` metadata. A repository collaborator's proposal, issue 11689 (closed 2026-10-04), says Argo CD needs server-side apply for the CRD bundle because of the annotation size limit. The public documentation page could not be read, so these statements come from source at commit 793f18c and from issues. The latest release read was v1.162.0, published 2026-11-23. [sources/research-gap-m4-ssa-conflict-policy](../../sources/research-gap-m4-ssa-conflict-policy.md) See [findings/config-connector-writes-with-update-under-cnrm-controller-manager-and-reads-other-managers-fields-as-user-intent](../../findings/config-connector-writes-with-update-under-cnrm-controller-manager-and-reads-other-managers-fields-as-user-intent.md) and [examples/config-connector-issue-11689-a-collaborator-proposal-says-argo-cd-needs-server-side-apply-for-config-connector-s-crds](../../examples/config-connector-issue-11689-a-collaborator-proposal-says-argo-cd-needs-server-side-apply-for-config-connector-s-crds.md).

## Admission and CRD footprint

Config Connector runs a separate webhook-manager with ten fail-closed handlers and an HPA of 2 to 20 replicas ([findings/config-connector-and-cluster-api-register-many-webhooks-and-every-one-uses-failure-policy-fail](../../findings/config-connector-and-cluster-api-register-many-webhooks-and-every-one-uses-failure-policy-fail.md)), and ships 883 CRD files, the largest 579,353 bytes ([findings/config-connector-ships-883-crd-files-and-the-largest-is-579-kb-because-it-has-one-crd-per-google-cloud-resource-kind](../../findings/config-connector-ships-883-crd-files-and-the-largest-is-579-kb-because-it-has-one-crd-per-google-cloud-resource-kind.md)). [sources/research-gap-m6-admission-crds](../../sources/research-gap-m6-admission-crds.md)
