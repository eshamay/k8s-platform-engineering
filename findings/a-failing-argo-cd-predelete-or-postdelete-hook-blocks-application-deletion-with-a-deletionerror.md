---
title: A failing Argo CD PreDelete or PostDelete hook blocks Application deletion with a DeletionError
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-sync-phases-waves-and-hooks
    hash: 543bc858d66b
    ingested: 2026-12-10
aliases: []
tags: [pitfall, argo-cd, hooks, predelete, postdelete, deletion, finalizers]
confidence: high
---

# A failing Argo CD PreDelete or PostDelete hook blocks Application deletion with a DeletionError

## Observation

Argo CD has two hook phases that belong to Application deletion and not to sync. `PreDelete` hooks run before any Application resource is deleted, and Argo CD waits for them to reach `Healthy` first. The guide says they run only when the whole Application is deleted, for example `kubectl delete application` or `argocd app delete`, and not during a normal sync, even with pruning on. `PostDelete` hooks run after all Application resources are gone, and the guide dates them to v2.10. [[sources/argo-cd-sync-phases-waves-and-hooks]]

## Failure modes

A failing `PreDelete` hook blocks the deletion: the Application stays in a deleting state with a `DeletionError` condition, and its resources are not deleted until the hook succeeds. A failing `PostDelete` hook is different: the resources are already gone, but the Application CR remains with a `DeletionError`. In both cases the guide gives the same two ways out. Fix the hook's manifest in Git and Argo CD retries on the next reconciliation, or delete the failing hook resource by hand so the deletion can finish.

## Why it matters

This adds a user-authored step to the teardown path described in [[entities/argo-cd/argo-cd-deletion]], where the Application finalizer cascades the delete to the managed resources. A hook that cannot succeed, such as a cleanup Job that needs a credential that is already deleted, leaves an Application stuck, which is a close relative of the stuck-deletion catalog in [[concepts/finalizers]] and the cases in [[comparisons/finalizer-gated-teardown-across-argo-cd-flux-kro-and-cluster-api]]. The guide does not say whether a hook failure leaves the Application finalizer in place for a bounded time, so how long the Application can stay stuck is not stated.

## Related

[[entities/argo-cd]], [[findings/argo-cd-applications-use-three-cascade-finalizer-names-and-a-non-cascading-delete-removes-the-finalizer]]
