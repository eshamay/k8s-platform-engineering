---
title: Argo CD PreSync hooks run before the same Application's Secrets and on every sync, and only the hook resource decides success
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-sync-phases-waves-and-hooks
    hash: 543bc858d66b
    ingested: 2026-12-10
aliases: []
tags: [pitfall, argo-cd, hooks, presync, sync-waves, migration, ordering]
confidence: high
---

# Argo CD PreSync hooks run before the same Application's Secrets and on every sync, and only the hook resource decides success

## Observation

The Argo CD user guide lists four drawbacks of a hook that talks to something outside the cluster, using a database migration as the example. First, "A PreSync hook is applied before everything in the Sync phase", which includes a Secret, ConfigMap or ServiceAccount that belongs to the same Application. A hook that reads its password from such a Secret sees the old value, or fails if the Secret does not exist yet, and the guide says this usually shows up the first time the password is rotated. Second, hooks run on every sync, including a self-heal, a manual sync from the UI, and a sync caused by a change to an unrelated part of the Application, so whatever the hook does has to be safe to run twice. Third, Argo CD looks only at the hook resource: a Job that exits 0 marks the phase successful and later waves proceed, even if the database ended in a state the application does not expect. Fourth, the sync operation and the Application's `Progressing` status stay open for as long as the hook runs, so a long migration can reach the operation timeout while the hook is still going, and ending the operation does not stop what the hook started. [[sources/argo-cd-sync-phases-waves-and-hooks]]

## Fixes the guide gives

Keep hook credentials outside the Application, or make the Secret a hook too with a lower sync wave so it lands first. Use a migration tool that records what it has applied, and make hand-written scripts do the same. For state Argo CD should track, use a custom resource with a controller and a custom health check so the next wave waits for `Healthy` and not for a process to exit. Hand long or multi-step work to a controller or workflow engine that reports its own progress.

## Why it matters

The ordering rule is phase first, then wave, so a wave number on a Secret in the `Sync` phase cannot move it ahead of a `PreSync` hook. Only a hook-annotated Secret, which joins the `PreSync` phase, can be ordered ahead by wave. [[findings/argo-cd-self-heal-runs-a-partial-sync-that-skips-hooks-according-to-one-author-so-a-migration-hook-can-be-missed]] is the opposite risk: the guide says hooks run on every sync and not during a selective sync, and one author says self-heal skipped a migration hook. Flux has no equivalent trap on this point in the wiki's sources, because it orders whole Kustomizations with `dependsOn` and has no per-sync hook phase, see [[comparisons/argo-cd-phases-and-waves-versus-flux-dependson-health-checks-and-wait]].

## Related

[[examples/argo-cd-presync-hook-job-runs-a-database-migration-in-wave-minus-one]], [[entities/argo-cd]], [[findings/ordering-and-dependency-failures]], [[findings/misleading-readiness-and-stale-status]]
