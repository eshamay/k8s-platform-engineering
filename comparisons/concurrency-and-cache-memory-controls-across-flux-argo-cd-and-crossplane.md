---
title: Concurrency and cache memory controls across Flux, Argo CD, and Crossplane
type: comparison
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: research-gap-b1-recheck-kro-crossplane
    hash: ccee0efa5bdd
    ingested: 2026-11-26
  - id: research-informers-reflectors-and-workqueues
    hash: f9de5ca73ab6
    ingested: 2026-11-25
  - id: research-gap-m5-informers-caches
    hash: 1a6a4969c0c2
    ingested: 2026-11-26
aliases: []
tags: [comparison, concurrency, memory, sharding, rate-limiting]
---

# Concurrency and cache memory controls across Flux, Argo CD, and Crossplane

The values below are as extracted from each tool's documentation or issue by the dossier and should be verified before they are quoted. [[sources/research-informers-reflectors-and-workqueues]]

| Control | [[entities/flux]] | [[entities/argo-cd]] | [[entities/crossplane]] |
|---|---|---|---|
| Worker concurrency | `--concurrent` flags on each controller | `--status-processors` (default 20) and `--operation-processors` (default 10) | `--max-concurrent-reconciles`, a worker pool size with a default of 100 in v2.5.0 source; `--max-reconcile-rate` is kept as an alias, and providers define their own flags |
| Cache | Own manager per controller with a watch label selector on its kinds, Secrets and ConfigMaps uncached unless a gate is on, and a Helm index cache in source-controller (`--helm-cache-max-size`, `--helm-cache-ttl`) | Lightweight cluster cache fed by watch APIs | Strips CRD schemas from one cache and does not cache Secrets |
| Memory guidance | Use persistent volumes in place of EmptyDir, because tmpfs counts against pod memory | Set `GOMEMLIMIT` to 80 to 90 percent of the container limit | Not described |
| Sharding | Label-selector shards, one controller deployment per `sharding.fluxcd.io/key` value; extra replicas are failover standbys | Clusters sharded across replicas: `legacy`, `round-robin`, `consistent-hashing` | No sharding guidance found in the Crossplane docs |
| External load control | Not described | Not described | The XR circuit breaker stops a runaway composite resource (v2.5.0 source: burst 100, refill 1.0 per second, cooldown 5 minutes); the worker pool size limits how many reconciles run at once, so the cloud call rate depends on how long each reconcile takes |

## Reading the table

Each tool exposes the same underlying queue and cache in a different vocabulary. Argo CD and Flux both document sharding, by cluster and by label selector respectively, and no Crossplane sharding guide was found. Crossplane is the only one whose control was designed around an external API: the 2021 flag used reconcile rate as a proxy for cloud call rate, and in v2 the same flag is a worker pool size, so the call rate depends on how long each reconcile takes. Flux describes concurrency, cache and sharding settings, and each Flux controller runs its own cache. Empty cells mean the sources read do not state a value, not that the tool lacks the control. See [[examples/flux-controllers-expose-worker-concurrency-and-helm-cache-size-as-tuning-knobs]], [[examples/argo-cd-application-controller-shards-clusters-and-tunes-processor-counts]], [[examples/crossplane-max-reconcile-rate-turns-reconcile-rate-into-an-api-call-budget]], and [[comparisons/load-and-fairness-controls-across-controller-runtime-flux-argo-cd-and-kro]]. The sharding question is tracked in [[open-knowledge-gaps]].

## Docs and source on the Crossplane flag

> [!NOTE]
> **Docs and source disagree on the Crossplane flag.** The v2.5 Pods guide describes `--max-reconcile-rate` as a rate in times per second and gives a default of 10 per second, while v2.5.0 source treats it as an alias of `--max-concurrent-reconciles`, a worker pool size with a default of 100, and the v2.1.0 release notes say the flag "has been renamed". The table follows the source. See [[findings/the-crossplane-v2-5-docs-describe-max-reconcile-rate-as-a-rate-but-source-treats-it-as-a-worker-pool-size-alias]] and [[sources/crossplane-pods-guide]]. [[sources/research-gap-b1-recheck-kro-crossplane]]

The Flux cache and sharding cells rest on the Flux documentation, which documents sharding ("each controller can be deployed multiple times with a unique label selector which is used as the sharding key") and says "Extra replicas of a Flux controller are failover standbys", and on each Flux controller narrowing its own cache with a watch label selector. [[sources/research-gap-m5-informers-caches]] The Crossplane cache cell states schema stripping, no cached Secrets, and no sharding or performance guide. See [[findings/flux-controllers-keep-separate-caches-narrowed-by-a-watch-label-selector-and-leave-secrets-and-configmaps-uncached-by-default]], [[findings/crossplane-core-strips-crd-schemas-from-its-cache-and-no-crossplane-performance-or-sharding-guide-was-found]], and [[comparisons/informer-and-cache-choices-across-kro-config-connector-ack-and-cluster-api]].
