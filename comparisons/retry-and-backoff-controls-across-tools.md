---
title: Retry and backoff controls across tools
type: comparison
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: research-gap-b1-recheck-kro-crossplane
    hash: ccee0efa5bdd
    ingested: 2026-11-26
  - id: research-eventual-consistency-and-convergence
    hash: bb35eafbd239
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
aliases: []
tags: [comparison, retries, backoff, convergence]
---

# Retry and backoff controls across tools

The values below are as stated on the fetched pages. The kro retry and backoff values are on the released v0.10.0 tuning page, which also says the instance requeue interval is 3 seconds with exponential backoff capped at five minutes, and the source at v0.9.4 and v0.10.0 agrees, see the kro section below. [[sources/research-gap-g3-kro]] [[sources/research-eventual-consistency-and-convergence]]

| Behavior | [[entities/flux]] | [[entities/argo-cd]] | [[entities/crossplane]] | [[entities/kro]] | [[entities/controller-runtime]] |
|---|---|---|---|---|---|
| Failure retry | `retryInterval`, separate from `interval` | Automated-sync retry is configurable exponential backoff (`limit`, `duration`, `factor`, `maxDuration`). Self-heal is a separate path that re-syncs after a 5 second default delay when live state drifts from Git, and it is off by default | Providers back off on errors, values not stated | Exponential backoff 200ms to 1000s plus token bucket 10/s burst 100 | Exponential backoff on non-nil error |
| Retry cap | Not described | Set by the retry `limit`, and `-1` allows unlimited retries | Not described | 20 retries, then the item is dropped | `TerminalError` stops retries |
| Same-input failure | Retries on `retryInterval` | Automated sync does not re-attempt a failed sync of the same commit and parameters unless retry is configured. Self-heal is a drift trigger and not a retry of the failed sync | Not described | Not described | Not described |
| Waiting state | `wait` and `healthChecks` | Waves wait for Healthy | Ready from function pipeline | Not described | `RequeueAfter` |
| Ordering | `dependsOn` | Phase, wave, kind, name | Composition function readiness | Not described | Not applicable |

## Reading the table

The tools disagree on who intervenes after repeated failure. Argo CD without configured retry and kro eventually stop (a new commit, or a dropped item), while Flux and controller-runtime keep retrying on a schedule. The disagreement mirrors the trade-off in [[findings/retry-storms-and-unbounded-retries]]: unbounded retries risk amplification, and bounded retries risk silent non-convergence. See also [[comparisons/reconcile-cadence-and-off-switches-across-tools]], [[findings/errors-used-as-timers-in-reconcilers]], and [[findings/failure-retry-loops-and-backoff]].

Argo CD has two separate paths that are easy to merge. The retry settings on automated sync govern re-attempts of a sync that failed, with exponential backoff and an optional limit. Self-heal re-syncs when live state diverges from Git, after a default delay of 5 seconds, and it is off by default. The automated sync documentation says a sync is not re-attempted for the same commit and parameters after a failure, and that quoted statement does not make self-heal a retry of the failed sync. One wiki page describes the no-retry rule as holding "unless self-heal is on", and the documentation quote does not support that wording, so the table follows the quote. See [[examples/argo-cd-does-not-retry-a-failed-sync-of-the-same-commit-unless-retry-is-configured]] and [[entities/argo-cd/argo-cd-sync-and-drift]].

## Further reading

For the load, jitter, and queue side of the same tools see [[comparisons/load-and-fairness-controls-across-controller-runtime-flux-argo-cd-and-kro]]. The reconciliation-loop dossier confirms the Argo CD no-retry-for-the-same-commit rule and the kro 20-retry cap. [[sources/research-reconciliation-loop]]

## Retry safety from the idempotency dossier

The Argo CD automated-sync retry fields (`limit`, `duration`, `factor`, `maxDuration`) and Flux's `retryInterval` and jitter bound how often a retry happens, but they do not make the retried call safe. That depends on the target API being idempotent. [[sources/research-idempotency]] See [[findings/blind-retries-duplicate-side-effects-when-the-cloud-api-is-not-idempotent]].

## Source-code confirmation for kro

The kro column rests on source. The queue backoff of 200 ms to 1000 s with a token bucket of 10 per second and burst 100 is identical at v0.9.4 and v0.10.0. The instance requeue was a fixed 3 second delay at v0.9.4 and is a per-instance exponential backoff, doubling and capped at five minutes, at v0.10.0, see [[findings/kro-v0-10-0-requeues-an-unready-instance-with-per-instance-exponential-backoff-capped-at-five-minutes-while-v0-9-4-has-no-backoff-package]]. [[sources/research-gap-b1-recheck-kro-crossplane]]
