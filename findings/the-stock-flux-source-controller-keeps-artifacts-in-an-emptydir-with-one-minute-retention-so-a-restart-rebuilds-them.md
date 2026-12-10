---
title: The stock Flux source-controller keeps artifacts in an emptyDir with one-minute retention so a restart rebuilds them
type: finding
status: active
created: 2026-11-26
updated: 2026-12-10
sources:
  - id: research-gap-o2-flux-internals
    hash: 866650ffd3aa
    ingested: 2026-11-26
  - id: research-informers-reflectors-and-workqueues
    hash: f9de5ca73ab6
    ingested: 2026-12-10
  - id: research-scale-and-sharding
    hash: d082d1d36d7e
    ingested: 2026-12-10
aliases: []
tags: [flux, source-controller, artifacts, storage, defaults]
---

# The stock Flux source-controller keeps artifacts in an emptyDir with one-minute retention so a restart rebuilds them

## Observation

The artifact flags in fluxcd/pkg default to a storage path of `/data`, a bind address of `:9090`, a retention TTL of one minute (`defaultArtifactRetentionTTL = time.Minute`), two records kept after garbage collection, and a sha256 digest algorithm. The stock source-controller manifest advertises the in-cluster address through the Service DNS name, passes `--enable-leader-election` and `--storage-path=/data`, and runs `replicas: 1` with `type: Recreate`. The two volumes visible in the manifest are both `emptyDir: {}`. [[sources/research-gap-o2-flux-internals]]

URLs: https://github.com/fluxcd/pkg/blob/main/artifact/config/flags.go and https://github.com/fluxcd/source-controller/blob/main/config/manager/deployment.yaml, read on `main` on 2026-11-26. The GitRepository spec adds that an Artifact can "disappear from the storage due to e.g. the source-controller Pod being evicted", and that a suspended object does not reflect the loss until it is resumed (https://github.com/fluxcd/source-controller/blob/main/docs/spec/v1/gitrepositories.md).

## Inference, not verified

The emptyDir lines in the manifest are read directly. That `/data` maps to one of the two emptyDir volumes, and that artifacts therefore do not survive a pod restart by default and are fetched and rebuilt on the next reconcile, is an inference from those lines, and no source states it.

The Flux vertical scaling page points the same way. It recommends persistent volumes in place of emptyDir for artifact storage, and the digest of that page says persistent volumes keep artifacts across restarts. It also warns that a memory-backed volume counts against the pod's memory. https://fluxcd.io/flux/installation/configuration/vertical-scaling/ [[sources/research-informers-reflectors-and-workqueues]] [[sources/research-scale-and-sharding]] See [[examples/flux-controllers-expose-worker-concurrency-and-helm-cache-size-as-tuning-knobs]]. The sources do not describe which Flux configuration or manifest field mounts the persistent volume, and no source states whether artifacts persist across restarts in a supported configuration other than the one the vertical scaling page recommends.

## Why it matters

Together with [[findings/flux-source-controller-starts-its-artifact-server-only-after-winning-leader-election-and-standbys-fail-readiness]], the defaults mean a source-controller restart is a window with no artifact server and, probably, an empty store. A platform that rolls source-controller often, or runs it on evictable nodes, should expect dependents to wait for artifacts to be rebuilt.

## Related

[[findings/objects-that-leave-a-flux-shard-keep-stale-artifacts-on-the-old-source-controller]], [[entities/flux]], [[decisions/single-replica-versus-leader-election]]
