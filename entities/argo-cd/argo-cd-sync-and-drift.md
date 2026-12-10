---
title: "Argo CD: Sync, polling and drift"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/argo-cd]]"
sources:
  - id: research-declarative-vs-imperative
    hash: 570767ba4095
    ingested: 2026-11-25
  - id: research-level-triggered-vs-edge-triggered
    hash: 27a34aa0de59
    ingested: 2026-11-25
  - id: research-eventual-consistency-and-convergence
    hash: bb35eafbd239
    ingested: 2026-11-25
  - id: research-self-healing-and-drift-detection
    hash: 98edc2019c6b
    ingested: 2026-11-25
  - id: research-operator-pattern
    hash: eab72eca2e1b
    ingested: 2026-11-25
  - id: research-reconciliation-loop
    hash: df7d66206baf
    ingested: 2026-11-25
  - id: research-idempotency
    hash: 4704ffd77903
    ingested: 2026-11-25
  - id: research-gap-g3-reconcile-defaults
    hash: b7be7201239c
    ingested: 2026-11-26
  - id: research-gap-b1-unverified-claims
    hash: d152f98abb04
    ingested: 2026-11-26
  - id: research-gap-m7-operators-idempotency
    hash: 6c986668a6dc
    ingested: 2026-11-26
  - id: research-gap-o4-config-connector-ack
    hash: c0d708f1d445
    ingested: 2026-11-26
---

# Argo CD: Sync, polling and drift

## Automated sync policy

Automated sync applies Git state when an application is OutOfSync. Pruning and self-heal are off by default, a failed sync is not retried for the same commit and parameters, allow-empty protection prevents pruning everything, and rollback is blocked while auto-sync is on. Multi-source applications with self-heal can trigger unexpected syncs. Intuit built Argo CD to manage deployment complexity in an auditable way. [[sources/research-declarative-vs-imperative]] See [[comparisons/flux-versus-argo-cd-drift-and-prune-defaults]], [[examples/intuit-argo-cd-gitops-origin]], and [[findings/defaulting-and-drift-reconcile-loops]].

## Polling interval and jitter

Argo CD polls on `timeout.reconciliation` in the `argocd-cm` ConfigMap, which the documentation gives as 120 seconds plus up to 60 seconds of jitter in v3.0.0 and later (v2.x defaulted to a flat 180 seconds, see [[findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes]]). With self-heal enabled it reverts manual `kubectl edit` changes, and it does not retry a failed automated sync of the same commit and parameters. [[sources/research-level-triggered-vs-edge-triggered]] See [[comparisons/reconcile-cadence-and-off-switches-across-tools]] and [[examples/gitops-reverts-a-hand-edited-deployment]].

## Convergence behavior

Self-heal syncs after a default delay of about 5 seconds when live state drifts from Git, prune is off by default, retries use configurable exponential backoff with unlimited retries possible, and a failed sync of the same commit and parameters is not retried unless self-heal is on. Sync order is phase, wave, kind, then name, and each wave must be Healthy before the next. [[sources/research-eventual-consistency-and-convergence]] See [[examples/argo-cd-sync-waves-order-crds-operators-and-workloads]] and [[comparisons/retry-and-backoff-controls-across-tools]].

## Self-heal, diffing, and incremental adoption

`selfHeal` re-syncs after a default 5-second timeout, a sync runs only when the app is OutOfSync, and rollback is disallowed under automated sync. The diffing customization page explains false OutOfSync status from mutating webhooks, HPA field rewrites, non-deterministic Helm templates, and dropped unknown fields, and offers `ignoreDifferences` by JSON pointer, JQ path, or `managedFieldsManagers`. Akuity describes manual sync for risky workloads during adoption and self-heal for stateless apps. [[sources/research-self-healing-and-drift-detection]] See [[examples/argo-cd-app-of-apps-out-of-sync-from-image-updater]], [[examples/incremental-gitops-adoption-with-manual-sync-and-self-heal]], [[findings/controllers-fighting-over-fields-cause-revert-loops]], and [[comparisons/exemption-and-ignore-controls-across-tools]].

## Coverage gap in the operator-pattern dossier

The operator-pattern dossier fetched no page on Argo CD, so how its controllers handle failures and how it maps onto the one-controller-per-concern guidance is not covered by that source. [[sources/research-operator-pattern]] See [[open-knowledge-gaps]].

## Reconcile timing and failure policy in the reconciliation-loop dossier

Automated sync polls on `timeout.reconciliation`, default 120 seconds plus 60 seconds of jitter (v2.x and some stale pages say 3 minutes, see [[findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes]]), self-heal re-syncs on divergence with a default 5 second delay, and prune is off by default. Automated sync does not retry a failed sync of the same commit and parameters unless retry is configured, which differs from the controller-runtime default of retrying with backoff. [[sources/research-reconciliation-loop]] See [[examples/argo-cd-does-not-retry-a-failed-sync-of-the-same-commit-unless-retry-is-configured]].

## Self-heal and retry as idempotency

The automated sync page says self-heal is off by default, pruning is blocked from leaving an application empty unless `allowEmpty` is set, and a failed sync can retry with exponential backoff using `limit`, `duration`, `factor`, and `maxDuration`. In multi-source applications, disabling self-heal does not guarantee that live changes persist. [[sources/research-idempotency]] See [[concepts/idempotency]] and [[findings/blind-retries-duplicate-side-effects-when-the-cloud-api-is-not-idempotent]].

## Default polling across versions in the reconcile-defaults dossier

The default `timeout.reconciliation` was 180 seconds from v2.5.0 through v2.14.0 (the `timeout.reconciliation.jitter` key appears from v2.10.0 with default 0) and is 120 seconds plus 60 seconds of jitter from v3.0.0 through v3.6.0, in both the manifest example and the controller constants. The v3.0.0 FAQ calls it a "default maximum polling interval ... 3 minutes (120 seconds + 60 seconds jitter)", so a polling pass lands between 120 and 180 seconds in v3.x, and the v3.2.0 high-availability page still says 3m. The reason for the change is not verified, and a pull request merged on 2026-07-31 changes how a value of 0 is handled (title only read). [[sources/research-gap-g3-reconcile-defaults]] See [[findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes]].

## Polling jitter

Pull request 22342 (merged 2025-03-13) added the 60 second default jitter and states that the maximum default stays at 3 minutes. The v3.6.3 FAQ gives the default as 120 seconds plus up to 60 seconds of jitter. The reason for the jitter beyond keeping that ceiling is not stated. See [[findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes]] and [[sources/research-gap-b1-unverified-claims]].

## Failure handling as an operator (m7 dossier)

The architecture page splits Argo CD into an API server, a repository server, and an application controller, with ApplicationSet as a separate controller. Failed syncs retry with exponential backoff (`limit`, `duration`, `factor`, `maxDuration`, `-1` for unlimited), self-heal re-attempts after a 5 second default timeout, and health rules mark error-state containers Degraded. The pages read do not reference one-controller-per-concern guidance. See [[findings/argo-cd-and-config-connector-document-bounded-exponential-backoff-and-status-based-health-for-failure-handling]]. [[sources/research-gap-m7-operators-idempotency]]

## Automated-sync and deletion defaults re-read (o4 dossier)

The o4 dossier re-read the automated-sync, sync-options, and application-deletion pages at `master` (v3.6.3 released 2026-11-24). Prune and self-heal are off unless set, a failed sync is not retried for the same commit and parameters, the self-heal delay is 5 seconds, `manualDefaults` turns manual prune on, and prune and cascade deletion default to foreground propagation. Pruning reverses wave order, but whether cascade application deletion honors waves was not found, see [[findings/a-config-connector-design-document-says-a-child-whose-parent-was-deleted-first-sticks-on-dependencynotfound-and-no-read-documentation-describes-ordered-teardown]]. [[sources/research-gap-o4-config-connector-ack]]
