---
title: An Argo CD PreSync hook Job runs a database migration in wave -1
type: example
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-sync-phases-waves-and-hooks
    hash: 543bc858d66b
    ingested: 2026-12-10
aliases: []
tags: [argo-cd, hooks, presync, sync-waves, migration, job]
confidence: high
---

# An Argo CD PreSync hook Job runs a database migration in wave -1

## Scenario

An application needs a schema migration to finish before the new version is applied. The Argo CD user guide shows a batch `Job` named `db-migrate` with three annotations: `argocd.argoproj.io/hook: PreSync`, `argocd.argoproj.io/hook-delete-policy: HookSucceeded`, and `argocd.argoproj.io/sync-wave: '-1'`. Its container runs `psql` against a named host with a password read from a Secret called `db-migrate-credentials`, and `restartPolicy: Never` with `backoffLimit: 1` keeps retries low. [[sources/argo-cd-sync-phases-waves-and-hooks]]

## What each annotation does

`PreSync` puts the Job in the phase that runs before the manifests are applied, so a failure stops the sync before the new version is rolled out. The wave `-1` orders the Job among other `PreSync` resources, which matters when something else in that phase, such as a hook-annotated Secret, must exist first. `HookSucceeded` deletes the Job after a successful sync, so the next sync creates a fresh one instead of colliding with the old name.

## What can go wrong

The guide follows the example with four cautions: the Secret that belongs to the same Application lands after the hook, the Job runs again on every sync, success means only that the Job exited 0, and a long migration keeps the sync open and `Progressing`. They are recorded as [[findings/argo-cd-presync-hooks-run-before-the-same-application-s-secrets-and-on-every-sync-and-only-the-hook-resource-decides-success]]. A separate report says self-heal can skip the hook, see [[findings/argo-cd-self-heal-runs-a-partial-sync-that-skips-hooks-according-to-one-author-so-a-migration-hook-can-be-missed]].

## Lesson

A hook is a run-to-completion step in the sync, not a managed resource with a lifecycle of its own. The comparison with Flux, which expresses the same intent as a dependency between Kustomizations, is in [[comparisons/argo-cd-phases-and-waves-versus-flux-dependson-health-checks-and-wait]]. See also [[entities/argo-cd]] and [[examples/argo-cd-sync-waves-order-crds-operators-and-workloads]].
