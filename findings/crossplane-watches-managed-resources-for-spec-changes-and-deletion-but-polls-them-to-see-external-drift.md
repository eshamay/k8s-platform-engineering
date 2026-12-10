---
title: Crossplane watches managed resources for spec changes and deletion but polls them to see external drift
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: crossplane-pods-guide
    hash: acc73d5ef3c1
    ingested: 2026-12-10
aliases: []
tags: [crossplane, watch, polling, drift, poll-interval, sync-interval, latency]
---

# Crossplane watches managed resources for spec changes and deletion but polls them to see external drift

## Observation

A Crossplane managed resource has two triggers for a reconcile, and they cover different changes. The Pods guide states that managed resources "watch for Kubernetes events like deletion or changes to their `spec`" and "rely on polling to detect changes in the external system." A change a user makes in the Kubernetes API reaches the reconciler through a watch within moments. A change someone makes in the cloud console reaches it only at the next poll, because no Kubernetes event exists for it. [[sources/crossplane-pods-guide]]

Two further timers sit on top. The poll interval has a default of one minute and is set with `--poll-interval`, or per resource with the `crossplane.io/poll-interval` annotation. A separate sync interval re-checks every resource against its desired state every hour by default, set with `--sync-interval`. An immediate reconcile can be forced with the `crossplane.io/reconcile-requested-at` annotation. [[sources/crossplane-pods-guide]]

## Why it matters

The poll interval is the worst-case time for Crossplane to notice external drift, and it is also the main driver of provider API calls, so the same number sets both detection latency and quota use. The guide states the trade in both directions: a shorter interval raises load on the pod and "results in more frequent provider API calls", and a longer one raises "the maximum time until Crossplane discovers changes in the cloud provider". See [[decisions/choosing-a-drift-check-interval-for-external-resources]] and [[findings/cost-of-constant-reconciliation]].

The guide's one-minute default is the core and runtime layer. Providers generated with Upjet use a longer value, see [[findings/crossplane-poll-interval-defaults-differ-by-layer-with-one-minute-in-core-and-runtime-and-ten-minutes-in-upjet-providers]]. For composites the poll can be replaced by a watch, see [[findings/crossplane-real-time-compositions-watch-every-composed-resource-and-switch-off-poll-interval-for-composites]].

## Mitigations

Lower the interval for the few resources that need quick drift detection, using the per-resource annotation, and leave the global default alone. Treat the hourly sync as a backstop and not as a detection mechanism. See [[entities/crossplane/crossplane-reconciliation]], [[concepts/managed-resource]], and [[concepts/self-healing-and-drift-detection]].
