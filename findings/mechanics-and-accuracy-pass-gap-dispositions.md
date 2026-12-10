---
title: Mechanics and accuracy pass gap dispositions
type: overview
status: active
created: 2026-11-26
updated: 2026-12-10
frozen: 2026-12-07
sources:
  - id: research-gap-b1-unverified-claims
    hash: f729a143be31
    ingested: 2026-11-26
  - id: research-gap-b1-recheck-capi-argocd
    hash: 8ddfe827b22b
    ingested: 2026-11-26
  - id: research-gap-b1-recheck-kro-crossplane
    hash: ecd45fe657c9
    ingested: 2026-11-26
  - id: research-gap-b1-recheck-flux-k8s
    hash: 636010fe6081
    ingested: 2026-11-26
  - id: research-gap-m1-finalizers
    hash: 014549e333b6
    ingested: 2026-11-26
  - id: research-gap-m2-ownership-gc
    hash: 62aafaded9c0
    ingested: 2026-11-26
  - id: research-gap-m3-status-conditions
    hash: 07099fedb0c0
    ingested: 2026-11-26
  - id: research-gap-m4-ssa-conflict-policy
    hash: 28e595eae3e0
    ingested: 2026-11-26
  - id: research-gap-m5-informers-caches
    hash: 1a6a4969c0c2
    ingested: 2026-11-26
  - id: research-gap-m6-admission-crds
    hash: 7cac38f11490
    ingested: 2026-11-26
  - id: research-gap-m7-operators-idempotency
    hash: 6c986668a6dc
    ingested: 2026-11-26
  - id: kro-krep-004
    hash: 52120e2d21a0
    ingested: 2026-12-10
  - id: kro-krep-014
    hash: d4dc964e9c09
    ingested: 2026-12-10
  - id: config-connector-installation-types
    hash: a5e3cf36b072
    ingested: 2026-12-10
  - id: config-connector-managing-deleting-resources
    hash: 6f882062213d
    ingested: 2026-12-10
  - id: crossplane-runtime-issue-1150
    hash: 7b3ad0642913
    ingested: 2026-12-10
  - id: oneuptime-finalizers-custom-controllers
    hash: 63595790863c
    ingested: 2026-12-10
aliases: []
tags: [triage, gaps, mechanics-and-accuracy-pass, batch-1]
---

# Mechanics and accuracy pass gap dispositions

This page triages the 43 mechanics gaps (clusters m1 to m7) that the mechanics-and-accuracy pass researched, and it records what the four b1 accuracy rechecks confirmed, corrected, or left caveated. It is a recommendation only. No gap was closed and `open-knowledge-gaps.md` was not edited, because only the user closes gaps (through `sticki-gaps`). Each row's evidence comes from the "Possible resolution" note the ingest wrote under the gap, checked against the source pages named in the row. Of the 43 gaps, 14 are resolved-candidate, 26 are partial, 3 are still-open, and none is needs-different-source on its own, although several partial rows carry an unreadable-source remainder (see the manual-fetch table below).

## Disposition table

| Gap | Cluster | Disposition | Evidence pages | Note |
|---|---|---|---|---|
| Argo CD finalizer variants and non-cascading deletes | m1-finalizers | resolved-candidate | [[findings/argo-cd-applications-use-three-cascade-finalizer-names-and-a-non-cascading-delete-removes-the-finalizer]], [[examples/argo-cd-resources-finalizer-cascades-an-application-delete-to-its-workloads]] | Three cascade finalizer names, the pre/post-delete hook finalizers, and four non-cascading routes are read from source, with only the `/foreground` versus bare-name difference unproven. |
| Flux Kustomization finalizer name and behavior | m1-finalizers | resolved-candidate | [[findings/flux-kustomization-uses-finalizers-fluxcd-io-and-removes-it-even-when-waitfortermination-times-out]] | The finalizer is `finalizers.fluxcd.io` and Flux removes it even when WaitForTermination times out; older beta API versions were not read. |
| Resolution of Crossplane issue 7801 on credential protection | m1-finalizers | partial | [[findings/crossplane-protects-providerconfigs-while-managed-resources-terminate-but-the-credentials-secret-behind-them-is-still-unprotected]], [[examples/crossplane-issue-7801-asks-how-to-protect-provider-credentials-during-namespace-deletion-and-is-open-with-no-maintainer-reply]] | The issue is still open with no maintainer reply, so the answer is "unresolved upstream", though related ProviderConfig protection (runtime PR 1113) merged and the Secret stays out of scope. |
| How ACK, Config Connector, and kro name and remove their finalizers | m1-finalizers | partial | [[findings/ack-config-connector-and-kro-each-name-their-finalizers-differently-and-remove-them-only-after-cleanup]], [[findings/config-connector-has-a-second-deletion-defender-finalizer-and-removes-both-finalizers-with-an-abandon-setting-when-its-crd-is-uninstalled]] | All three naming schemes and removal points are read, with the rendered ACK string per service, where Config Connector adds deletion-defender, and its direct controllers still open. |
| Cluster API issue 1514 on blocking deletion with a finalizer or annotation | m1-finalizers | resolved-candidate | [[examples/cluster-api-issue-1514-was-closed-in-april-2020-in-favor-of-a-proposal-that-chose-annotation-hooks]], [[findings/cluster-api-chose-annotation-hooks-over-finalizers-for-machine-deletion-because-a-misbehaving-controller-could-remove-finalizers]] | The issue closed in April 2020 and the implemented proposal chose annotation hooks, with the book page on the hooks unread. |
| How kro sets ownership and labels on child resources | m2-ownership-gc | resolved-candidate | [[findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory]], [[comparisons/how-tools-garbage-collect-owner-references-inventory-and-finalizers]] | kro sets no owner references on instance children and uses labels plus an ApplySet inventory; KREP-004 has since been read and is an unmerged proposal ([[sources/kro-krep-004]]); KREP-014 has also been read and is an unmerged proposal ([[sources/kro-krep-014]]). |
| Argo CD PrunePropagationPolicy and resource tracking methods | m2-ownership-gc | resolved-candidate | [[findings/argo-cd-tracks-resources-by-annotation-by-default-and-label-mode-truncates-and-collides-with-other-tools]], [[decisions/choose-an-argo-cd-resource-tracking-method-annotation-annotation-plus-label-or-label]] | Prune policy values, the foreground fallback, and the three tracking methods are read from docs on master, with the interaction with owner-reference child discovery unstated anywhere. |
| What happens when blockOwnerDeletion is set without finalizers permission | m2-ownership-gc | partial | [[findings/blockownerdeletion-needs-permission-on-the-owner-and-the-failure-mode-is-disputed]] | With the admission plugin enabled the write is rejected as Forbidden and where it is off nothing is checked, but a blog's silent-drop claim could not be located and managed-distribution defaults were not read. |
| KEPs on cross-namespace ownership and garbage collector performance | m2-ownership-gc | partial | [[findings/no-kep-covers-cross-namespace-ownership-or-garbage-collector-performance-and-the-nearest-proposals-are-5080-and-2336]], [[examples/kubernetes-issues-65200-and-94631-asked-for-defined-cross-namespace-owner-reference-behavior-and-both-are-closed]] | No dedicated KEP exists in the enhancements tree (a negative search) and the nearest are KEP-5080 and KEP-2336, while conference talks and the finalizers blog were not reachable. |
| Adoption and orphaning behavior in Cluster API, kro, and controller-runtime operators | m2-ownership-gc | partial | [[examples/cluster-api-machineset-adopts-machines-that-have-no-controller-reference]], [[examples/kro-moves-a-resource-between-graphs-by-orphaning-it-and-letting-a-later-instance-adopt-it]] | Cluster API and kro behavior is read, but no controller-runtime adoption helper was found, the in-tree `ControllerRefManager` was not read, and the ACK blog was not read. |
| Behavior of namespaced v2 managed resources when a namespace is deleted while the provider is down | m2-ownership-gc | still-open | [[examples/crossplane-issue-7801-asks-how-to-protect-provider-credentials-during-namespace-deletion-and-is-open-with-no-maintainer-reply]], [[examples/crossplane-runtime-issue-1150-reports-a-rejected-providerconfigusage-create-in-a-terminating-namespace-blocking-managed-resource-deletion-for-hours]] | No Crossplane doc or issue describes the provider-absent case, and only the neighboring provider-running failures were found. |
| Crossplane v2 namespaced composites and managementPolicies versus garbage collection | m2-ownership-gc | partial | [[findings/a-managed-resource-without-delete-in-its-management-policies-is-removed-from-kubernetes-but-its-cloud-resource-stays]], [[findings/argo-cd-foreground-deletion-makes-crossplane-ignore-the-composite-deletion-policy]] | The docs cover deletion policy and `managementPolicies` separately but never connect them to the owner-reference cascade, and namespaced scope rules were not found. |
| kstatus rules for combining observedGeneration and conditions | m3-status-conditions | resolved-candidate | [[findings/kstatus-checks-deletion-then-generation-then-reconciling-and-stalled-then-ready-so-a-stale-top-level-observedgeneration-overrides-ready-true]], [[entities/kstatus]] | The check order is read from cli-utils source, with only the "stale generation overrides Ready=True" consequence being an inference from code order. |
| Where observedGeneration should live | m3-status-conditions | partial | [[decisions/place-observedgeneration-at-the-top-level-on-each-condition-or-both]], [[comparisons/observedgeneration-top-level-versus-per-condition]] | The evidence maps who uses which placement and no source ranks them, so the user can close it only by accepting "no authoritative rule exists". |
| How a platform should choose condition polarity | m3-status-conditions | partial | [[findings/the-kubernetes-api-conventions-recommended-abnormal-true-then-positive-polarity-and-since-june-2020-recommend-neither]], [[decisions/choose-abnormal-true-or-positive-polarity-for-new-condition-types]] | The convention history is settled and the conventions now recommend neither polarity, with no incident data comparing polarities found. |
| Config Connector and Argo CD status semantics beyond health checks | m3-status-conditions | partial | [[entities/config-connector]], [[entities/argo-cd]] | Config Connector is largely settled, while Argo CD's operation-state docs, sync-phase docs, and status aggregation code were not read. |
| Which parts of the Config Connector reconcile-status design shipped | m3-status-conditions | resolved-candidate | [[findings/config-connector-shipped-updatefailed-with-a-single-ready-condition-and-the-first-field-path-message-and-operation-id-reason-are-not-in-code]] | The shipped and unshipped parts are listed at v1.162.0, with a caveat that code search may lag and an open implementing PR was not checked. |
| Server-side apply behavior in kro, ACK, Config Connector, and Helm 4 | m4-ssa-conflict-policy | partial | [[comparisons/ssa-conflict-policy-across-tools]], [[findings/helm-4-install-defaults-to-server-side-apply-names-its-manager-after-the-binary-and-forces-conflicts-only-when-asked]] | kro, ACK, and Helm 4 are settled from source, while Config Connector rests on source and issues because its docs page was unreadable and the Helm v4.0.0 tag was not read. |
| Cluster API field ownership rules and Argo CD Server-Side Diff stability | m4-ssa-conflict-policy | partial | [[findings/cluster-api-co-authored-list-slices-can-reconcile-forever-and-server-side-apply-can-fail-to-remove-list-items]], [[findings/argo-cd-documents-server-side-diff-as-stable-since-v3-1-0-while-the-issue-tracker-holds-many-open-bugs]] | The manager name and the co-authoring pitfalls are read and Argo CD's "Stable" label is confirmed, but no per-field ownership table exists and no maintainer reconciles the label with 20 or more open issues. |
| Flux helm-controller override-manager and dry-run failure recovery | m4-ssa-conflict-policy | partial | [[findings/helm-controller-takes-over-override-manager-fields-before-its-dry-run-diff-the-reverse-of-kustomize-controller]], [[findings/the-flux-override-manager-flag-takes-over-only-after-a-successful-dry-run-so-it-cannot-recover-an-object-stuck-at-dry-run-validation]] | The order of operations is settled, while the `PatchReplaceFieldsManagers` body and the dry-run error path under `Graceful(true)` were not traced and no documented HelmRelease recovery exists. |
| Best default conflict policy for teams running GitOps and in-cluster controllers | m4-ssa-conflict-policy | still-open | [[decisions/force-conflicts-or-surface-them-to-humans]], [[examples/the-kube-green-case-study-says-managedfieldsmanagers-works-today-but-is-not-a-documented-contract-between-the-projects]] | The dossier groups the evidence by position and recommends nothing, with no adopter policy for mixed ownership found. |
| Force-conflicts versus strip-or-adopt when two controllers co-own a field | m4-ssa-conflict-policy | partial | [[decisions/force-conflicts-or-strip-or-adopt-when-two-controllers-co-own-a-field]], [[comparisons/flux-ignore-rules-versus-argo-cd-ignoredifferences-and-force-conflicts-for-drift-fights]] | Documented semantics of each option are confirmed, but no source or experiment compares them under a shared field, and the claim that Strip fits only Apply-type managers is an inference. |
| Informer resync semantics | m5-informers-caches | resolved-candidate | [[findings/a-resync-replays-the-informers-local-cache-to-the-handlers-and-never-contacts-the-api-server]], [[findings/the-word-resync-names-three-different-mechanisms-in-client-go-kro-and-ack]] | Settled from client-go and controller-runtime source, with the caveat that source was read on default branches and not pinned to tags. |
| Origin of the Level driven, not edge driven guidance | m5-informers-caches | partial | [[findings/the-level-driven-not-edge-driven-guideline-is-point-3-of-the-controller-writing-guide-and-the-beda-quote-remains-second-hand]] | The guideline is point 3 of the Controller Writing Guide with dated history, while the Joe Beda attribution stays second-hand because the book was not read. |
| Cache narrowing options in controller-runtime | m5-informers-caches | partial | [[findings/controller-runtime-narrows-its-cache-with-selectors-transforms-metadata-only-informers-and-disable-for-and-each-option-has-a-cost]], [[decisions/narrow-the-controller-cache-with-selectors-transforms-or-metadata-only-informers-or-bypass-it-for-some-types]] | The options and their documented costs are settled, but no memory measurement exists for any option and the named blog was not re-read. |
| Flux shared caches and Crossplane performance guidance | m5-informers-caches | partial | [[findings/flux-controllers-keep-separate-caches-narrowed-by-a-watch-label-selector-and-leave-secrets-and-configmaps-uncached-by-default]], [[findings/crossplane-core-strips-crd-schemas-from-its-cache-and-no-crossplane-performance-or-sharding-guide-was-found]] | Flux's per-controller caches are an inference from source and no current Crossplane performance guide was found. |
| Informer and cache choices of kro, Config Connector, ACK, and Cluster API | m5-informers-caches | resolved-candidate | [[comparisons/informer-and-cache-choices-across-kro-config-connector-ack-and-cluster-api]] | All four tools are settled from source, with no production memory figures found. |
| Informer and cache behavior keyed by GVR | m5-informers-caches | partial | [[findings/controller-runtime-tracks-informers-by-gvk-while-client-go-factories-key-by-go-type-or-gvr]], [[comparisons/gvk-versus-gvr]] | Keying is settled, while what a running informer does when its CRD is deleted or its versions change was not read. |
| controller-runtime v0.3.0 dynamic mapper claim and aggregated discovery rationale | m5-informers-caches | resolved-candidate | [[findings/the-dynamic-restmapper-is-confirmed-as-the-controller-runtime-default-at-v0-3-0-from-the-release-notes-and-tag-source]], [[findings/aggregated-discovery-exists-because-per-group-version-discovery-caused-a-request-storm]] | The v0.3.0 default is confirmed by release notes and tag source and KEP-3352 gives the rationale, with the controller-runtime adoption release of aggregated discovery unestablished. |
| How Argo CD, Config Connector, ACK, and Cluster API key resources by GVK | m5-informers-caches | partial | [[findings/argo-cd-ack-config-connector-and-cluster-api-identify-resources-by-group-and-kind-and-resolve-the-version-separately]], [[examples/argo-cd-tracks-resources-by-group-kind-namespace-and-name-so-an-api-version-change-keeps-the-same-key]] | Keying is read for all four, while behavior when a served CRD version is removed (prune or orphan) is unknown. |
| Admission behavior of Crossplane, kro, Argo CD, Config Connector, ACK, Cluster API, and Gatekeeper | m6-admission-crds | resolved-candidate | [[comparisons/admission-webhooks-and-failure-policies-across-crossplane-kro-argo-cd-config-connector-ack-cluster-api-gatekeeper-and-kyverno]] | Largely settled, with Argo CD webhook absence unverified (tree paths only) and namespace exclusions in Cluster API and Config Connector manifests not searched exhaustively. |
| Kyverno webhook failure modes and availability | m6-admission-crds | partial | [[findings/kyverno-defaults-to-failure-policy-fail-with-a-10-second-timeout-and-needs-three-admission-replicas-for-high-availability]], [[findings/kyverno-fail-closed-policies-time-out-api-requests-when-all-kyverno-pods-are-down-unless-the-kyverno-namespace-is-excluded]] | Defaults and the all-pods-down recovery are documented, but measured availability and a resilience comparison with generated ValidatingAdmissionPolicy are missing. |
| CEL cost limits and per-request budgets | m6-admission-crds | resolved-candidate | [[findings/cel-cost-limits-are-10-million-per-expression-and-100-million-per-crd-statically-and-1-million-per-call-and-10-million-per-request-at-runtime]] | All limits are read from Kubernetes source on master and not pinned to a release tag. |
| CRD scale limits | m6-admission-crds | partial | [[findings/crd-scale-evidence-is-issue-reports-of-a-cpu-spike-near-700-crds-and-about-8-gib-of-apiserver-memory-near-1900-crds-with-no-official-limit]], [[findings/etcd-limits-requests-to-1-5-mib-and-storage-to-2-gib-by-default-and-8-gib-is-a-suggested-maximum-not-the-default]] | No official CRD count or memory-per-CRD limit exists (verified negative) and the evidence is issue reports. |
| Status of the conversion webhook and garbage collection problem | m6-admission-crds | resolved-candidate | [[findings/since-kubernetes-1-32-the-garbage-collector-proceeds-after-a-failed-cache-sync-but-cannot-see-block-owner-deletion-owners-of-the-unsynced-type]], [[examples/kubernetes-pull-request-125796-let-the-garbage-collector-proceed-after-a-failed-cache-sync-and-closed-issue-101078-in-v1-32]] | The stall is fixed upstream in v1.32 (PR 125796, issue 101078 closed) with a blockOwnerDeletion visibility caveat. |
| CRD handling in Cluster API, Config Connector, ACK, and Backstage | m6-admission-crds | partial | [[findings/cluster-api-labels-crds-with-contract-versions-and-runs-a-crd-migrator-for-storage-version-migration]], [[findings/ack-ships-one-helm-chart-per-service-with-its-crds-in-the-chart-and-no-written-api-version-policy-was-found]] | Cluster API and Config Connector are read, but no written ACK API-version policy was found and Backstage is covered only through its configuration. |
| Criteria for choosing an operator framework or language | m7-operators-idempotency | still-open | [[comparisons/operator-frameworks-by-self-description-kubebuilder-operator-sdk-java-operator-sdk-kopf-shell-operator-and-metacontroller]], [[decisions/choose-an-operator-framework-or-language-from-kubebuilder-operator-sdk-josdk-kopf-shell-operator-metacontroller-or-composition]] | No selection criteria were found, only self-descriptions, and the CNCF white paper claim, kube-rs, and KubeOps were not checked. |
| Operator SDK capability levels for composition-based operators | m7-operators-idempotency | partial | [[findings/operator-sdk-capability-levels-keep-delegating-operators-at-level-1-and-say-nothing-about-composition-tools]], [[entities/operator-sdk]] | The levels page keeps delegating operators at Level 1 and never mentions composition tools, so any mapping would be the wiki's own inference. |
| Argo CD and Config Connector as operators | m7-operators-idempotency | partial | [[findings/argo-cd-and-config-connector-document-bounded-exponential-backoff-and-status-based-health-for-failure-handling]] | Failure handling is answered from primary docs, while the one-controller-per-concern question is unanswered and the Config Connector controller-types page was not read. |
| Backstage and the operator pattern | m7-operators-idempotency | partial | [[findings/the-backstage-kubernetes-plugin-matches-entities-to-cluster-objects-by-label-and-no-backstage-document-describes-an-operator-pattern]], [[examples/red-hat-developer-hub-operator-deploys-backstage-on-kubernetes-and-openshift]] | Backstage is documented as a read-oriented portal and no document describes an operator pattern, while Software Templates and the community plugins were not read. |
| kro and Cluster API idempotency for external and infrastructure creates | m7-operators-idempotency | partial | [[findings/kro-records-the-resources-it-is-about-to-create-in-status-before-applying-them-and-applies-without-force]], [[findings/cluster-api-tells-providers-not-to-use-a-derived-name-as-the-only-lookup-key-and-states-no-lost-create-algorithm]] | kro is largely settled for Kubernetes children and Cluster API only at contract level, with specific infrastructure providers' lost-create recovery unread. |
| Per-provider external-name defaults | m7-operators-idempotency | partial | [[findings/crossplane-external-names-default-to-the-object-name-only-for-name-based-kinds-and-upjet-providers-switch-the-default-off-for-provider-assigned-ids]], [[examples/provider-upjet-aws-maps-s3-buckets-to-a-bucket-parameter-and-vpcs-to-provider-assigned-ids]] | The mechanism and sampled kinds are settled, while provider-aws and the native Azure repositories were not read and no full per-kind table exists. |
| Config Connector conflict handling when two objects target one cloud resource | m7-operators-idempotency | resolved-candidate | [[findings/config-connector-conflict-prevention-defaults-to-none-so-two-objects-can-manage-one-cloud-resource-unless-a-lease-policy-is-set]], [[decisions/set-config-connector-management-conflict-prevention-to-none-or-resource-or-avoid-acquisition]] | The lease labels, `ManagementConflict`, and the policy default of `none` are documented, though read and not tested and the same-namespace different-name case is undocumented. |

## Accuracy recheck outcomes

These are the four b1 clusters that re-examined earlier claims. "Corrected" means a wiki page was edited in place with a correction note, or marked contradicted or superseded. "Confirmed" means the primary source reproduced the existing claim. "Left caveated" means the claim stays on the page with its unverified or secondary-only marker.

### b1-unverified-claims ([[sources/research-gap-b1-unverified-claims]])

- helm-controller `--override-manager` available since v1.5.0 (2026-02-20) and unrelated to Helm v4 SSA: confirmed from the changelog and `main.go`, and the flag finding was added. The drift-correction finding, its example, and the exemption comparison were corrected in place.
- Old Crossplane `/latest/concepts/...` URLs: confirmed as HTTP 404 with no redirect. The earlier "not checked" state was settled and a new finding was written.
- Crossplane issue 7453 (an external SSA writer loses a field): confirmed open and unreproduced by a maintainer, with PRs 7783 and 7787 open. The reporter's account stays left caveated as SECONDARY-ONLY.
- Crossplane managed-resource poll interval: corrected to three layer-specific values (1m in core and runtime, 10m in upjet providers). A second verification pass corrected `--max-reconcile-rate` as an alias of the worker pool size. The claim that the docs page states a default stays unverified.
- Argo CD polling default and sharding default: corrected in place (120 seconds plus up to 60 seconds of jitter in v3.0, legacy still the source default at v3.6.3 though the docs page dropped the marker). The reason jitter was added stays left caveated.
- Kubernetes and controller-runtime items: etcd 2 GiB quota confirmed. The read-your-writes example was marked contradicted because v0.25.0 ships an experimental opt-in client. The ReplicaSet and StatefulSet skip metrics were confirmed on master but left caveated because the release is not pinned. Issue 808 was not read in full here and was rechecked later (below).
- Smaller Crossplane, Argo, and Cluster API claims: Operations alpha and the Argo Rollouts flag confirmed, and no Cluster API adopters file at the repo root confirmed. The function-fatal `Synced=False` behavior stays left caveated as a draft design. No claims-deprecation date and no Operations beta plan were found.
- Remaining markers (incident talks from Spotify, Airbnb, and Skyscanner, absence claims, press claims): not rechecked and left caveated.

### b1-recheck-capi-argocd ([[sources/research-gap-b1-recheck-capi-argocd]])

- Cluster API MachineHealthCheck behavior: confirmed identical at v1.15.0-rc.0 and `main`. v1.15.0 final does not exist, so every v1.15 statement stays caveated as a release-candidate claim and a finding says so.
- ClusterClass maturity and the managed topologies proposal: `ClusterTopology` confirmed Beta (default true) at rc.0 and `main`, with the maturity-labels finding corrected. A "ClusterClass is GA" claim stays unverified.
- Ready to Available readiness: the `Available` condition and the dropped `Ready` are confirmed. That a kstatus-style tool reads a v1beta2 Cluster as reconciled is left caveated as an inference. The kstatus entity and premature-readiness finding were corrected and kstatus was promoted to active.
- Argo CD sharding algorithm maturity: legacy default confirmed in code at v3.6.3 and round-robin and consistent-hashing still labelled experimental. The sharding pages were corrected in place, and the CNOE benchmark results stay left caveated as the authors' own.
- Argo CD default reconcile interval: corrected to 180 seconds from v2.1 to v2.5 and 120 seconds plus 60 seconds jitter from v3.0, with a new page on PR 22342. The reason the base value dropped is left caveated as unverified.

### b1-recheck-kro-crossplane ([[sources/research-gap-b1-recheck-kro-crossplane]])

- kro released-version tuning defaults and instance conditions: corrected in place. The v0.9.4 table and v0.10.0 differences are now read from source, including the capped requeue backoff, and the deprecated `FAILED` state is confirmed.
- kro status schema and Crossplane v2 status propagation: confirmed and a finding on function-driven readiness was added. A second pass corrected the `function-auto-ready` wording (CEL and health checks run before the observed `Ready=True` fallback).
- Crossplane v2 condition behavior and async `Synced` signaling: corrected. PR 8080 stops stale XR condition replay and does not fix async `Synced` signaling. Source still reports `ReconcileSuccess` while an async operation runs.
- Crossplane v2 SSA behavior and external writers: confirmed that issue 7453 is unreproduced and PRs 7783 and 7787 are open. It stays left caveated, and the managedFields visibility page was corrected.
- Current Crossplane v2 scaling guidance: the concurrency comparison was marked contradicted because `--max-reconcile-rate` is a worker pool size alias in source. The circuit breaker default was corrected (burst 100 in v2.5.0 source against 50 in the v2.1.0 notes). No numeric scaling limits exist in what was read.

### b1-recheck-flux-k8s ([[sources/research-gap-b1-recheck-flux-k8s]])

- Flux default reconcile interval and drift wording: corrected. Jitter defaults to plus or minus 5 percent, and the five-minute wording replaced one minute in an August 2022 docs commit with no stated reason. That the five-minute folklore comes from a code comment example stays left caveated as an inference.
- Flux pre-dry-run takeover flag and SSA docs: confirmed that both kustomize-controller flags are documented. Whether helm-controller can recover a stuck dry-run was not settled, which is the open override-manager gap.
- Mutating Admission Policy release status: corrected. It is GA in v1.36, and the gate was registered in v1.30 as an inert alpha placeholder, which explains pages that say v1.30.
- StorageVersionMigration GA in v1.37: confirmed and corrected in place. Progress is text in the `Running` condition message with no numeric field.
- Requeue true backoff: corrected. Issue 808 is a documentation request that does not claim immediate requeue, and PR 3107 deprecated `Requeue: true` while PR 3574 to document it is open.
- Kubernetes v1.36 staleness mitigation: corrected (four controllers, and the StatefulSet metric was unregistered in v1.36.0 and registered in v1.37). `MonitorInformerStaleness` is not found in source, and that stays left caveated.
- Scale numbers from model digests: KEP-1040 was read in full and the APF finding added. The KEP README history stops at v1.26 against `kep.yaml` recording stable in v1.29, which stays left caveated. Other digest-sourced scale numbers are still marked for recheck.

## Needs manual fetch

These sources could not be read by the tools in this pass. Saving the page or a transcript into `raw/` lets a later ingest use them.

| Cluster | URL | Reason |
|---|---|---|
| b1-unverified-claims | https://medium.com/@SkyscannerEng/how-a-couple-of-characters-brought-down-our-site-356ccaf1fbc3 | web_scrape returned empty content |
| b1-recheck-kro-crossplane | https://docs.crossplane.io/latest/guides/crossplane-pods/ | web_scrape returned an empty body; read the same page from the crossplane/docs repo via gh instead |
| b1-recheck-kro-crossplane | https://api.github.com/search/code (kro InstanceRequeueInterval) | GitHub code search returned HTTP 403 for API rate limit; used per-file contents API instead |
| m1-finalizers | https://raw.githubusercontent.com/kubernetes-sigs/cluster-api/main/docs/book/src/tasks/automated-machine-management/machine-deletion-phase-hooks.md | web_scrape returned an empty body; guessed path may not exist on main |
| m1-finalizers | gh api search/code (GitHub code search) | returned 404 for all repos; file paths found through git tree listings instead |
| m2-ownership-gc | OneUptime controller-author blog (URL unknown) | web_search returned no results for any query. The post was later located through the oneuptime.com blog sitemap and read in full, see [[sources/oneuptime-finalizers-custom-controllers]]. It is a vendor how-to that repeats the finalizer controller pattern and adds practice points on registration time, failure retry, naming and timeouts. It says nothing about owner references or garbage collection, so the m2 question stays open |
| m2-ownership-gc | Kubernetes finalizers blog (URL not supplied) | not re-read; web_search empty |
| m2-ownership-gc | Conference talks on GC or cross-namespace ownership | web_search returned empty results |
| m2-ownership-gc | kro KREP-004 and KREP-014 documents | KREP-004 now read, see [[sources/kro-krep-004]] (closed unmerged proposal); KREP-014 now read, see [[sources/kro-krep-014]] (closed unmerged proposal) |
| m2-ownership-gc | https://github.com/crossplane/crossplane-runtime/issues/1150 | now read in full, see [[sources/crossplane-runtime-issue-1150]]: body, three comments and timeline. The issue is open with no maintainer comment. It adds the six-step root cause, reports of the same hang on AWS and Kubernetes providers, and a comment that pull request 1113 removes the usual trigger but not the case where the usage object never existed. It does not describe the provider-absent case, so the m2 question stays open |
| m4-ssa-conflict-policy | https://cloud.google.com/config-connector/docs/concepts/ways-to-install | web_scrape returned empty content for this guessed URL, which returns 404. The real page, `concepts/installation-types`, is now read, see [[sources/config-connector-installation-types]]. It covers install types, identity and namespaced versus cluster mode, and it does not mention field managers or server-side apply, so it does not answer the m4 question. No Config Connector docs page on field managers or SSA has been found. |
| m5-informers-caches | https://docs.crossplane.io/latest/guides/performance/ | web_scrape returned an empty body; the URL was a guess and the docs repo has no such file |
| m6-admission-crds | https://raw.githubusercontent.com/kyverno/website/main/content/en/docs/high-availability/_index.md | Scrape returned empty content because the docs moved. The new path was read through the gh API. |
| m7-operators-idempotency | https://kro.run/docs/concepts/instances/ | web_scrape returned empty content; replaced by the same docs read from GitHub source |
| m7-operators-idempotency | https://cloud.google.com/config-connector/docs/concepts/resource-acquisition | web_scrape returned empty content (guessed URL, may not exist). The URL redirects and then returns 404. The page that covers acquisition is `how-to/managing-deleting-resources`, now read in full, see [[sources/config-connector-managing-deleting-resources]]. It covers acquisition by name or ID, the `resourceID` requirement for service-generated-ID kinds, three kinds that cannot be acquired, and the `deletion-policy: abandon` annotation. It does not say what happens to differing field values on acquisition. The managing-conflicts page is still not read in full |

## What changed, what is missing, and where to go next

The pass changed the wiki mostly through corrections and added source-level detail, not through new open questions. The b1 rechecks corrected pages in place on Argo CD polling and sharding, the Crossplane poll and reconcile-rate values, kro's released-version defaults, Flux's jitter, and the Mutating Admission Policy and StorageVersionMigration stages. They marked two pages contradicted (the controller-runtime read-your-writes example and the Crossplane concurrency comparison). The m1 to m7 dossiers added findings for finalizer names, ownership and garbage collection, status conditions, server-side apply, caches, admission, and operators. Cluster API v1.15.0 final does not exist, so every v1.15 statement remains a release-candidate claim.

What could not be found is mostly absence and unreadable material. No Crossplane maintainer reply exists on issue 7801, no documentation covers a namespaced managed resource when a namespace is deleted while the provider is down, no KEP covers cross-namespace ownership, no official CRD count limit exists, no selection criteria for operator frameworks were found, and no source ranks observedGeneration placement or condition polarity. The remaining reads are gated on unreadable pages: the Config Connector docs for field managers, the Crossplane performance guide path, the KREP documents, the Joe Beda book attribution, and the conference talks and video-hosted incident reports.

The user is best placed to close the 14 resolved-candidate gaps first, starting with the ones whose remainder is a single named detail: the Argo CD and Flux finalizer gaps, Cluster API issue 1514, informer resync, CEL cost limits, the conversion webhook and garbage collection gap, and Config Connector conflict handling. The three still-open gaps are decisions the user can make without more research. "Best default conflict policy" and "criteria for choosing an operator framework" can be closed as "no source answers this; see the options pages", and the provider-down namespace case needs a cluster experiment rather than more reading. Among the partial gaps, the observedGeneration placement and condition polarity gaps are the nearest to closure, because the evidence is complete and only a normative ranking is missing. The user decides whether to close them.
