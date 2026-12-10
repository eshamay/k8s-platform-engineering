---
title: "Crossplane: Reconciliation and drift"
type: entity
status: active
created: 2026-11-25
updated: 2026-12-10
facet_of: "[[entities/crossplane]]"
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
  - id: research-reconciliation-loop
    hash: df7d66206baf
    ingested: 2026-11-25
  - id: research-idempotency
    hash: 4704ffd77903
    ingested: 2026-11-25
  - id: research-informers-reflectors-and-workqueues
    hash: f9de5ca73ab6
    ingested: 2026-11-25
  - id: research-gap-g3-reconcile-defaults
    hash: b7be7201239c
    ingested: 2026-11-26
  - id: research-gap-g1-operator-loop-failures
    hash: baca2cdf965d
    ingested: 2026-11-26
  - id: research-gap-g1-leaked-resources-adoption
    hash: 472b18eb451a
    ingested: 2026-11-26
  - id: research-gap-m7-operators-idempotency
    hash: 6c986668a6dc
    ingested: 2026-11-26
  - id: crossplane-pods-guide
    hash: acc73d5ef3c1
    ingested: 2026-12-10
---

# Crossplane: Reconciliation and drift

## Declarative framing

The Crossplane documentation says a Composition "composes individual resources together into a larger, reusable, solution," with an XRD defining the composite schema and functions computing desired composed resources. The 2018-era announcement described a "universal declarative-style API for cloud computing" built on claims and classes, which differs from the current composite resource, composition, and function model. [[sources/research-declarative-vs-imperative]] See [[examples/platform-team-self-service-apis-with-crossplane-and-kro]].

## Reconcile cadence

A provider re-reconciles each managed resource, compares `forProvider` to the external resource, and acts according to `managementPolicies` such as Observe, Update, and LateInitialize. A poll interval and a pause annotation control cadence, but the v2.5 Pods guide states a default polling rate of one minute and an hourly full re-check, with providers using their own flags, see [[entities/crossplane/crossplane-compositions#Update from the v2.5 verification pass (2026-11-26)|entities/crossplane/crossplane-compositions#update-from-the-v25-verification-pass-2026-11-26]]. [[sources/research-level-triggered-vs-edge-triggered]] See [[comparisons/reconcile-cadence-and-off-switches-across-tools]] and [[examples/cloud-console-changes-reverted-by-provider-controllers]].

The master Pods guide splits the triggers. Managed resources are watched for spec changes and deletion but polled for changes in the external system, so the poll interval (one minute by default, `--poll-interval`, or the `crossplane.io/poll-interval` annotation per resource) is the latency for noticing external drift, and a separate sync interval (one hour by default, `--sync-interval`) re-checks every resource. The core pod reconciles only core components, including composites, while each provider reconciles its own managed resources and uses its own `--max-reconcile-rate`. With real-time compositions the poll interval is not used for composed resources. See [[findings/crossplane-watches-managed-resources-for-spec-changes-and-deletion-but-polls-them-to-see-external-drift]], [[findings/crossplane-real-time-compositions-watch-every-composed-resource-and-switch-off-poll-interval-for-composites]], and [[sources/crossplane-pods-guide]].

## Convergence behavior

Managed resources report `Synced` and `Ready`, can set a poll interval per resource by annotation, link to the cloud identifier with the external-name annotation, and back off on errors. The convergence dossier did not state the default poll interval or backoff values. Correction 2026-11-26: the poll interval defaults to 1 minute in crossplane-runtime and core and to 10 minutes in Upjet providers, see [[findings/crossplane-poll-interval-defaults-differ-by-layer-with-one-minute-in-core-and-runtime-and-ten-minutes-in-upjet-providers]]. [[sources/research-eventual-consistency-and-convergence]] See [[examples/crossplane-database-claim-reports-synced-and-ready]].

## Drift behavior of managed resources

`spec.forProvider` is the source of truth and external edits are reverted. `managementPolicies` limit actions (Observe gives read-only adoption), the poll interval is configurable, `crossplane.io/paused` stops reconciliation, and finalizers delete external resources first. The design one-pager keeps provider-defaulted fields optional in spec, with `LateInitialize` filling them without false drift. [[sources/research-self-healing-and-drift-detection]] See [[examples/crossplane-managed-resource-enforces-forprovider-and-observes-adopted-resources]], [[findings/late-initialized-fields-create-false-drift]], and [[comparisons/drift-detection-mechanisms-across-tools]]. Crossplane drift pitfalls such as conflicts with autoscalers were not covered.

## Observe, Create, Update, Delete and create tracking

The managed resource design one-pager describes a CRUD-style external client (Observe, Create, Update, Delete) with `spec.forProvider` for desired state and `status.atProvider` for observed provider state. The managed resources documentation adds create-tracking annotations that prevent a repeated or leaked create when the status write fails, the `crossplane.io/paused` annotation, `managementPolicies`, and `deletionPolicy` with `Delete` or `Orphan`. [[sources/research-reconciliation-loop]] See [[findings/a-create-that-succeeds-while-the-status-write-fails-can-leak-an-external-resource]] and [[concepts/reconciliation-loop]].

## Idempotency and external names

The idempotency dossier adds detail on how Crossplane keeps creates safe. The managed resources documentation treats `spec.forProvider` as the source of truth, keeps a stable `crossplane.io/external-name` (a VPC named `my-test-vpc` has external name `vpc-01353cfe93950a8ff`) for Observe, Update, and Delete, offers `initProvider` for creation-only settings, and lets `managementPolicies` grant any subset of Observe, Create, Update, Delete, and LateInitialize, where an empty list pauses the resource. A provider writes `external-create-pending` before a cloud create and stops with "cannot determine creation result" when the outcome is unknown, which needs a human to remove the annotation. Issue 1863 on the annotation's role was closed without a decision. [[sources/research-idempotency]] See [[findings/an-ambiguous-create-result-halts-reconciliation-until-a-human-intervenes]], [[findings/external-identity-takes-different-forms-across-cloud-apis]], [[examples/crossplane-initprovider-lets-an-autoscaler-own-node-group-size]], [[entities/crossplane-provider-btp]], and [[comparisons/ambiguous-create-and-adoption-strategies-across-crossplane-sap-ack-and-config-connector]].

## Reconcile rate as an external API budget

Crossplane issue 2595 led to a `--max-reconcile-rate` flag, merged for Crossplane 1.6 and adopted by providers, that caps reconciles per second and stands in for the cloud API call rate. It replaced scattered knobs (`QPS`, `PollInterval`, `MaxConcurrentReconciles`, `RateLimiter`). Crossplane's current performance guide was not read, so present defaults are unknown. [[sources/research-informers-reflectors-and-workqueues]] See [[examples/crossplane-max-reconcile-rate-turns-reconcile-rate-into-an-api-call-budget]].

## Poll interval defaults in the reconcile-defaults dossier

The managed reconciler in crossplane-runtime defaults to a 1 minute poll interval, Crossplane core's `--poll-interval` flag defaults to 1 minute with a 1 second minimum per-resource value, and the provider-upjet-aws S3 provider overrides it with `--poll` 10m, `--sync` 1h, `--max-reconcile-rate` 100, and poll jitter of 5 percent of the interval. The `crossplane.io/poll-interval` annotation is implemented in code although its design one-pager is still marked Draft. The docs.crossplane.io page for the provider poll interval was not read. [[sources/research-gap-g3-reconcile-defaults]] See [[findings/crossplane-poll-interval-defaults-differ-by-layer-with-one-minute-in-core-and-runtime-and-ten-minutes-in-upjet-providers]] and [[entities/upjet]].


## Issue 7221 from the operator loop dossier

Crossplane issue 7221 (2026-03-19, closed 2026-05-13) reported that the CompositionRevision and composite reconcilers call `Status().Update()` on every pass, so reconcile-ordering test scenarios never converge, while the production rate limiter dampens it to slow churn. A maintainer acknowledged it, and the fix was not read. See [[examples/crossplane-issue-7221-an-unconditional-status-update-kept-reconcile-ordering-tests-from-converging]] and [[sources/research-gap-g1-operator-loop-failures]].

## Create-pending opt-out in the leaked-resources dossier

Correction note: the "To research" and idempotency notes above treat the opt-out for deterministic identifiers as a proposal. The dossier read crossplane-runtime main on 2026-11-26 and found `WithDeterministicExternalName` in the managed reconciler: when it is false the reconciler stops with "cannot determine creation result" after an incomplete create, and when true the safeguard is skipped. Provider-upjet-aws issue 2251 (open) reports that upjet controllers do not set it ([[findings/provider-upjet-aws-controllers-do-not-set-withdeterministicexternalname-so-deterministically-named-resources-stay-stuck-after-a-transient-error]]). Issue 2199 reports a reconcile retry loop after a lost external name at about $155 over 15 days, a figure that is the reporter's own ([[examples/provider-upjet-aws-issue-2199-a-lost-external-name-after-a-provider-restart-became-a-409-retry-loop-reported-at-about-155-dollars-over-15-days]]). Crossplane 1.17's cached unstructured reads let the composite reconciler leak composed objects ([[examples/crossplane-issue-6260-unstructured-caching-in-1-17-let-the-composite-reconciler-leak-composed-resources]]). [[sources/research-gap-g1-leaked-resources-adoption]] See [[decisions/set-withdeterministicexternalname-for-resources-whose-names-the-user-chooses]].

## External-name default by kind (m7 dossier)

Correction note, 2026-11-26: the documentation's default that providers name external resources like the Kubernetes object holds for name-based kinds, and upjet providers switch it off for provider-assigned IDs such as AWS VPCs, subnets, and instances. See [[findings/crossplane-external-names-default-to-the-object-name-only-for-name-based-kinds-and-upjet-providers-switch-the-default-off-for-provider-assigned-ids]]. [[sources/research-gap-m7-operators-idempotency]]
