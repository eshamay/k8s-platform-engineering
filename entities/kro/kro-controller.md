---
title: "kro (kube-resource-orchestrator): Controller, apply and drift"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/kro]]"
sources:
  - id: research-gap-b1-recheck-kro-crossplane
    hash: ccee0efa5bdd
    ingested: 2026-11-26
  - id: research-eventual-consistency-and-convergence
    hash: bb35eafbd239
    ingested: 2026-11-25
  - id: research-self-healing-and-drift-detection
    hash: 98edc2019c6b
    ingested: 2026-11-25
  - id: research-reconciliation-loop
    hash: df7d66206baf
    ingested: 2026-11-25
  - id: research-idempotency
    hash: 4704ffd77903
    ingested: 2026-11-25
  - id: research-gap-g3-kro
    hash: e8d7c5923d98
    ingested: 2026-11-26
  - id: research-gap-g1-named-adopters
    hash: 9f6a50098233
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
  - id: research-gap-m7-operators-idempotency
    hash: 6c986668a6dc
    ingested: 2026-11-26
---

# kro (kube-resource-orchestrator): Controller, apply and drift

## Controller tuning

kro handles all instances from one shared queue and first documented its tuning values in the unreleased "next" docs, and the released v0.10.0 page repeats them: one worker by default, exponential backoff of 200ms to 1000s with a token bucket of 10 per second and burst 100, client QPS 100 and burst 150, a 10-hour full resync, and 20 retries before an item is dropped. The built-in instance conditions are now documented at v0.10.0, see [entities/kro/kro-releases-and-adoption#released-version-v0100-the-graph-api-and-governance](kro-releases-and-adoption.md#released-version-v0100-the-graph-api-and-governance). [sources/research-eventual-consistency-and-convergence](../../sources/research-eventual-consistency-and-convergence.md) See [examples/kro-shared-queue-tunes-throughput](../../examples/kro-shared-queue-tunes-throughput.md).

## Drift resync and maturity

kro's dynamic controller resyncs all instances every 36,000 seconds (10 hours) to find drift, with `dynamicControllerConcurrentReconciles` defaulting to 1, and instances waiting on dependencies requeue with exponential backoff. An issue reporting that drift in managed resources was not reconciled was closed as completed on 2025-11-04 as a duplicate of issue 323, though the exact history is unverified, so check the version before relying on self-healing. [sources/research-self-healing-and-drift-detection](../../sources/research-self-healing-and-drift-detection.md) See [decisions/choosing-a-drift-check-interval-for-external-resources](../../decisions/choosing-a-drift-check-interval-for-external-resources.md) and [findings/immature-abstractions-in-the-control-plane-ecosystem](../../findings/immature-abstractions-in-the-control-plane-ecosystem.md).

## Server-side apply coverage gap

Correction note, 2026-11-26: the earlier server-side apply dossier could not read kro's documentation, so this page used to make no claim about how kro sets field managers or forces conflicts. A source-level read now settles it. kro applies template resources with server-side apply and force, applies patch contributions without force under a per-node manager, uses the managers `kro.run/applyset` and `kro-instance-status`, and has an opt-in conflict-detection mode that refuses to take a field from another kro Graph while still reclaiming external drift. [sources/research-gap-m4-ssa-conflict-policy](../../sources/research-gap-m4-ssa-conflict-policy.md) See [findings/kro-applies-template-resources-with-server-side-apply-and-force-and-applies-patch-contributions-without-force](../../findings/kro-applies-template-resources-with-server-side-apply-and-force-and-applies-patch-contributions-without-force.md), [concepts/server-side-apply-and-field-ownership](../../concepts/server-side-apply-and-field-ownership.md), and [comparisons/ssa-conflict-policy-across-tools](../../comparisons/ssa-conflict-policy-across-tools.md).

## Admission behavior

kro v0.10.0 ships no webhook. Kubernetes validates instances against the generated CRD schema, and the SimpleSchema validation marker is a CEL rule evaluated by the API server. kro reports a third-party webhook denial in instance status. See [findings/kro-and-ack-ship-no-admission-webhook-and-rely-on-crd-schema-and-cel-validation-and-no-argo-cd-webhook-was-found-in-a-tree-search-only](../../findings/kro-and-ack-ship-no-admission-webhook-and-rely-on-crd-schema-and-cel-validation-and-no-argo-cd-webhook-was-found-in-a-tree-search-only.md) and [examples/kro-integration-test-reports-a-third-party-webhook-denial-in-instance-status-and-recovers](../../examples/kro-integration-test-reports-a-third-party-webhook-denial-in-instance-status-and-recovers.md). Correction note 2026-11-26: this section earlier said validation was not established. [sources/research-gap-m6-admission-crds](../../sources/research-gap-m6-admission-crds.md)

## Shared queue and tuning defaults

The controller tuning page says kro runs three reconcile loops, and its dynamic controller handles all instances through one shared rate-limited queue with a default of 1 worker, a bucket limit of 10 events per second, a full resync every 10 hours, up to 20 retries, instance requeue from 3 seconds to 5 minutes, and client QPS 100 with burst 150. The figures first came from the `next` documentation, and the released v0.10.0 tuning page confirms them (correction note: they no longer carry the unreleased-docs caveat). [sources/research-gap-g3-kro](../../sources/research-gap-g3-kro.md) [sources/research-reconciliation-loop](../../sources/research-reconciliation-loop.md) See [comparisons/load-and-fairness-controls-across-controller-runtime-flux-argo-cd-and-kro](../../comparisons/load-and-fairness-controls-across-controller-runtime-flux-argo-cd-and-kro.md).

## Idempotency coverage gap

The idempotency dossier could read only the kro home page, which claims continuous reconciliation with automatic drift detection. The instances and reconciliation sub-pages returned empty content, so how kro handles repeated reconciliation and partial failure of a resource graph is not covered. [sources/research-idempotency](../../sources/research-idempotency.md) See [open-knowledge-gaps](../../open-knowledge-gaps.md).

## Correction on the controller model and adoption evidence

Correction note: this page says above that kro "starts a dedicated controller" for each ResourceGraphDefinition and that the scaling limits of one dedicated controller per RGD are uncovered. The tuning page on main describes one shared dynamic controller with a single shared queue, lazy informers per registered RGD, and metadata-only watches, and says per-RGD queues are a possible future change. The scaling question is therefore about one shared queue. No kro benchmark was found, and issue 1464 reports a watch teardown and hot loop on a Graph. See [findings/kro-s-single-shared-queue-can-starve-resources-and-a-maintainer-proposed-weighted-queues](../../findings/kro-s-single-shared-queue-can-starve-resources-and-a-maintainer-proposed-weighted-queues.md) and [findings/a-kro-hard-apply-failure-discarded-watches-and-hot-looped-while-large-collections-re-listed-against-the-apiserver](../../findings/a-kro-hard-apply-failure-discarded-watches-and-hot-looped-while-large-collections-re-listed-against-the-apiserver.md).

kro has no ADOPTERS.md at the repository root and no named production adopter with a reported scale was found. A third-party blog (bex.co, 2026-07-29) says the CNCF and SlashData Q1 2026 Platform Engineering Radar placed kro in "Adopt" from a Q4 2025 survey of 400 or more developers, and that AWS's EKS documentation ships a kro concepts page. These are secondary-only claims and the radar was not read. [sources/research-gap-g1-named-adopters](../../sources/research-gap-g1-named-adopters.md)

## Source-code recheck of tuning defaults, requeue, and conditions (2026-11-26)

Correction note: earlier sections of this page took the tuning defaults and instance conditions from documentation and called the v0.9.4 comparison an inference. A read of `cmd/controller/main.go` at v0.9.4 and v0.10.0 settles it. The flag defaults are identical at both tags (1 worker, 200 ms to 1000 s backoff, rate limit 10 with burst 100, a 36000 second resync, 20 retries, client QPS 100 with burst 150, instance requeue 3 s, RGD progress requeue 3 s), and v0.10.0 adds only `watch-sync-timeout` (30 s), `graph-concurrent-reconciles` (1), `apply-concurrency` (20), and `cel-cost-limit` (0, disabled). The collection limits are real flags, `rgd-max-collection-size` 1000 and `rgd-max-collection-dimension-size` 10. [sources/research-gap-b1-recheck-kro-crossplane](../../sources/research-gap-b1-recheck-kro-crossplane.md)

Instance requeue is a fixed delay at v0.9.4, since that tree has no backoff package, and a per-instance exponential backoff with factor 2 and a five-minute cap at v0.10.0, see [findings/kro-v0-10-0-requeues-an-unready-instance-with-per-instance-exponential-backoff-capped-at-five-minutes-while-v0-9-4-has-no-backoff-package](../../findings/kro-v0-10-0-requeues-an-unready-instance-with-per-instance-exponential-backoff-capped-at-five-minutes-while-v0-9-4-has-no-backoff-package.md). The `FAILED` instance state is a deprecated legacy constant that v0.9.4 defines and v0.10.0 does not, so the four values at v0.10.0 are IN_PROGRESS, ACTIVE, DELETING, and ERROR, see [findings/the-kro-docs-disagree-on-whether-an-instance-state-of-failed-exists](../../findings/the-kro-docs-disagree-on-whether-an-instance-state-of-failed-exists.md). The four built-in instance conditions are Go constants, and author-defined conditions are validated when the graph is built, see [findings/kro-validates-author-defined-conditions-at-build-time-so-a-bad-status-or-a-duplicate-type-is-rejected-before-an-instance-exists](../../findings/kro-validates-author-defined-conditions-at-build-time-so-a-bad-status-or-a-duplicate-type-is-rejected-before-an-instance-exists.md).

## Informers and cache (m5 dossier)

kro's watch manager owns one shared, metadata-only informer per GVR, so memory stays bounded as the set of watched GVRs grows, and an optional warmup pre-populates caches before leader election. The 36000 second default resync is described in the flag help as a "re list", and the dossier read the mechanism as the resync argument of the metadata informer. Correction note, 2026-11-26: the "10-hour full resync" wording elsewhere on this page names a replay of cached objects and not a fresh LIST against the API server. See [examples/kro-keeps-one-metadata-only-shared-informer-per-gvr](../../examples/kro-keeps-one-metadata-only-shared-informer-per-gvr.md) and [findings/the-word-resync-names-three-different-mechanisms-in-client-go-kro-and-ack](../../findings/the-word-resync-names-three-different-mechanisms-in-client-go-kro-and-ack.md). [sources/research-gap-m5-informers-caches](../../sources/research-gap-m5-informers-caches.md)

## Idempotency (m7 dossier)

Correction note, 2026-11-26: the "Idempotency coverage gap" section above is superseded. The kro documents read from the GitHub source tree say kro labels children, tracks them with the ApplySet specification, records the resources it is about to create in `status.managedResources` before applying them, applies with server-side apply without force so a foreign field owner yields `FieldManagerConflict`, and retries waiting states with exponential backoff from one second to five minutes. These cover Kubernetes children and not non-Kubernetes cloud resources, which kro reaches through other operators' custom resources. See [findings/kro-records-the-resources-it-is-about-to-create-in-status-before-applying-them-and-applies-without-force](../../findings/kro-records-the-resources-it-is-about-to-create-in-status-before-applying-them-and-applies-without-force.md). [sources/research-gap-m7-operators-idempotency](../../sources/research-gap-m7-operators-idempotency.md)
