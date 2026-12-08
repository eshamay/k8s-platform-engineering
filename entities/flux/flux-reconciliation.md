---
title: "Flux: Reconciliation and drift"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/flux]]"
sources:
  - id: research-gap-b1-recheck-flux-k8s
    hash: c78dc9a9635e
    ingested: 2026-11-26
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
  - id: research-reconciliation-loop
    hash: df7d66206baf
    ingested: 2026-11-25
  - id: research-idempotency
    hash: 4704ffd77903
    ingested: 2026-11-25
  - id: research-pitfalls-and-case-studies
    hash: 9407913c2448
    ingested: 2026-11-25
  - id: research-gap-g3-reconcile-defaults
    hash: b7be7201239c
    ingested: 2026-11-26
---

# Flux: Reconciliation and drift

## Declarative behavior details

The concepts page defines sources that produce artifacts, which Kustomization and HelmRelease objects apply, with reconciliation on an interval that reverts manual changes unless suspended. The Kustomization API adds a per-object prune opt-out annotation, a deletion policy (MirrorPrune, Delete, WaitForTermination, Orphan), and `force`, which should be set only temporarily because it can cause downtime. The concepts page says the default interval is five minutes, while the Kustomization API page marks `.spec.interval` as required and only recommends a 60 second minimum. Correction 2026-11-26: no controller-side default exists, so the five-minute figure is not a default, see [findings/the-flux-concepts-page-says-five-minutes-by-default-but-the-kustomization-and-helmrelease-references-require-the-interval-and-set-no-default](../../findings/the-flux-concepts-page-says-five-minutes-by-default-but-the-kustomization-and-helmrelease-references-require-the-interval-and-set-no-default.md). [sources/research-declarative-vs-imperative](../../sources/research-declarative-vs-imperative.md) See [comparisons/flux-versus-argo-cd-drift-and-prune-defaults](../../comparisons/flux-versus-argo-cd-drift-and-prune-defaults.md) and [examples/git-driven-cluster-reconciliation-with-flux-and-argo-cd](../../examples/git-driven-cluster-reconciliation-with-flux-and-argo-cd.md).

## Interval, retry, and suspend

The Kustomization `.spec.interval` (required, with a recommended minimum of 60 seconds that the CRD does not enforce) re-fetches, builds, and applies on a schedule, with a server-side apply dry run each cycle for drift detection. `.spec.retryInterval` governs failures, reconcile also runs immediately on source revision or metadata changes, `.spec.suspend` stops applying and drift detection, and `.spec.force` recreates objects on immutable-field conflicts. [sources/research-level-triggered-vs-edge-triggered](../../sources/research-level-triggered-vs-edge-triggered.md) See [comparisons/reconcile-cadence-and-off-switches-across-tools](../../comparisons/reconcile-cadence-and-off-switches-across-tools.md) and [examples/gitops-reverts-a-hand-edited-deployment](../../examples/gitops-reverts-a-hand-edited-deployment.md).

## Convergence behavior

Flux re-reconciles a Kustomization at `spec.interval` (required, recommended minimum 60 seconds), uses a server-side apply dry run to detect drift, reconciles immediately when the generation or source revision changes, and separates `retryInterval` for failures. `dependsOn` makes dependents wait for Ready, and `wait` and `healthChecks` define readiness. `force` handles immutable fields at the risk of downtime. [sources/research-eventual-consistency-and-convergence](../../sources/research-eventual-consistency-and-convergence.md) See [examples/flux-dependson-and-health-checks-gate-rollout](../../examples/flux-dependson-and-health-checks-gate-rollout.md) and [findings/drift-detection-latency-is-the-interval](../../findings/drift-detection-latency-is-the-interval.md).

## Helm drift detection and field ownership

A HelmRelease has `spec.driftDetection.mode` with `disabled` (the default), `warn`, and `enabled`. The controller runs a server-side dry-run apply of the stored Helm manifest and patches differences, ignore rules take JSON Pointers with optional target selectors, and `.spec.interval` sets the cadence. Since Flux v2.2.0 this is a per-release option and no longer a controller-wide feature gate. The Kustomization `ssa` annotation (`IfNotPresent`, `Ignore`) opts single objects out. A community discussion shows the dry-run failing after a `kubectl edit` of a Service port, with `--override-manager` reported as the fix. [sources/research-self-healing-and-drift-detection](../../sources/research-self-healing-and-drift-detection.md) See [examples/flux-helmrelease-drift-correction-blocked-by-edited-service-port](../../examples/flux-helmrelease-drift-correction-blocked-by-edited-service-port.md), [findings/field-ownership-blocks-drift-correction](../../findings/field-ownership-blocks-drift-correction.md), [comparisons/exemption-and-ignore-controls-across-tools](../../comparisons/exemption-and-ignore-controls-across-tools.md), and [entities/tofu-controller](../tofu-controller.md).

## Interval, retry, and timing in the reconciliation-loop dossier

The Kustomization reference describes `spec.interval` as the required periodic reconcile cadence with a recommended 60 second minimum, `retryInterval` as the delay after failures (defaulting to `interval`), `timeout` as the bound on build, apply, and health-check work, and `suspend` as the switch that pauses reconciliation and drift correction. Jitter can spread many Kustomizations, and a manual reconcile can be requested by annotation. The dossier read only the first 100,000 of about 121,600 characters of the page. [sources/research-reconciliation-loop](../../sources/research-reconciliation-loop.md) See [examples/flux-kustomization-interval-and-retry-interval-set-the-loop-timing](../../examples/flux-kustomization-interval-and-retry-interval-set-the-loop-timing.md) and [concepts/reconciliation-loop](../../concepts/reconciliation-loop.md).

## Repeated apply as idempotency

The idempotency dossier treats the Kustomization as scheduled, repeated apply: each `.spec.interval` runs a server-side apply dry-run to detect and correct drift, a new revision or generation is handled immediately, `.spec.prune` garbage-collects dropped objects with a `prune: disabled` annotation as protection, `.spec.retryInterval` retries failures, and jitter avoids load spikes. Conflicting field ownership is the signal that another actor changed the object. The dossier's quoted example uses a ten-minute interval, which is an example and not a stated default. [sources/research-idempotency](../../sources/research-idempotency.md) See [concepts/idempotency](../../concepts/idempotency.md).

## Ignore rules for drift fights in the pitfalls dossier

The pitfalls dossier reports that kustomize-controller reverts any field another controller changes, such as HPA replicas or a cainjector-written `caBundle`, and that a Flux user hit a SEV2 when Flux, the HPA, and the cluster autoscaler looped. Flux added a Kustomization `.spec.ignore` list of JSON Pointer paths with an optional target selector. Flux strips the field when another server-side apply manager owns it and adopts the live value when it is the sole owner. Ignored fields do not trigger reconciliation, `flux diff` honours the rules, and Git changes to an ignored field are no longer applied. See [examples/flux-resetting-hpa-replicas-caused-a-sev2-scaling-loop-until-ignore-rules-existed](../../examples/flux-resetting-hpa-replicas-caused-a-sev2-scaling-loop-until-ignore-rules-existed.md), [findings/ignoring-a-field-in-flux-or-argo-cd-means-git-changes-to-it-are-no-longer-applied](../../findings/ignoring-a-field-in-flux-or-argo-cd-means-git-changes-to-it-are-no-longer-applied.md), [concepts/pitfalls-and-case-studies](../../concepts/pitfalls-and-case-studies.md), and [sources/research-pitfalls-and-case-studies](../../sources/research-pitfalls-and-case-studies.md). URL: https://fluxcd.io/blog/2026/08/ignore-rules-drift-detection/.

## Interval default and drift wording in the reconcile-defaults dossier

The 2026-11-26 verification settles the default question. `.spec.interval` is required on both the Kustomization and the HelmRelease, the CRD Go type carries only a duration-format pattern with no default and no minimum, and the reference says "The minimum value should be 60 seconds", which is a recommendation. The `flux create` command's global `--interval` flag defaults to one minute, which is the only default found. The concepts page's "every five minutes by default" therefore matches no controller behavior, and the ten-minute figure in the reference is an example of drift-check cadence. Drift correction happens on the interval (the reference says reconciliation applies the Kustomization "correcting any existing drift"), source or spec changes are handled instantly outside the interval, `retryInterval` defaults to `.spec.interval`, and the controller can be configured with jitter whose value was not read. A guide example uses `interval: 60m0s` with the comment "detect drift and undo kubectl edits every hour". [sources/research-gap-g3-reconcile-defaults](../../sources/research-gap-g3-reconcile-defaults.md) See [findings/the-flux-concepts-page-says-five-minutes-by-default-but-the-kustomization-and-helmrelease-references-require-the-interval-and-set-no-default](../../findings/the-flux-concepts-page-says-five-minutes-by-default-but-the-kustomization-and-helmrelease-references-require-the-interval-and-set-no-default.md) and [comparisons/reconcile-cadence-and-off-switches-across-tools](../../comparisons/reconcile-cadence-and-off-switches-across-tools.md).

## Interval jitter, five-minute wording, and helm-controller from the Flux and Kubernetes recheck

Correction note, 2026-11-26: the sentence in the components section that Kustomizations reconcile every 5 minutes by default was wrong as a controller statement, because `.spec.interval` is required and no controller supplies a default. It is replaced in place above. The controller does apply jitter: `--interval-jitter-percentage` defaults to 5 and is symmetric, so every requeue varies by plus or minus 5 percent of the interval, in both kustomize-controller and helm-controller ([findings/flux-controllers-jitter-reconcile-intervals-by-plus-or-minus-5-percent-by-default](../../findings/flux-controllers-jitter-reconcile-intervals-by-plus-or-minus-5-percent-by-default.md)). The concepts page's five-minute sentence replaced "one minute" in a docs commit on 2022-08-10 with no stated reason ([findings/the-flux-concepts-page-five-minute-sentence-replaced-one-minute-in-an-august-2022-docs-commit-with-no-stated-reason](../../findings/the-flux-concepts-page-five-minute-sentence-replaced-one-minute-in-an-august-2022-docs-commit-with-no-stated-reason.md)). The earlier line that the jitter value was not read is now answered. The kustomize-controller options page documents both `--override-manager` (takes over only after a successful dry-run) and `--override-manager-before-dry-run`. The helm-controller `--override-manager` flag is confirmed since v1.5.0 (2026-02-20), HelmRelease install defaults to server-side apply, and drift detection stays disabled by default ([findings/helm-4-defaults-to-server-side-apply-for-new-releases-and-helm-controller-keeps-the-previous-method-on-upgrade](../../findings/helm-4-defaults-to-server-side-apply-for-new-releases-and-helm-controller-keeps-the-previous-method-on-upgrade.md)). The statement that drift detection has been a per-release option since Flux v2.2.0 was not rechecked and stays unverified. [sources/research-gap-b1-recheck-flux-k8s](../../sources/research-gap-b1-recheck-flux-k8s.md)
