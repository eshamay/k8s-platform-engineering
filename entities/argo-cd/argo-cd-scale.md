---
title: "Argo CD: Scale and sharding"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/argo-cd]]"
sources:
  - id: research-informers-reflectors-and-workqueues
    hash: f9de5ca73ab6
    ingested: 2026-11-25
  - id: research-scale-and-sharding
    hash: d082d1d36d7e
    ingested: 2026-11-25
  - id: research-gap-g3-argocd-capi
    hash: c3d485fa58ae
    ingested: 2026-11-26
  - id: research-gap-g1-operator-loop-failures
    hash: baca2cdf965d
    ingested: 2026-11-26
  - id: research-gap-b1-unverified-claims
    hash: d152f98abb04
    ingested: 2026-11-26
  - id: research-gap-b1-recheck-capi-argocd
    hash: 8ddfe827b22b
    ingested: 2026-11-26
---

# Argo CD: Scale and sharding

## Cluster cache, sharding, and processor counts

The application controller maintains a lightweight cluster cache from watch APIs. The high availability page scales it by sharding clusters across replicas (`legacy`, `round-robin`, `consistent-hashing`), by tuning `--status-processors` and `--operation-processors` (defaults 20 and 10 as extracted), and by setting `GOMEMLIMIT` to 80 to 90 percent of the container limit. [sources/research-informers-reflectors-and-workqueues](../../sources/research-informers-reflectors-and-workqueues.md) See [examples/argo-cd-application-controller-shards-clusters-and-tunes-processor-counts](../../examples/argo-cd-application-controller-shards-clusters-and-tunes-processor-counts.md) and [findings/informer-caches-hold-every-watched-object-and-memory-grows-with-cluster-size](../../findings/informer-caches-hold-every-watched-object-and-memory-grows-with-cluster-size.md).

## Cluster sharding and queue sizing in the scale dossier

The scale dossier adds that Argo CD shards by destination cluster across application-controller replicas, with `ARGOCD_CONTROLLER_REPLICAS` giving each replica the total and a choice of legacy, round-robin, or consistent-hashing assignment. The digest described the last two as experimental, and the legacy algorithm can be uneven. Correction 2026-11-26: the label is confirmed current, since the v3.6.3 docs still call both non-legacy algorithms experimental (see below). A cluster can be pinned to a shard through its cluster secret. Each replica uses two queues, one for reconciliation that takes milliseconds and one for syncing that takes seconds, sized by `--status-processors` and `--operation-processors`. See [findings/argo-cd-legacy-sharding-can-be-uneven-and-the-other-algorithms-were-labelled-experimental](../../findings/argo-cd-legacy-sharding-can-be-uneven-and-the-other-algorithms-were-labelled-experimental.md), [comparisons/flux-label-sharding-versus-argo-cd-cluster-sharding](../../comparisons/flux-label-sharding-versus-argo-cd-cluster-sharding.md), [concepts/scale-and-sharding](../../concepts/scale-and-sharding.md), and [sources/research-scale-and-sharding](../../sources/research-scale-and-sharding.md). URL: https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/.


## Sharding algorithm maturity at v3.6.3

The 2026-11-26 dossier read the high-availability and feature-maturity pages at Argo CD v3.6.3 (released 2026-11-24). Both `round-robin` and `consistent-hashing` are still described as "an experimental feature", and the maturity page lists them as Alpha, introduced in v2.8.0 and v2.12.0. The warning text is the same as at v2.14.0 and v3.0.0, so no graduation happened across that span. The `legacy` method is "uid based distribution (non-uniform)". The v3.6.3 page no longer marks `legacy` as the default, but the source default is still `legacy` (correction 2026-11-26, [findings/argo-cd-v3-6-3-still-defaults-to-legacy-sharding-because-the-source-says-so-even-though-the-docs-page-dropped-the-marker](../../findings/argo-cd-v3-6-3-still-defaults-to-legacy-sharding-because-the-source-says-so-even-though-the-docs-page-dropped-the-marker.md)). Dynamic Cluster Distribution is a separate Alpha feature from v2.9.0. The docs cite a CNOE benchmark blog with "encouraging results" for consistent hashing, which a later pass read: the authors report 3x better CPU utilization and 5x fewer rebalancings (their own benchmark, [sources/research-gap-b1-unverified-claims](../../sources/research-gap-b1-unverified-claims.md)). See [findings/argo-cd-legacy-sharding-can-be-uneven-and-the-other-algorithms-were-labelled-experimental](../../findings/argo-cd-legacy-sharding-can-be-uneven-and-the-other-algorithms-were-labelled-experimental.md), [findings/the-argo-cd-v3-6-3-high-availability-page-no-longer-marks-legacy-as-the-default-sharding-method](../../findings/the-argo-cd-v3-6-3-high-availability-page-no-longer-marks-legacy-as-the-default-sharding-method.md), and [sources/research-gap-g3-argocd-capi](../../sources/research-gap-g3-argocd-capi.md).

## Reports from the operator loop dossier

Argo CD issue 18151 reports that the 2.11 upgrade raised the application controller's PATCH rate to Application objects on about 10 clusters, with no confirmed root cause and later user diagnoses ([examples/argo-cd-issue-18151-the-2-11-upgrade-raised-the-application-patch-rate-on-every-cluster](../../examples/argo-cd-issue-18151-the-2-11-upgrade-raised-the-application-patch-rate-on-every-cluster.md)). Issue 30373 reports that the built-in ACK health check added in v3.6.0-rc1 reports Healthy before the ACK controller observes a spec change ([examples/argo-cd-issue-30373-the-built-in-ack-health-check-reports-healthy-before-the-controller-observes-a-spec-change](../../examples/argo-cd-issue-30373-the-built-in-ack-health-check-reports-healthy-before-the-controller-observes-a-spec-change.md)). Both are reporter accounts. Source: [sources/research-gap-g1-operator-loop-failures](../../sources/research-gap-g1-operator-loop-failures.md).

## Recheck on 2026-11-26

The `legacy` default sharding algorithm is confirmed in code at v3.6.3 (the constant and the controller flag default), and round-robin and consistent-hashing are still experimental there. v3.6.3 is the newest 3.6.x release, and v3.5.9 was published later the same day on a maintenance branch. `timeout.reconciliation` was 180 seconds at v2.1.0 through v2.4.0 as well, so the 180 second era covers v2.1.0 through v2.14.0. See [examples/argo-cd-pull-request-22342-added-a-60-second-default-jitter-while-keeping-the-three-minute-maximum](../../examples/argo-cd-pull-request-22342-added-a-60-second-default-jitter-while-keeping-the-three-minute-maximum.md) and [sources/research-gap-b1-recheck-capi-argocd](../../sources/research-gap-b1-recheck-capi-argocd.md).
