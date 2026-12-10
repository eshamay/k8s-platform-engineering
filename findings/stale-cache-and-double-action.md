---
title: Stale cache and double action
type: finding
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: research-gap-o9-cadence-and-staleness
    hash: eb353fed45cd
    ingested: 2026-11-26
  - id: research-gap-b1-recheck-flux-k8s
    hash: c78dc9a9635e
    ingested: 2026-11-26
  - id: research-gap-g3-k8s-and-controller-runtime
    hash: 2b4e3378c119
    ingested: 2026-11-26
  - id: research-level-triggered-vs-edge-triggered
    hash: 27a34aa0de59
    ingested: 2026-11-25
  - id: research-eventual-consistency-and-convergence
    hash: bb35eafbd239
    ingested: 2026-11-25
  - id: research-informers-reflectors-and-workqueues
    hash: f9de5ca73ab6
    ingested: 2026-11-25
  - id: research-gap-b1-unverified-claims
    hash: d152f98abb04
    ingested: 2026-11-26
  - id: research-gap-m5-informers-caches
    hash: 1a6a4969c0c2
    ingested: 2026-11-26
aliases: [Expectations problem]
tags: [pitfall, controllers, cache, level-triggered]
---

# Stale cache and double action

## Observation

A level-triggered controller reads its informer cache, and that cache can lag the controller's own writes. If the controller creates a Pod and reconciles again before the cache shows it, the gap still appears to exist and the controller may create a second Pod. A simulation in the Ayson blog post shows the same effect abstractly: a regulator that cannot see its own recent writes ends with four plates when three were wanted. Edge-triggered handling survives delay but not loss, while level-triggered handling survives loss but not blind spots about its own actions. [[sources/research-level-triggered-vs-edge-triggered]]

## Interpretation

Pure level-triggering is not enough. The post's fix is Kubernetes-style expectations, where the loop remembers its own unseen writes and clears them using API resource versions. This is why mature controllers are a hybrid of level-based logic plus bookkeeping about in-flight actions. See [[decisions/events-as-hints-state-as-truth]].

## Mitigations

The controller-runtime FAQ lists two approaches used by built-in controllers. StatefulSet and Deployment use deterministic names (ordinal numbers and a hash of the pod template), so the API server rejects a duplicate create. ReplicaSet tracks its own actions as expectations and requeues, and generateName cases can requeue after a timeout. See [[examples/how-core-controllers-handle-cache-lag]] and [[entities/controller-runtime]].

## Caveat

The Ayson post was read only through a summarizing fetch. The "Kubernetes Controller Writing Guide" it cites is `contributors/devel/sig-api-machinery/controllers.md` in kubernetes/community, see [[findings/the-level-driven-not-edge-driven-guideline-is-point-3-of-the-controller-writing-guide-and-the-beda-quote-remains-second-hand]]. [[sources/research-gap-m5-informers-caches]]

## Kubernetes v1.36 staleness work

Optimistic concurrency through `resourceVersion` turns a write based on stale data into a 409 conflict that the controller retries. [[sources/research-eventual-consistency-and-convergence]] See [[concepts/informers-reflectors-and-workqueues]].

Kubernetes v1.36 added a built-in mitigation (KEP 5647) that gates on resource version. The DaemonSet, StatefulSet, ReplicaSet, and Job controllers record the resource version of their own writes and skip a sync when the informer cache has not caught up, with each controller behind a `StaleControllerConsistency<API type>` gate that is Beta and on by default from 1.36 and depends on the client-go `AtomicFIFO` gate. The built-in fix is therefore resource-version gating with a skip and a later retry, and it is not a sleep or a time-based wait. Kubernetes v1.37 extends the gating to the HorizontalPodAutoscaler controller, and the HPA gate is already present in v1.37.0 with the same `AtomicFIFO` dependency ([[findings/kubernetes-v1-37-0-already-carries-the-horizontal-pod-autoscaler-staleness-gate-and-every-per-controller-gate-depends-on-atomicfifo]]). [[sources/research-gap-g3-k8s-and-controller-runtime]]

Lag is observable through the client-go gauge `informer_store_resource_version` and per-controller skip counters such as `daemonset_controller_stale_sync_skips_total`, and the blog's shorter metric names differ from the code. On v1.36.0 the StatefulSet skip counter was defined but not registered, so an absent StatefulSet counter on that release does not prove that no syncs were skipped; v1.37 registers it ([[findings/the-statefulset-stale-sync-skip-metric-was-defined-but-not-registered-in-v1-36-0-and-registered-in-v1-37]]). [[sources/research-gap-b1-recheck-flux-k8s]]

The KEP also describes a `MonitorInformerStaleness` gate and a handler `BookmarkFunc`, but neither is in released source at v1.36.0, v1.37.0 or master, so there is no built-in staleness monitor to enable ([[findings/monitorinformerstaleness-and-the-handler-bookmarkfunc-are-absent-from-kubernetes-v1-36-0-v1-37-0-and-master-source]], [[findings/kep-5647-lists-a-different-gate-shape-from-the-shipped-code-and-monitorinformerstaleness-is-not-found-in-kubernetes-source]]). [[sources/research-gap-o9-cadence-and-staleness]]

For operators built on controller-runtime, the library offers an opt-in read-your-writes client, described in the section on cache-backed client reads below.

See [[examples/kubernetes-v1-36-daemonset-statefulset-replicaset-and-job-controllers-skip-a-sync-until-the-cache-catches-up-with-their-own-write]], [[examples/controller-runtime-merged-a-read-your-own-write-client-design-in-october-2026-but-no-release-is-confirmed-to-ship-it]], and [[findings/the-kubernetes-v1-36-staleness-blog-names-metrics-differently-from-the-changelog-and-source]].

## Related

[[concepts/informers-reflectors-and-workqueues]], [[concepts/idempotency]], [[concepts/level-triggered-vs-edge-triggered]]

## Cache-backed client reads in the informers dossier

The controller-runtime cache blog says the cache-backed client reads from the cache and writes go to the API server, so a read right after a write can return old data. The remedies it and the pitfalls blog give are the expectations pattern and explicit uncached reads where authority is required. [[sources/research-informers-reflectors-and-workqueues]] See [[concepts/informers-reflectors-and-workqueues]].

For controller-runtime operators, the v0.25.0 release notes describe an experimental, opt-in read-your-writes client option (`Client.EnableReadYourWritesConsistency`). It is not on by default and is labelled experimental, so the defenses above still apply. The wiki has not reconciled the release date of v0.25.0 (2026-09-03) with the merge date of the design pull request 3473 (2026-10-05), and it did not read the v0.25.0 diff, so the exact cache semantics are not described here. See [[findings/controller-runtime-v0-25-0-ships-an-experimental-opt-in-read-your-writes-client]] and [[sources/research-gap-b1-unverified-claims]].

