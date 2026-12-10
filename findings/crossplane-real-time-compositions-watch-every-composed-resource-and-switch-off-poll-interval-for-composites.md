---
title: Crossplane real-time compositions watch every composed resource and switch off poll-interval for composites
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: crossplane-pods-guide
    hash: acc73d5ef3c1
    ingested: 2026-12-10
aliases: []
tags: [crossplane, compositions, real-time-compositions, watch, feature-flag, beta]
---

# Crossplane real-time compositions watch every composed resource and switch off poll-interval for composites

## Observation

By default Crossplane learns that a composed resource changed by polling it. With real-time compositions enabled, Crossplane instead "watches every composed resource with a Kubernetes watch" and receives an event when one changes, for example when a provider sets the `Ready` condition to true. In that mode "Crossplane doesn't use the `--poll-interval` settings" for them. The mode is turned on with the `--enable-realtime-compositions` argument on the `crossplane` Deployment. [[sources/crossplane-pods-guide]]

## What the guide says about its stage

The guide calls real-time compositions "a beta feature" and says "Crossplane enables beta features by default", yet it also tells the reader to enable the feature by adding the argument. Those two statements do not fit together as written: a feature on by default needs no flag to turn it on. The guide does not say which one holds, and the wiki has not read the flag in source, so the default is unconfirmed. [[sources/crossplane-pods-guide]]

## Why it matters

A composite is ready only when its composed resources are ready, so waiting up to a poll interval to see a `Ready` change adds latency to every composite status. A watch removes that wait. The cost is one watch per composed resource kind, which adds to the informer and cache load described in [[concepts/informers-reflectors-and-workqueues]] and [[findings/crossplane-core-strips-crd-schemas-from-its-cache-and-no-crossplane-performance-or-sharding-guide-was-found]].

See [[concepts/composition]], [[concepts/composite-resource]], [[entities/crossplane/crossplane-compositions]], and [[findings/crossplane-watches-managed-resources-for-spec-changes-and-deletion-but-polls-them-to-see-external-drift]].
