---
title: "Source: Argo CD user guide, Sync Phases and Waves (resource hooks)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-sync-phases-waves-and-hooks
    hash: 543bc858d66b
    ingested: 2026-12-10
aliases: [argo-cd-sync-phases-waves-and-hooks]
tags: [argo-cd, sync-waves, hooks, presync, postsync, syncfail, predelete, postdelete, ordering]
confidence: high
---

> [!NOTE]
> Raw file: `raw/argo-cd-sync-phases-waves-and-hooks`, the Argo CD user-guide page https://github.com/argoproj/argo-cd/blob/master/docs/user-guide/sync-waves.md (rendered at https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/), read at commit 7dd93473823a50d2b5bb4f6c133d355a441e246b on the master branch and fetched 2026-12-10 through `gh api`.<br>
> The raw file also holds `docs/user-guide/resource_hooks.md`, which is now a one-line stub saying "This page has moved" and pointing at `sync-waves.md`. The hooks text lives in `sync-waves.md`, so that is the page that answers the question an earlier fetch of `resource_hooks.md` on the `main` branch could not (it returned 404).<br>
> The page is documentation, not a measurement. It gives no figures on how long hooks or waves take beyond the 2-second wave delay, and it names no versions for `PreDelete`.

## Citation

"Sync Phases and Waves", Argo CD user guide, `docs/user-guide/sync-waves.md`, with the stub `docs/user-guide/resource_hooks.md`. https://github.com/argoproj/argo-cd/blob/master/docs/user-guide/sync-waves.md

## Summary

Argo CD orders what a sync applies in two layers. Phases are the coarse layer: a resource carrying the `argocd.argoproj.io/hook` annotation is assigned to `PreSync`, `Sync`, `PostSync`, `SyncFail`, `PreDelete`, `PostDelete`, or `Skip`, and a comma-separated list assigns several. Hooks can be any Kubernetes kind, though Pod, Job and Argo Workflows are typical. Waves are the fine layer: the `argocd.argoproj.io/sync-wave` annotation holds an integer, lowest first, defaulting to 0 and allowed to go negative. The page says a sync orders resources by phase, then wave, then kind (namespaces first, then other Kubernetes resources, then custom resources), then name.

A failed hook in `PreSync` stops the whole sync and marks it failed, and the page suggests an essential check as a `PreSync` hook and smoke tests as `PostSync` hooks. A `SyncFail` hook runs when the operation fails and is meant for cleanup, and if it fails too, Argo CD only marks the operation failed. Hooks do not run during a selective sync. Pruning reverses the wave order, so higher waves are pruned first, and a failed prune in a wave stops processing of the lower waves.

Hook cleanup uses `argocd.argoproj.io/hook-delete-policy` with `HookSucceeded`, `HookFailed` or `BeforeHookCreation`, and the last one is assumed when nothing is set. A warning says to avoid `ttlSecondsAfterFinished` on hook Jobs, because Kubernetes can delete the Job before Argo CD reads its result. `PreDelete` hooks run only when the whole Application is deleted, and a failure blocks the deletion with a `DeletionError` condition. `PostDelete` hooks run after all resources are gone, and a failure leaves the Application CR with a `DeletionError`.

Between waves Argo CD waits, 2 seconds by default and set through `ARGOCD_SYNC_WAVE_DELAY`, so other controllers can react to the spec just applied and so that health is not assessed against a stale object. The next wave to apply is the first one in which any resource is out of sync or unhealthy. An unhealthy resource in an early wave can keep the app from ever becoming healthy, and `SkipHealthCheck=true` in `sync-options` lets later waves proceed. A section called "Things to keep in mind" warns that a `PreSync` hook runs before same-Application Secrets and ConfigMaps, that hooks run on every sync and so must be safe to run twice, that only the hook resource decides whether the phase worked, and that a long hook keeps the sync open and `Progressing`.

Findings, examples and the comparison from this source: [[findings/argo-cd-presync-hooks-run-before-the-same-application-s-secrets-and-on-every-sync-and-only-the-hook-resource-decides-success]], [[findings/an-argo-cd-hook-job-with-ttlsecondsafterfinished-can-vanish-before-argo-cd-reads-its-result]], [[findings/a-failing-argo-cd-predelete-or-postdelete-hook-blocks-application-deletion-with-a-deletionerror]], [[examples/argo-cd-presync-hook-job-runs-a-database-migration-in-wave-minus-one]], [[examples/argo-cd-hook-skip-annotation-works-around-a-stuck-ingress-nginx-admission-job]], and [[comparisons/argo-cd-phases-and-waves-versus-flux-dependson-health-checks-and-wait]].

## Key claims

- "Executes prior to the application of the manifests." — Hook types table, `PreSync`
- "Executes after all `Sync` hooks completed and were successful, a successful application, and all resources in a `Healthy` state." — Hook types table, `PostSync`
- "Executes when the sync operation fails." — Hook types table, `SyncFail`
- "_Available starting in v2.10._" — Hook types table, `PostDelete` (the `PreDelete` row carries no version)
- "Hooks marked with Skip will not be applied." — How phases work
- "If any of them fails the whole sync process will stop and will be marked as failed" — How phases work, step 1, `PreSync`
- "Hooks do not run during a selective sync operation." — How phases work
- "If a SyncFail hook itself fails, Argo CD does not take any additional action beyond marking the overall operation as failed." — How phases work
- "During pruning, the wave order is reversed from the creation order. Resources in higher waves are pruned first." — How phases work
- "Note that if no deletion policy is specified, Argo CD will automatically assume `BeforeHookCreation` rules." — Hook lifecycle and cleanup
- "Stick to the hook-delete-policy annotation for cleaning up hooks and avoid `ttlSecondsAfterFinished`" — Hook lifecycle and cleanup, warning (the sentence continues on the next line "on hook Jobs.")
- "Argo CD waits for all PreDelete hooks to reach a Healthy state before proceeding with deletion" — PreDelete Hooks, Behavior, step 3
- "The Application will remain in a deleting state with a `DeletionError` condition" — PreDelete Hooks, Failure Handling
- "Hooks and resources are assigned to wave 0 by default." — How sync waves work
- "The current delay between each sync wave is 2 seconds and can be configured via the environment variable ARGOCD_SYNC_WAVE_DELAY." — How sync waves work
- "When Argo CD starts a sync, it orders the resources in the following precedence:" — Combining Sync waves and hooks (the list that follows is phase, wave, kind, name)
- "This is the first number where any resource is out-of-sync or unhealthy." — Combining Sync waves and hooks
- "Because an application can have resources that are unhealthy in the first wave, it may be that the app can never get to healthy." — Combining Sync waves and hooks
- "Pre-sync and post-sync can only contain hooks." — How Do I Configure Phases?
- "A PreSync hook is applied before everything in the Sync phase, and that includes any Secret, ConfigMap, or ServiceAccount that belongs to the same Application." — Initialize or migrate a database, Things to keep in mind
- "Hooks also run on every sync, not only when something they care about has changed." — Initialize or migrate a database, Things to keep in mind
- "Keep in mind that Argo CD only looks at the hook resource to decide whether the phase worked." — Initialize or migrate a database, Things to keep in mind
- "argocd.argoproj.io/hook: Skip" — Work around ArgoCD sync failure, the ingress-nginx admission webhook example

## Open questions

- The page gives no release for `PreDelete` hooks, while it dates `PostDelete` to v2.10, so the release that added `PreDelete` is not established here.
- The page says the wave delay is "currently" 2 seconds, and it does not say how a delay interacts with a large number of waves or with the time a controller needs to publish status.
- Whether Argo CD self-heal counts as a selective sync for the "Hooks do not run during a selective sync operation" rule is not stated. See [[findings/argo-cd-self-heal-runs-a-partial-sync-that-skips-hooks-according-to-one-author-so-a-migration-hook-can-be-missed]].
- The page does not say how Argo CD orders hooks that share a phase and wave beyond the kind and name rule, or whether two hooks in one phase run in parallel.
