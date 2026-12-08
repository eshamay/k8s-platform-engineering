---
title: "Flux: Apply, ordering and status"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/flux]]"
sources:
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
  - id: research-admission-webhooks-and-cel
    hash: c04dbed76ad9
    ingested: 2026-11-25
  - id: research-conditions
    hash: 97b224c63502
    ingested: 2026-11-25
  - id: research-composition
    hash: f57d89652816
    ingested: 2026-11-25
  - id: research-gap-g3-flux-ssa-helm
    hash: e825557fc5c4
    ingested: 2026-11-26
  - id: research-gap-m3-status-conditions
    hash: 07099fedb0c0
    ingested: 2026-11-26
  - id: research-gap-m4-ssa-conflict-policy
    hash: 28e595eae3e0
    ingested: 2026-11-26
---

# Flux: Apply, ordering and status

## Ordering around CRDs and discovery

The Kustomization API orders work with `.spec.dependsOn`, `.spec.healthChecks`, and `.spec.wait`. The documented pattern puts CRD-providing controllers in one Kustomization and the custom resources in another that depends on it, so the dependent is applied only after the referred Kustomizations are ready. Health checks reference resources by apiVersion and kind, so they also depend on discovery. [sources/research-gvk-and-gvr](../../sources/research-gvk-and-gvr.md) See [comparisons/missing-crd-handling-flux-versus-argo-cd](../../comparisons/missing-crd-handling-flux-versus-argo-cd.md), [examples/servicemonitor-no-matches-for-kind-in-helm-and-argo-cd](../../examples/servicemonitor-no-matches-for-kind-in-helm-and-argo-cd.md), and [findings/custom-resources-applied-before-their-crd-exists](../../findings/custom-resources-applied-before-their-crd-exists.md).

## CRD policies in HelmRelease

A HelmRelease has `spec.install.crds` and `spec.upgrade.crds` with Skip, Create (the default), and CreateReplace policies, because Helm has no native support for upgrading or deleting CRDs. CreateReplace updates existing CRDs but does not delete removed ones, and `dependsOn` should order CRD-providing releases first. [sources/research-custom-resource-definition](../../sources/research-custom-resource-definition.md) See [examples/flux-helmrelease-crd-policies-createreplace-and-dependson](../../examples/flux-helmrelease-crd-policies-createreplace-and-dependson.md) and [findings/helm-does-not-upgrade-or-delete-crds](../../findings/helm-does-not-upgrade-or-delete-crds.md).

## Status and readiness semantics

Flux HelmRelease status carries the conditions `Ready`, `Reconciling`, `Stalled`, `Released`, and `TestSuccess`, plus `observedGeneration`, failure counters, last-attempted revision, config digest, and release action, `lastHandledReconcileAt`, and a pointer to the generated HelmChart. `Reconciling=True` is normal progress, and an `observedGeneration` below `metadata.generation` means a spec change is pending. Flux relies on kstatus to judge dependency readiness, and it added CEL-based custom health checks for Cluster API after kstatus stopped fitting. [sources/research-spec-status-split](../../sources/research-spec-status-split.md) See [examples/flux-helmrelease-status-records-attempts-and-health](../../examples/flux-helmrelease-status-records-attempts-and-health.md), [examples/cluster-api-readiness-gates-flux-dependents](../../examples/cluster-api-readiness-gates-flux-dependents.md), and [entities/kstatus](../kstatus.md).

## Server-side apply and field ownership

kustomize-controller applies with server-side apply and runs a server-side dry-run on each interval. Its controls are the `kustomize.toolkit.fluxcd.io/ssa` annotation (`Override`, `Merge`, `IfNotPresent`, `Ignore`), the `force` annotation for immutable-field changes, `.spec.ignore` rules with Strip and Adopt semantics, and the `flux-client-side-apply` manager name that preserves kubectl edits. Moving from client-side apply in Flux 0.17 to server-side apply in 0.18 left removed fields in the cluster, and a stale manager that co-owns a list entry key can make the dry-run fail every reconcile. Issue 1722 was closed through PR 1747 with the opt-in flag `--override-manager-before-dry-run`, which first shipped in kustomize-controller v1.10.0 (2026-10-24) and is bundled in Flux v2.10.0 (2026-10-26). It is a separate list from `--override-manager`, which still takes over the named managers only after a successful dry-run. The new flag transfers all fields of the named managers before the dry-run, prunes fields missing from the source, is not reverted if the apply fails, matches names exactly, and leaves the default managers on the post-dry-run path. The documentation says to use it only to recover stuck objects and to remove it afterwards. Correction: earlier text here said the final semantics were not verified. [sources/research-server-side-apply-and-field-ownership](../../sources/research-server-side-apply-and-field-ownership.md) [sources/research-gap-g3-flux-ssa-helm](../../sources/research-gap-g3-flux-ssa-helm.md) See [decisions/keep-flux-pre-dry-run-takeover-in-a-separate-opt-in-list-instead-of-extending-override-manager](../../decisions/keep-flux-pre-dry-run-takeover-in-a-separate-opt-in-list-instead-of-extending-override-manager.md), [examples/flux-issue-1722-a-stale-legacy-manager-wedges-the-dry-run-until-the-v1-10-0-pre-dry-run-flag](../../examples/flux-issue-1722-a-stale-legacy-manager-wedges-the-dry-run-until-the-v1-10-0-pre-dry-run-flag.md), [findings/flux-documents-its-override-manager-flags-on-the-controller-options-page-and-not-on-the-kustomization-spec-page](../../findings/flux-documents-its-override-manager-flags-on-the-controller-options-page-and-not-on-the-kustomization-spec-page.md), [examples/flux-ssa-annotations-and-ignore-rules-share-fields-with-other-controllers](../../examples/flux-ssa-annotations-and-ignore-rules-share-fields-with-other-controllers.md), [examples/flux-migration-from-client-side-apply-strands-removed-fields](../../examples/flux-migration-from-client-side-apply-strands-removed-fields.md), and [findings/a-stale-manager-owning-a-list-entry-key-breaks-the-dry-run-after-removal](../../findings/a-stale-manager-owning-a-list-entry-key-breaks-the-dry-run-after-removal.md).

## Admission webhooks and dry-run

kustomize-controller applies with a server-side dry-run first, so a webhook that does not declare `sideEffects` of `None` or `NoneOnDryRun` makes reconciliation fail with "admission webhook does not support dry run". The cheatsheet says to fix the webhook configuration, not Flux, and it also covers the five-minute health-check timeout and `disableWait`. [sources/research-admission-webhooks-and-cel](../../sources/research-admission-webhooks-and-cel.md) See [examples/flux-dry-run-fails-against-webhooks-without-dry-run-support](../../examples/flux-dry-run-fails-against-webhooks-without-dry-run-support.md) and [findings/webhooks-without-sideeffects-declared-break-dry-run-clients](../../findings/webhooks-without-sideeffects-declared-break-dry-run-clients.md).

## Conditions and health checks

Flux's kustomize-controller reports `Ready`, `Reconciling`, and `Stalled` plus `observedGeneration`. It waits for applied resources to become healthy before marking a Kustomization `Ready`, which unblocks Kustomizations that `dependsOn` it. Compatible custom resources are judged through kstatus, and for kinds that do not follow kstatus, `healthCheckExprs` supplies CEL expressions. Flux added CEL checks for Cluster API resources after kstatus misjudged new objects. The dossier read only the first 100 KB of the Kustomization page. [sources/research-conditions](../../sources/research-conditions.md) See [concepts/conditions](../../concepts/conditions.md), [findings/premature-readiness-in-kstatus-based-tools](../../findings/premature-readiness-in-kstatus-based-tools.md), and [examples/flux-dependson-and-health-checks-gate-rollout](../../examples/flux-dependson-and-health-checks-gate-rollout.md).

## Ordering and pruning of manifest sets in the Compositions dossier

The Compositions dossier presents Flux as handling ordering, health, and garbage collection at the level of whole manifest sets, without defining a new API. `dependsOn` applies a Kustomization only after the referenced ones are Ready, `healthChecks`, `wait`, and CEL `healthCheckExprs` define readiness (a wrong CEL expression stalls until timeout), and `prune: true` garbage-collects objects removed from Git with a deletion policy for composed children that should be orphaned or retained. [sources/research-composition](../../sources/research-composition.md) See [examples/flux-dependson-and-health-checks-gate-rollout](../../examples/flux-dependson-and-health-checks-gate-rollout.md) and [comparisons/ordering-models-flux-argo-cd-kro-crossplane](../../comparisons/ordering-models-flux-argo-cd-kro-crossplane.md).

## Condition and generation practice in the m3 dossier

Flux's condition setter stamps the current generation on every condition, its Kustomization status also keeps a top-level `observedGeneration`, and it mixes abnormal-true `Stalled` and `Reconciling` with a positive `Ready`. [sources/research-gap-m3-status-conditions](../../sources/research-gap-m3-status-conditions.md) See [examples/flux-stamps-the-current-generation-on-every-condition-and-also-keeps-a-top-level-observedgeneration](../../examples/flux-stamps-the-current-generation-on-every-condition-and-also-keeps-a-top-level-observedgeneration.md) and [entities/kstatus](../kstatus.md).

## helm-controller and kustomize-controller takeover order (m4 dossier)

The two controllers order the field-manager takeover differently. helm-controller's `--override-manager` (v1.5.0, 2026-02-20) patches `managedFields` on the live objects before its server-side dry-run diff, while kustomize-controller's `--override-manager` acts only after a successful dry-run and its `--override-manager-before-dry-run` flag (v1.10.0) is the documented recovery for objects whose dry-run fails. No helm-controller counterpart to the recovery flag was found, and helm-controller always forces conflicts under server-side apply. Flux's Strip and Adopt rules are confirmed by the kustomize-controller specification, which also says changes to ignored fields alone do not trigger a reconciliation. [sources/research-gap-m4-ssa-conflict-policy](../../sources/research-gap-m4-ssa-conflict-policy.md) See [findings/helm-controller-takes-over-override-manager-fields-before-its-dry-run-diff-the-reverse-of-kustomize-controller](../../findings/helm-controller-takes-over-override-manager-fields-before-its-dry-run-diff-the-reverse-of-kustomize-controller.md) and [decisions/force-conflicts-or-strip-or-adopt-when-two-controllers-co-own-a-field](../../decisions/force-conflicts-or-strip-or-adopt-when-two-controllers-co-own-a-field.md).
