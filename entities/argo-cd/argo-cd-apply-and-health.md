---
title: "Argo CD: Apply, health and status"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/argo-cd]]"
sources:
  - id: research-gap-m2-ownership-gc
    hash: 62aafaded9c0
    ingested: 2026-11-26
  - id: research-gvk-and-gvr
    hash: 5c56bb1e05a8
    ingested: 2026-11-25
  - id: research-custom-resource-definition
    hash: 6c26f7f89147
    ingested: 2026-11-25
  - id: research-spec-status-split
    hash: 598e6132ea4f
    ingested: 2026-11-25
  - id: research-server-side-apply-and-field-ownership
    hash: 1f12c486354e
    ingested: 2026-11-25
  - id: research-conditions
    hash: 97b224c63502
    ingested: 2026-11-25
  - id: research-composition
    hash: f57d89652816
    ingested: 2026-11-25
  - id: research-gap-m3-status-conditions
    hash: 07099fedb0c0
    ingested: 2026-11-26
  - id: research-gap-m4-ssa-conflict-policy
    hash: 28e595eae3e0
    ingested: 2026-11-26
  - id: research-gap-m5-informers-caches
    hash: 1a6a4969c0c2
    ingested: 2026-11-26
  - id: research-gap-m6-admission-crds
    hash: 7cac38f11490
    ingested: 2026-11-26
---

# Argo CD: Apply, health and status

## Missing CRDs and sync waves

Argo CD users who hit "no matches for kind" when a Helm or GitOps deployment applies a custom resource before its CRD reach for sync waves and for skipping dry-run on missing resources. These Argo-specific details come from search-result titles only, because the pages could not be read, so treat them as unverified. How Argo CD's own resource tracking keys resources by GVK across API version changes was not established. [sources/research-gvk-and-gvr](../../sources/research-gvk-and-gvr.md) See [comparisons/missing-crd-handling-flux-versus-argo-cd](../../comparisons/missing-crd-handling-flux-versus-argo-cd.md) and [examples/servicemonitor-no-matches-for-kind-in-helm-and-argo-cd](../../examples/servicemonitor-no-matches-for-kind-in-helm-and-argo-cd.md).

## Large CRDs and client-side apply

The ApplicationSets CRD grew large enough that its `last-applied-configuration` annotation exceeded the 262,144-byte limit under client-side apply. The reported workarounds are the `ServerSideApply=true` sync option and, for Kustomize, `ClientSideApplyMigration=false`. [sources/research-custom-resource-definition](../../sources/research-custom-resource-definition.md) See [examples/argo-cd-applicationsets-crd-too-large-for-client-side-apply](../../examples/argo-cd-applicationsets-crd-too-large-for-client-side-apply.md) and [findings/large-crds-exceed-the-client-side-apply-annotation-limit](../../findings/large-crds-exceed-the-client-side-apply-annotation-limit.md).

## Health assessment from resource status

Argo CD derives health from `status`: built-in checks for core types and Lua scripts that read `obj.status` for CRDs, with results Healthy, Progressing, Degraded, or Suspended, and application health as the worst of the immediate children. Without a script, CRD health cannot be derived reliably. Argo CD maintainers also described comparing managed-field timestamps as a fragile workaround for ACK conditions that lack `observedGeneration`. Argo CD's own status semantics beyond health checks are summarized in the m3 section at the end of this page. [sources/research-spec-status-split](../../sources/research-spec-status-split.md) See [examples/argo-cd-rolls-up-child-health-with-lua-checks](../../examples/argo-cd-rolls-up-child-health-with-lua-checks.md) and [findings/missing-observedgeneration-hides-stale-status](../../findings/missing-observedgeneration-hides-stale-status.md).

## Server-side apply and Server-Side Diff

Argo CD applies with client-side `kubectl apply` by default. `ServerSideApply=true`, set per Application or per resource, runs `kubectl apply --server-side --force-conflicts` under the manager `argocd-controller`. `Replace=true` takes precedence over it and `Force=true` is ignored under it. A client-side apply migration feature moves ownership to Argo CD's manager, and adopting a namespace with `managedNamespaceMetadata` needs a prior upgrade to server-side apply. Applying and diffing are separate: Server-Side Diff (`ServerSideDiff=true`) avoids false OutOfSync caused by server defaults. SSA support arrived in Argo CD v2.5.0 according to one personal blog. Update 2026-11-26: the diff-strategies page now confirms that Server-Side Diff is "Stable (Since v3.1.0)" and is used automatically when the Server-Side Apply sync option is on, yet 20 or more Server-Side Diff issues remain open, and the sync-options page does not name `argocd-controller` as the manager. [sources/research-server-side-apply-and-field-ownership](../../sources/research-server-side-apply-and-field-ownership.md) [sources/research-gap-m4-ssa-conflict-policy](../../sources/research-gap-m4-ssa-conflict-policy.md) See [findings/argo-cd-documents-server-side-diff-as-stable-since-v3-1-0-while-the-issue-tracker-holds-many-open-bugs](../../findings/argo-cd-documents-server-side-diff-as-stable-since-v3-1-0-while-the-issue-tracker-holds-many-open-bugs.md). See [examples/argo-cd-server-side-diff-ends-false-out-of-sync-from-server-defaults](../../examples/argo-cd-server-side-diff-ends-false-out-of-sync-from-server-defaults.md), [findings/diff-is-not-apply-server-defaults-look-like-drift](../../findings/diff-is-not-apply-server-defaults-look-like-drift.md), and [comparisons/ssa-conflict-policy-across-tools](../../comparisons/ssa-conflict-policy-across-tools.md).

## Health from conditions

Argo CD assigns each resource Healthy, Progressing, Degraded, Suspended, Missing, or Unknown, takes the worst health among an application's immediate children, and needs custom Lua checks (`resource.customizations.health.<group>_<kind>`) for CRDs because status formats are not standardized. [sources/research-conditions](../../sources/research-conditions.md) See [examples/argo-cd-rolls-up-child-health-with-lua-checks](../../examples/argo-cd-rolls-up-child-health-with-lua-checks.md) and [concepts/conditions](../../concepts/conditions.md).

## Ordering and tuning for generated resources

Argo CD orders resources with hooks (PreSync, Sync, PostSync, SyncFail, Skip, PreDelete, PostDelete) and sync waves within a phase. A failed PreSync hook stops the sync, wave order is reversed during pruning, and `ttlSecondsAfterFinished` on hook Jobs is discouraged because Argo CD must read the Job outcome. Compared with kro, Argo CD ordering is explicit and annotation-based while kro's is inferred from data references. For Crossplane it needs annotation-based tracking, custom Lua health checks, and a higher Kubernetes client QPS, and for kro each templated resource needs a tracking-id annotation and an owner reference. [sources/research-composition](../../sources/research-composition.md) See [examples/argo-cd-sync-waves-order-crds-operators-and-workloads](../../examples/argo-cd-sync-waves-order-crds-operators-and-workloads.md) and [examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd](../../examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd.md).

## Resource tracking and prune propagation

Argo CD tracks the resources an Application owns with `application.resourceTrackingMethod`: `annotation` (default, `argocd.argoproj.io/tracking-id`), `annotation+label`, or `label`. In `annotation+label` the instance label is informational only and truncated at 63 characters, and label mode collides with other tools that write the same label. A tracking annotation that does not reference its own resource keeps the resource out of sync status and pruning. Pruned resources use foreground deletion by default, and `PrunePropagationPolicy` accepts background, foreground, and orphan. Docs were read from `master`, and the latest release was v3.6.3. [sources/research-gap-m2-ownership-gc](../../sources/research-gap-m2-ownership-gc.md) See [findings/argo-cd-tracks-resources-by-annotation-by-default-and-label-mode-truncates-and-collides-with-other-tools](../../findings/argo-cd-tracks-resources-by-annotation-by-default-and-label-mode-truncates-and-collides-with-other-tools.md) and [decisions/choose-an-argo-cd-resource-tracking-method-annotation-annotation-plus-label-or-label](../../decisions/choose-an-argo-cd-resource-tracking-method-annotation-annotation-plus-label-or-label.md).

## Status semantics beyond health in the m3 dossier

An Application has a sync status of Unknown, Synced, or OutOfSync. Its condition list holds typed entries with no status field, named by suffix (`Error`, `Warning`, `Info`): DeletionError, InvalidSpecError, ComparisonError, SyncError, UnknownError, SharedResourceWarning, RepeatedResourceWarning, ExcludedResourceWarning, and OrphanedResourceWarning. `reconciledAt` is the live timestamp and `observedAt` is deprecated. Resource tracking defaults to the `argocd.argoproj.io/tracking-id` annotation, and an annotation that does not reference the resource it sits on affects neither sync status nor pruning. For Config Connector, a shipped Lua script maps `UpToDate` to Healthy and `UpdateFailed` to Degraded. Argo CD's operation-state docs, sync-phase docs, and controller aggregation code were not read, so how per-resource sync status is aggregated stays open. [sources/research-gap-m3-status-conditions](../../sources/research-gap-m3-status-conditions.md) See [examples/argo-cd-s-config-connector-health-script-maps-uptodate-to-healthy-updatefailed-to-degraded-and-gates-on-observedgeneration](../../examples/argo-cd-s-config-connector-health-script-maps-uptodate-to-healthy-updatefailed-to-degraded-and-gates-on-observedgeneration.md) and [findings/kstatus-reads-only-the-top-level-observedgeneration-because-its-condition-struct-has-no-per-condition-field](../../findings/kstatus-reads-only-the-top-level-observedgeneration-because-its-condition-struct-has-no-per-condition-field.md).

## Resource identity in the m5 dossier

The tracking annotation and gitops-engine `ResourceKey` carry group, kind, namespace and name with no version, the cluster cache watches preferred versions, and live objects are converted to the manifest's version for comparison. See [examples/argo-cd-tracks-resources-by-group-kind-namespace-and-name-so-an-api-version-change-keeps-the-same-key](../../examples/argo-cd-tracks-resources-by-group-kind-namespace-and-name-so-an-api-version-change-keeps-the-same-key.md). [sources/research-gap-m5-informers-caches](../../sources/research-gap-m5-informers-caches.md)

## Admission behavior

No admission webhook configuration was found under the v3.6.3 manifests and charts paths, but that is a tree-path search with no file contents read, so it is UNVERIFIED. The sync-options document names the 262144-byte annotation limit as a client-side apply failure mode. See [findings/kro-and-ack-ship-no-admission-webhook-and-rely-on-crd-schema-and-cel-validation-and-no-argo-cd-webhook-was-found-in-a-tree-search-only](../../findings/kro-and-ack-ship-no-admission-webhook-and-rely-on-crd-schema-and-cel-validation-and-no-argo-cd-webhook-was-found-in-a-tree-search-only.md). [sources/research-gap-m6-admission-crds](../../sources/research-gap-m6-admission-crds.md)
