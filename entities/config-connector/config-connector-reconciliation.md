---
title: "Config Connector: Reconciliation and drift"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/config-connector]]"
sources:
  - id: research-gap-o9-cadence-and-staleness
    hash: eb353fed45cd
    ingested: 2026-11-26
  - id: research-declarative-vs-imperative
    hash: 570767ba4095
    ingested: 2026-11-25
  - id: research-level-triggered-vs-edge-triggered
    hash: 27a34aa0de59
    ingested: 2026-11-25
  - id: research-self-healing-and-drift-detection
    hash: 98edc2019c6b
    ingested: 2026-11-25
  - id: research-operator-pattern
    hash: eab72eca2e1b
    ingested: 2026-11-25
  - id: research-gap-g3-reconcile-defaults
    hash: b7be7201239c
    ingested: 2026-11-26
  - id: research-gap-m5-informers-caches
    hash: 1a6a4969c0c2
    ingested: 2026-11-26
  - id: research-gap-m7-operators-idempotency
    hash: 6c986668a6dc
    ingested: 2026-11-26
---

# Config Connector: Reconciliation and drift

## Reconciliation strategy

Config Connector reconciles level-triggered against the cloud API, periodically correcting drift once a resource is UpToDate and retrying failures with exponential backoff capped at two minutes. The annotation `cnrm.cloud.google.com/reconcile-interval-in-seconds` tunes or, at "0", disables the interval, longer intervals reduce API quota use, unreadable fields such as passwords are actuated only on spec change, and immutable-field changes need recreation. [sources/research-level-triggered-vs-edge-triggered](../../sources/research-level-triggered-vs-edge-triggered.md) See [comparisons/reconcile-cadence-and-off-switches-across-tools](../../comparisons/reconcile-cadence-and-off-switches-across-tools.md) and [examples/cloud-console-changes-reverted-by-provider-controllers](../../examples/cloud-console-changes-reverted-by-provider-controllers.md).

## Ignoring unspecified fields

Config Connector offers Absent mode (default from 1.123.1), which does not copy unspecified fields into the spec, and a legacy Merge mode that caused endless reconcile loops, drift fights with Config Sync because lists are atomic, and HTTP 400 errors from GET/PUT asymmetry. Migration uses the abandon deletion policy. [sources/research-declarative-vs-imperative](../../sources/research-declarative-vs-imperative.md) See [findings/defaulting-and-drift-reconcile-loops](../../findings/defaulting-and-drift-reconcile-loops.md) and [comparisons/deletion-policies-across-gitops-and-provider-tools](../../comparisons/deletion-policies-across-gitops-and-provider-tools.md).

## Controller types

Config Connector has direct (Go SDK), Terraform-based, DCL-based, and IAM controllers behind a routing controller whose namespace-level overrides beat build-time defaults. Direct controllers use less CPU and memory and give better latency and status. The controller-types page says nothing about reconcile intervals or drift cadence. Correction note 2026-11-26: the intervals and the per-kind controller table are now read from source, see the o9 section below. [sources/research-self-healing-and-drift-detection](../../sources/research-self-healing-and-drift-detection.md) See [comparisons/drift-detection-mechanisms-across-tools](../../comparisons/drift-detection-mechanisms-across-tools.md) and [open-knowledge-gaps](../../open-knowledge-gaps.md).

## Coverage gap in the operator-pattern dossier

The operator-pattern dossier fetched no page on Config Connector, so its failure handling as an operator is not covered by that source. [sources/research-operator-pattern](../../sources/research-operator-pattern.md) See [open-knowledge-gaps](../../open-knowledge-gaps.md).

## Reconcile interval and drift cadence in the reconcile-defaults dossier

The reconciliation page says resources reconcile on every update and "after a jitter period with an average based on the preconfigured default interval". In source the global default mean is 10 minutes, the interval resolves from the Terraform service mapping, DCL metadata, IAM kind constants, and then the default, jitter spreads requeues between 0.5 and 1.5 times the mean (5 to 15 minutes by default), the annotation `cnrm.cloud.google.com/reconcile-interval-in-seconds` overrides it per resource, setting it to 0 is documented as irreversible, and failure backoff is capped at 120 seconds by default. Per-kind Terraform and DCL values were not read, so whether the controller types differ by default is open. [sources/research-gap-g3-reconcile-defaults](../../sources/research-gap-g3-reconcile-defaults.md) See [findings/setting-a-config-connector-reconcile-interval-to-zero-switches-off-drift-correction-and-the-docs-call-it-irreversible](../../findings/setting-a-config-connector-reconcile-interval-to-zero-switches-off-drift-correction-and-the-docs-call-it-irreversible.md).

## Cache choices (m5 dossier)

By default the manager's client caches only ConfigConnector and ConfigConnectorContext objects and CRDs, disables caching for Namespace, Secret, ConfigMap and IAM kinds, and does not cache unstructured objects. The cache-everything mode is commented "Currently only used in preview". Client rate is QPS 20 and burst 30. A registration controller watches CRDs and registers one controller per group and kind, with the version taken from the CRD. See [examples/config-connector-caches-only-its-own-configuration-kinds-by-default](../../examples/config-connector-caches-only-its-own-configuration-kinds-by-default.md) and [findings/argo-cd-ack-config-connector-and-cluster-api-identify-resources-by-group-and-kind-and-resolve-the-version-separately](../../findings/argo-cd-ack-config-connector-and-cluster-api-identify-resources-by-group-and-kind-and-resolve-the-version-separately.md). [sources/research-gap-m5-informers-caches](../../sources/research-gap-m5-informers-caches.md)

## Conflict handling when two objects target one resource (m7 dossier)

Correction note, 2026-11-26: the "Acquire by name and the abandon annotation" section in [entities/config-connector/config-connector-deletion#acquire-by-name-and-the-abandon-annotation](config-connector-deletion.md#acquire-by-name-and-the-abandon-annotation) says the dossier found nothing on conflict handling. The "Managing conflicts" page answers it. Two objects in different namespaces on one cloud resource is "possible, but not recommended", prevention is a lease stored in the labels `cnrm-lease-holder-id` and `cnrm-lease-expiration`, a loser shows `ManagementConflict`, and the annotation `cnrm.cloud.google.com/management-conflict-prevention-policy` defaults to `none`. It does not work for resources without labels. See [findings/config-connector-conflict-prevention-defaults-to-none-so-two-objects-can-manage-one-cloud-resource-unless-a-lease-policy-is-set](../../findings/config-connector-conflict-prevention-defaults-to-none-so-two-objects-can-manage-one-cloud-resource-unless-a-lease-policy-is-set.md), [examples/config-connector-lease-labels-gate-two-namespaces-that-manage-one-google-cloud-resource](../../examples/config-connector-lease-labels-gate-two-namespaces-that-manage-one-google-cloud-resource.md), and [decisions/set-config-connector-management-conflict-prevention-to-none-or-resource-or-avoid-acquisition](../../decisions/set-config-connector-management-conflict-prevention-to-none-or-resource-or-avoid-acquisition.md). Failure handling (backoff capped at 2 minutes, any-order convergence, the Ready condition) is in [findings/argo-cd-and-config-connector-document-bounded-exponential-backoff-and-status-based-health-for-failure-handling](../../findings/argo-cd-and-config-connector-document-bounded-exponential-backoff-and-status-based-health-for-failure-handling.md). [sources/research-gap-m7-operators-idempotency](../../sources/research-gap-m7-operators-idempotency.md)

## Controller kind per resource and cadence from the o9 dossier

Update 2026-11-26: the per-kind mapping is a Go table, `ControllerConfigStatic` in `pkg/controller/resourceconfig/static_config.go`, with 814 entries at master commit 5cce7c7e. By default controller it has Direct 539, Terraform 206, DCL 65 and 4 IAM-specific kinds, and 110 kinds support more than one controller ([findings/config-connector-s-static-config-table-lists-814-kinds-and-sets-direct-as-the-default-for-539-of-them](../../findings/config-connector-s-static-config-table-lists-814-kinds-and-sets-direct-as-the-default-for-539-of-them.md)). The controller-types page says new resources use the direct controller by default and existing ones are migrated regularly, a namespace override beats the build-time default, and the live CRD labels `cnrm.cloud.google.com/tf2crd` and `cnrm.cloud.google.com/dcl2crd` identify Terraform and DCL, with neither meaning direct ([findings/config-connector-routes-a-kind-to-its-controller-by-namespace-override-then-static-default-and-a-live-crd-label-shows-which-one-runs](../../findings/config-connector-routes-a-kind-to-its-controller-by-namespace-override-then-static-default-and-a-live-crd-label-shows-which-one-runs.md)). The table lives only in source and the release in which any kind migrated is not established.

The three reconcilers requeue after success through the same jittered function, so the controller kind alone does not change the default cadence of a 10-minute mean with a 5 to 15 minute spread ([findings/config-connector-direct-terraform-and-dcl-reconcilers-share-one-jittered-requeue-so-the-controller-kind-alone-does-not-change-the-cadence](../../findings/config-connector-direct-terraform-and-dcl-reconcilers-share-one-jittered-requeue-so-the-controller-kind-alone-does-not-change-the-cadence.md)). Per-kind overrides exist only as five Terraform service-mapping entries, ComputeSSLCertificate 0, ServiceIdentity 0, and ServiceUsage `Service`, BigtableInstance and BigtableTable at 3600, and no DCL entry sets a value ([findings/config-connector-per-kind-reconcile-intervals-exist-only-as-five-terraform-service-mapping-overrides-and-262-of-267-reference-pages-show-600-seconds](../../findings/config-connector-per-kind-reconcile-intervals-exist-only-as-five-terraform-service-mapping-overrides-and-262-of-267-reference-pages-show-600-seconds.md)). Drift detection is the reconcile itself, and the failure backoff ceiling annotation works only for direct controllers from 1.160.0 ([findings/config-connector-has-no-separate-drift-poll-and-the-failure-backoff-annotation-works-only-for-direct-controllers-from-1-160-0](../../findings/config-connector-has-no-separate-drift-poll-and-the-failure-backoff-annotation-works-only-for-direct-controllers-from-1-160-0.md)). See [decisions/accept-the-build-time-controller-for-a-config-connector-kind-or-override-it-per-namespace-or-per-resource](../../decisions/accept-the-build-time-controller-for-a-config-connector-kind-or-override-it-per-namespace-or-per-resource.md). [sources/research-gap-o9-cadence-and-staleness](../../sources/research-gap-o9-cadence-and-staleness.md)
