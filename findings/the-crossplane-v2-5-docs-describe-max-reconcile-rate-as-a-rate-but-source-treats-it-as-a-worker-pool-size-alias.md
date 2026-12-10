---
title: The Crossplane v2.5 docs describe max-reconcile-rate as a rate but source treats it as a worker pool size alias
type: finding
status: active
created: 2026-11-26
updated: 2026-12-10
sources:
  - id: research-gap-b1-recheck-kro-crossplane
    hash: ccee0efa5bdd
    ingested: 2026-11-26
  - id: crossplane-pods-guide
    hash: acc73d5ef3c1
    ingested: 2026-12-10
aliases: []
tags: [crossplane, scaling, flags, documentation-drift, concurrency]
---

# The Crossplane v2.5 docs describe max-reconcile-rate as a rate but source treats it as a worker pool size alias

## Observation

The v2.1.0 release notes say that "The `--max-reconcile-rate` flag has been renamed to this new `--max-concurrent-reconciles` flag". In `cmd/crossplane/core/core.go` at v2.5.0 the flag is `MaxConcurrentReconciles`, with the help text "The maximum number of concurrent reconcile operations (worker pool size).", a default of 100, and `max-reconcile-rate` kept as an alias. The v2.5 pods guide in the crossplane/docs repository still says the flag "defines the rate, in times per second, Crossplane reconciles resources". The docs therefore describe a rate in per-second units, while the source describes a count of concurrent workers. [[sources/research-gap-b1-recheck-kro-crossplane]] URL: https://github.com/crossplane/docs/blob/master/content/v2.5/guides/pods.md

The same source gives the other v2.5.0 defaults: poll interval 1 minute, sync interval 1 hour, minimum per-resource poll interval 1 second, and 10 concurrent package establishers.

## Why it matters

The 2021 design that introduced the flag used reconcile rate as a proxy for cloud API call rate, see [[examples/crossplane-max-reconcile-rate-turns-reconcile-rate-into-an-api-call-budget]]. A reader who sizes the v2 flag from the docs would treat 100 as a ceiling of 100 reconciles per second, while the source treats it as 100 workers. How many calls per second 100 workers produce depends on how long each reconcile takes, so the flag no longer states a call budget on its own.

## The guide's default of 10 per second also differs from the source (2026-12-10)

The master copy of the Pods guide, read in full, repeats the rate wording and adds a default: "The default value is 10 times per second", for the number of times per second Crossplane or a provider attempts to correct a resource. The same section also says the flag's second value "is the number of resources that Crossplane can reconcile at once", so the guide uses the flag for both a rate and a concurrency count. The v2.5.0 source read earlier gives a default of 100 for a worker pool size, so the guide's 10 and the source's 100 disagree on the number as well as on the unit. The guide says most Providers use their own `--max-reconcile-rate`, so neither figure applies to a provider. Which of the two the docs team intends is not stated, and the guide has no dated release note to tell. [[sources/crossplane-pods-guide]] See also [[concepts/scale-and-sharding]].

## Mitigations

Use the flag name `--max-concurrent-reconciles` for v2, read the alias as a worker pool size, and verify the provider's own flag separately, since providers define their own. See [[entities/crossplane]], [[comparisons/concurrency-and-cache-memory-controls-across-flux-argo-cd-and-crossplane]], and [[concepts/scale-and-sharding]].
