---
title: "Cleanup that always errors or assumes the external resource exists strands the object"
type: finding
status: draft
created: 2026-11-25
updated: 2026-12-10
sources:
  - id: research-finalizers
    hash: ca11dffc241e
    ingested: 2026-11-25
  - id: oneuptime-finalizers-custom-controllers
    hash: 63595790863c
    ingested: 2026-12-10
aliases: []
tags: [pitfall, finalizers, operators, idempotency]
---

# Cleanup that always errors or assumes the external resource exists strands the object

## Observation

A finalizer is removed only when cleanup succeeds, so a cleanup that never succeeds keeps the object in Terminating indefinitely. The Kubernetes blog lists finalizers with no controller to clear them, and cleanup that fails or loops, as the pitfalls. The farishuskovic.dev tutorial adds that cleanup must tolerate an external resource that has already been deleted, for example by an earlier attempt, a person, or another process. If the cleanup treats "not found" as an error, the second attempt fails forever. [[sources/research-finalizers]]

## Mitigations

Write cleanup as an idempotent step that treats an absent resource as success, add timeouts, and watch for objects that stay Terminating. The OneUptime runbook gives the same advice for operators. See [[concepts/idempotency]] and [[findings/failure-retry-loops-and-backoff]].


A vendor controller-author blog repeats the same rule from the author side: "Don't remove the finalizer until cleanup succeeds", make cleanup idempotent because it can run again after a restart, and set timeouts because external API calls can hang. Its failure snippet tries each external deletion, logs each error, and returns one combined error so the reconcile is retried. Read against its own snippets, a combined error that carries only a count gives the operator little to diagnose, and a timeout that returns without stopping the cleanup goroutine lets a slow call finish after the retry has started, so the timeout and the idempotency advice have to be used together. [[sources/oneuptime-finalizers-custom-controllers]]

## Related

[[concepts/finalizers]], [[findings/finalizers-strand-objects-in-terminating-when-the-controller-is-missing-or-failing]], [[examples/kubebuilder-reconcile-adds-a-finalizer-before-external-work-and-removes-it-after-cleanup]]
