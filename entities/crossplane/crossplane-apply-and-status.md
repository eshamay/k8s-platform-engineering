---
title: "Crossplane: Apply, status and admission"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/crossplane]]"
sources:
  - id: research-gap-b1-recheck-kro-crossplane
    hash: ccee0efa5bdd
    ingested: 2026-11-26
  - id: research-spec-status-split
    hash: 598e6132ea4f
    ingested: 2026-11-25
  - id: research-server-side-apply-and-field-ownership
    hash: 1f12c486354e
    ingested: 2026-11-25
  - id: research-conditions
    hash: 97b224c63502
    ingested: 2026-11-25
  - id: research-gap-m6-admission-crds
    hash: 7cac38f11490
    ingested: 2026-11-26
---

# Crossplane: Apply, status and admission

## Spec and status of composite resources

A composite resource's spec carries composition selection and pinning (`compositionRef`, `compositionSelector`, `compositionUpdatePolicy`, revision references) plus pause and poll-interval annotations. Its status reports `Synced` and `Ready`, so an operator can tell a broken platform from a resource that is still coming up. Issue 4094 showed a claim putting free text into the `Ready` condition's `reason`, fixed in v1.13. The dossier did not read Crossplane v2 function-pipeline status propagation. [sources/research-spec-status-split](../../sources/research-spec-status-split.md) See [examples/crossplane-xr-spec-pins-composition-and-status-reports-synced-and-ready](../../examples/crossplane-xr-spec-pins-composition-and-status-reports-synced-and-ready.md) and [findings/free-text-in-a-condition-reason-breaks-consumers](../../findings/free-text-in-a-condition-reason-breaks-consumers.md).

## Server-side apply

Crossplane uses server-side apply to sync claims to composite resources (behind `--enable-ssa-claims` in the v1.20 documentation, where it is alpha) and composite resources to composed resources when composition functions are used. Spec and metadata flow forward and status flows back, deleted fields and labels propagate downstream, and complex-field merging needs merge markers in the provider CRDs. The move to composition functions required a managed-fields migration, and issue 7453 on v2.3.1 is an unresolved claim that an external controller's forced field disappears, possibly because `managedFields` was hidden in the output. Crossplane v2 behavior may differ from the v1.20 page. [sources/research-server-side-apply-and-field-ownership](../../sources/research-server-side-apply-and-field-ownership.md) See [examples/crossplane-clears-managed-fields-when-migrating-to-composition-functions](../../examples/crossplane-clears-managed-fields-when-migrating-to-composition-functions.md) and [findings/managedfields-are-hidden-from-kubectl-output-by-default](../../findings/managedfields-are-hidden-from-kubectl-output-by-default.md).

## Admission behavior

Crossplane core ships one validating webhook, `crossplane-no-usages`, with failure policy Fail (settable to Ignore), and replaced its XRD and Composition webhooks with CEL validation. See [findings/crossplane-core-ships-one-fail-closed-usage-webhook-and-replaced-its-xrd-and-composition-webhooks-with-cel](../../findings/crossplane-core-ships-one-fail-closed-usage-webhook-and-replaced-its-xrd-and-composition-webhooks-with-cel.md) and [examples/crossplane-no-usages-webhook-blocks-deletes-of-resources-labelled-in-use](../../examples/crossplane-no-usages-webhook-blocks-deletes-of-resources-labelled-in-use.md). Correction note 2026-11-26: this section earlier said no primary material existed. [sources/research-gap-m6-admission-crds](../../sources/research-gap-m6-admission-crds.md)

## Conditions: Synced and Ready

Crossplane managed resources use `Ready` (reasons `Available`, `Creating`, `Unavailable`, `Deleting`) for whether the external resource is operational and `Synced` (reasons `ReconcileSuccess`, `ReconcileError`, `ReconcilePaused`) for whether the provider reconcile succeeded. Read together, `Synced=False` points to credentials, configuration, or provider problems, and `Ready=False` with `Synced=True` points to the cloud side. Upjet-based providers add `AsyncOperation`. The semantics are fixed by the framework, and provider-aws issue 2287 shows that a framework-level overwrite can leave `Synced=True` through a 60-minute update. The page read was v1.20, so Crossplane v2 behavior is unconfirmed. [sources/research-conditions](../../sources/research-conditions.md) See [examples/crossplane-synced-stays-true-through-a-sixty-minute-async-msk-update](../../examples/crossplane-synced-stays-true-through-a-sixty-minute-async-msk-update.md), [findings/a-summary-condition-can-stay-true-while-a-long-async-operation-is-running](../../findings/a-summary-condition-can-stay-true-while-a-long-async-operation-is-running.md), and [comparisons/provider-fixed-versus-author-defined-condition-semantics-crossplane-versus-kro](../../comparisons/provider-fixed-versus-author-defined-condition-semantics-crossplane-versus-kro.md).

## Source-code recheck of status, SSA, and scaling (2026-11-26)

Correction note: the paragraph on issue 2595 says the `--max-reconcile-rate` flag caps reconciles per second and that present defaults are unknown. In v2.5.0 source the flag is an alias for `--max-concurrent-reconciles`, a worker pool size with a default of 100, and the other defaults are a poll interval of 1 minute, a sync interval of 1 hour, and an XR circuit breaker with burst 100, refill 1.0 per second, and cooldown 5 minutes, see [findings/the-crossplane-v2-5-docs-describe-max-reconcile-rate-as-a-rate-but-source-treats-it-as-a-worker-pool-size-alias](../../findings/the-crossplane-v2-5-docs-describe-max-reconcile-rate-as-a-rate-but-source-treats-it-as-a-worker-pool-size-alias.md) and [findings/the-crossplane-xr-circuit-breaker-default-is-burst-100-in-v2-5-0-source-while-the-v2-1-0-notes-say-burst-50](../../findings/the-crossplane-xr-circuit-breaker-default-is-burst-100-in-v2-5-0-source-while-the-v2-1-0-notes-say-burst-50.md).

An XR is `Ready` only when functions set `READY_TRUE` for every composed resource or for the composite itself, see [findings/a-crossplane-composed-resource-counts-as-ready-only-when-the-function-sets-ready-true-so-unspecified-readiness-leaves-the-xr-creating](../../findings/a-crossplane-composed-resource-counts-as-ready-only-when-the-function-sets-ready-true-so-unspecified-readiness-leaves-the-xr-creating.md). XR conditions can replay stale values because status is written twice per pass, see [findings/crossplane-v2-5-0-writes-xr-status-twice-so-a-lagging-cache-can-replay-old-conditions](../../findings/crossplane-v2-5-0-writes-xr-status-twice-so-a-lagging-cache-can-replay-old-conditions.md). Open pull request 8080 targets that bug and not the asynchronous managed-resource `Synced` case, see [examples/crossplane-pull-request-8080-guards-the-xr-status-write-with-a-resource-version-to-stop-stale-condition-replay](../../examples/crossplane-pull-request-8080-guards-the-xr-status-write-with-a-resource-version-to-stop-stale-condition-replay.md). The composite reconciler applies references and status with force ownership under the field owner `apiextensions.crossplane.io/composite`, and composed resources use per-XR owners prefixed `apiextensions.crossplane.io/composed`. Issue 7453 stays reported, unreproduced, and open, see [examples/crossplane-pull-requests-7783-and-7787-say-fromstruct-drops-managedfields-on-the-composite-resource](../../examples/crossplane-pull-requests-7783-and-7787-say-fromstruct-drops-managedfields-on-the-composite-resource.md). [sources/research-gap-b1-recheck-kro-crossplane](../../sources/research-gap-b1-recheck-kro-crossplane.md)
