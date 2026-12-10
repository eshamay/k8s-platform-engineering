---
title: An Argo CD hook Job with ttlSecondsAfterFinished can vanish before Argo CD reads its result
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-sync-phases-waves-and-hooks
    hash: 543bc858d66b
    ingested: 2026-12-10
aliases: []
tags: [pitfall, argo-cd, hooks, ttl, cleanup, kubernetes-ttl-controller]
confidence: high
---

# An Argo CD hook Job with ttlSecondsAfterFinished can vanish before Argo CD reads its result

## Observation

The Argo CD user guide warns to use the `argocd.argoproj.io/hook-delete-policy` annotation to clean up hooks and to avoid `ttlSecondsAfterFinished` on hook Jobs. The reason it gives is that Argo CD must read the Job to learn how the phase went. If Kubernetes deletes the Job first, "the sync can end up waiting for a hook that is not there any more". [[sources/argo-cd-sync-phases-waves-and-hooks]]

## Two cleanup owners

Cleanup of a hook has two possible owners, and they do not coordinate. The delete policy belongs to Argo CD and runs inside the sync: `HookSucceeded` deletes the hook after success, `HookFailed` after failure, and `BeforeHookCreation` before the next run creates it again. The guide says `BeforeHookCreation` is assumed when no policy is set. The TTL belongs to the Kubernetes Job controller and runs on a clock that is unrelated to the sync. The guide does not give a timing example, so how short a TTL has to be to race a sync is not stated.

## How this relates to deletion in general

This is the same class as a finalizer or garbage collector acting on an object a controller still needs to observe, see [[concepts/finalizers]] for the Kubernetes deletion mechanics. The guide's advice is to keep one owner for hook lifetime: Argo CD.

## Related

[[entities/argo-cd]], [[findings/argo-cd-presync-hooks-run-before-the-same-application-s-secrets-and-on-every-sync-and-only-the-hook-resource-decides-success]]
