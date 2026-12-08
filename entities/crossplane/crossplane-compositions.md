---
title: "Crossplane: Compositions and XRDs"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/crossplane]]"
sources:
  - id: research-gvk-and-gvr
    hash: 5c56bb1e05a8
    ingested: 2026-11-25
  - id: research-custom-resource-definition
    hash: 6c26f7f89147
    ingested: 2026-11-25
  - id: research-operator-pattern
    hash: eab72eca2e1b
    ingested: 2026-11-25
  - id: research-composite-resource
    hash: 8640896d06b9
    ingested: 2026-11-25
  - id: research-composition
    hash: f57d89652816
    ingested: 2026-11-25
  - id: research-crossplane-deep-dive
    hash: 44034359219f
    ingested: 2026-11-25
  - id: research-gap-g3-crossplane-v2
    hash: 073a1fe74dec
    ingested: 2026-11-26
  - id: research-gap-o7-krm-functions
    hash: 35b3cd859ba9
    ingested: 2026-11-26
---

# Crossplane: Compositions and XRDs

## XRDs as GVK factories

An XRD declares `group`, `kind`, `plural`, a version list, and a `scope`, and Crossplane generates the CRD from it, so the platform team authors a new GVK and GVR. The XRD name must be `<plural>.<group>`, group and names are immutable, breaking schema changes should ship as new XRDs or through conversion webhooks, and schema edits need a Crossplane pod restart. How v1 claims differ from v2 namespaced composite resources was not clarified. [sources/research-gvk-and-gvr](../../sources/research-gvk-and-gvr.md) See [examples/xrd-and-rgd-declare-platform-gvks](../../examples/xrd-and-rgd-declare-platform-gvks.md), [findings/group-and-plural-names-are-effectively-permanent](../../findings/group-and-plural-names-are-effectively-permanent.md), and [decisions/conversion-webhook-versus-new-xrd-for-breaking-changes](../../decisions/conversion-webhook-versus-new-xrd-for-breaking-changes.md).

## XRD scope, versions, and immutability

An XRD generates a CRD for the composite resource and, in older modes, a claim CRD. Scope can be Namespaced (the default in v2) or Cluster, and `LegacyCluster` exists only on the v1 XRD API (correction recorded 2026-11-26, see below), multiple versions are allowed, breaking schema changes need conversion webhooks, schema changes may need a pod restart, and group and names cannot change after creation. The dossier read the latest documentation because the v1.14 URL returned 404. [sources/research-custom-resource-definition](../../sources/research-custom-resource-definition.md) See [comparisons/crossplane-xrds-versus-kro-resourcegraphdefinitions-as-crd-generators](../../comparisons/crossplane-xrds-versus-kro-resourcegraphdefinitions-as-crd-generators.md).

## Composition as a replacement for a bespoke controller

The operator-pattern dossier presents Crossplane compositions as a way to expose a custom API without hand-writing a controller: platform teams define composite resource APIs (XRD, XR) and map them to managed resources with a Composition that runs a function pipeline, so controller logic is configured. The page at `/latest/concepts/composition/` returned 404 during the research, so current documentation paths need checking. A later pass confirmed that the old `/latest/concepts/...` pages return 404 and are not redirected ([findings/the-old-crossplane-latest-concepts-urls-return-404-and-the-docs-redirect-rules-only-cover-end-of-life-versions](../../findings/the-old-crossplane-latest-concepts-urls-return-404-and-the-docs-redirect-rules-only-cover-end-of-life-versions.md)). [sources/research-operator-pattern](../../sources/research-operator-pattern.md) See [examples/crossplane-composition-replaces-a-hand-written-controller-for-composed-apis](../../examples/crossplane-composition-replaces-a-hand-written-controller-for-composed-apis.md) and [decisions/build-a-custom-operator-or-compose-existing-resources](../../decisions/build-a-custom-operator-or-compose-existing-resources.md).

## Composite resources, composition functions, claims, and v2

The composite resources dossier read the XR, XRD, Composition, claims, v2 upgrade, and function design pages. An XR is selected onto a Composition by `compositeTypeRef`, can follow or pin CompositionRevisions, and can be paused or forced to reconcile by annotation. A Composition is a pipeline of gRPC functions that receive observed state and return desired state, and since v1.17 this is the standard form. In v1 a namespaced claim fronted a cluster-scoped XR, while v2 makes the XR namespaced, removes claims for new-style XRDs, removes native patch-and-transform, ControllerConfig, external secret stores, and XR connection details, and has no automated migration for v1 cluster-scoped XRs. The alpha composite deletion policy can be bypassed by Argo CD's foreground propagation. [sources/research-composite-resource](../../sources/research-composite-resource.md)

The project also shipped `function-kro` in March 2026. See [concepts/composite-resource](../../concepts/composite-resource.md), [concepts/composition](../../concepts/composition.md), [entities/function-kro](../function-kro.md), [comparisons/crossplane-v1-claims-versus-v2-namespaced-composite-resources](../../comparisons/crossplane-v1-claims-versus-v2-namespaced-composite-resources.md), [comparisons/crossplane-composition-functions-versus-kro-resource-graph-execution-models](../../comparisons/crossplane-composition-functions-versus-kro-resource-graph-execution-models.md), [findings/crossplane-v2-removed-features-and-offers-no-automated-migration-for-v1-composites](../../findings/crossplane-v2-removed-features-and-offers-no-automated-migration-for-v1-composites.md), [findings/argo-cd-foreground-deletion-makes-crossplane-ignore-the-composite-deletion-policy](../../findings/argo-cd-foreground-deletion-makes-crossplane-ignore-the-composite-deletion-policy.md), and [examples/crossplane-adopters-build-self-service-platforms-and-service-catalogs-on-composite-resources](../../examples/crossplane-adopters-build-self-service-platforms-and-service-catalogs-on-composite-resources.md). Claim support in v2 is now verified against primary sources, see the v2.5 verification section below.

## Composition authoring history and function operations

The Compositions dossier traces patch and transform, then composition functions, then Crossplane 2.0. Functions are long-running gRPC servers deployed by the package manager, reached through a headless Service and secured with mTLS. Composites pin to a CompositionRevision, are polled every 60 seconds by default, and function calls therefore scale with composite count. Composition functions do not run on deletion. Version 2.0 (12 August 2025) made XRs namespaced by default, removed the claim and XR split, added the `Operation` type, and added activation policies so a cluster installs only the managed resource CRDs it needs. [sources/research-composition](../../sources/research-composition.md)

Function runner history: alpha (v1.11.0, 2023-01-31) ran containerized functions through an `xfn` sidecar in the Crossplane pod, and v1.14.0 (2023-11-01) replaced it with package-manager Deployments and moved xfn out of tree, see [findings/crossplane-moved-composition-functions-from-an-xfn-sidecar-in-v1-11-to-package-manager-deployments-in-v1-14](../../findings/crossplane-moved-composition-functions-from-an-xfn-sidecar-in-v1-11-to-package-manager-deployments-in-v1-14.md) and [examples/crossplane-v1-14-0-shipped-beta-functions-on-2023-11-01-and-broke-compatibility-with-alpha-functions](../../examples/crossplane-v1-14-0-shipped-beta-functions-on-2023-11-01-and-broke-compatibility-with-alpha-functions.md). The gRPC `RunFunction` contract differs from the KRM `ResourceList` contract, see [findings/crossplane-functions-speak-a-grpc-runfunction-contract-that-differs-from-the-krm-resourcelist-over-stdio](../../findings/crossplane-functions-speak-a-grpc-runfunction-contract-that-differs-from-the-krm-resourcelist-over-stdio.md). Upgrading a Function affects every CompositionRevision that uses `functionRef`, including Manual pins, see [findings/upgrading-a-crossplane-function-changes-every-composition-revision-that-uses-functionref-including-manual-pins](../../findings/upgrading-a-crossplane-function-changes-every-composition-revision-that-uses-functionref-including-manual-pins.md). [sources/research-gap-o7-krm-functions](../../sources/research-gap-o7-krm-functions.md)

Operationally, a function that omits a resource from desired state deletes it, see [findings/a-composition-function-that-omits-a-resource-from-its-desired-state-deletes-it](../../findings/a-composition-function-that-omits-a-resource-from-its-desired-state-deletes-it.md), and load and memory are discussed in [findings/function-calls-scale-with-composite-count-and-large-composites-can-exhaust-function-memory](../../findings/function-calls-scale-with-composite-count-and-large-composites-can-exhaust-function-memory.md). Case studies are [examples/vshn-appcat-sells-self-service-databases-queues-and-object-storage-through-composition-functions](../../examples/vshn-appcat-sells-self-service-databases-queues-and-object-storage-through-composition-functions.md) and [examples/imagine-learning-replaces-thousand-line-patch-and-transform-files-with-a-looping-composition-function](../../examples/imagine-learning-replaces-thousand-line-patch-and-transform-files-with-a-looping-composition-function.md). Running under Argo CD needs annotation-based resource tracking, custom Lua health checks, and a higher client QPS (50 by default, 300 suggested), see [entities/argo-cd](../argo-cd.md).

## Four layers, v2 changes, and CNCF graduation

The Crossplane deep dive summarizes the stack as four layers. Providers install CRDs and a controller for an external service, and `spec.forProvider` of each managed resource is the source of truth. An XRD generates a platform API as a CRD, a Composition turns each composite resource into a pipeline of gRPC functions, and Crossplane applies the result with server-side apply. Packages (Provider, Function, Configuration, ImageConfig) are OCI images that distribute all of it. Version 2 made composite resources namespaced by default, dropped the need for claims in new-style XRDs, allowed any Kubernetes resource in a composition, and added Operations for day-two work, which only a CNCF community blog describes. It removed native patch and transform, `ControllerConfig`, and the alpha external secret stores, and upgrades must start from v1.20. [sources/research-crossplane-deep-dive](../../sources/research-crossplane-deep-dive.md)

The project graduated in the CNCF in late 2025. The project's post reports 70 or more public adopters and 480 or more contributing companies, InfoQ says 450, and all counts are self-reported. Created by Upbound, it entered the CNCF Sandbox in 2020. See [examples/crossplane-v2-upgrade-moves-through-v1-20-the-conversion-cli-and-then-providers](../../examples/crossplane-v2-upgrade-moves-through-v1-20-the-conversion-cli-and-then-providers.md) and [examples/crossplane-adopters-build-self-service-platforms-and-service-catalogs-on-composite-resources](../../examples/crossplane-adopters-build-self-service-platforms-and-service-catalogs-on-composite-resources.md).

## Update from the v2.5 verification pass (2026-11-26)

Release v2.5.0 was published on 2026-11-24, and v1.20 reached end of life with it. This section records what the verified dossier [sources/research-gap-g3-crossplane-v2](../../sources/research-gap-g3-crossplane-v2.md) settles, and corrects earlier statements on this page.

**Claims and XRD scope.** The v2 XRD API has `scope` of `Namespaced` (the default) or `Cluster`, and rejects `claimNames`. `LegacyCluster` is a v1 XRD scope that keeps claims, and the v1 XRD API is deprecated but still served and still the storage version. Claims remain supported ("v1 legacy workloads like Claims and cluster scoped resources remain supported in Crossplane v2") and were fixed again in v2.4.0 and v2.5.0. No removal date exists. The v2.5 docs have no claims page. See [findings/the-crossplane-xrd-docs-list-legacycluster-beside-v2-scopes-although-it-exists-only-on-the-v1-xrd-api](../../findings/the-crossplane-xrd-docs-list-legacycluster-beside-v2-scopes-although-it-exists-only-on-the-v1-xrd-api.md) and [comparisons/crossplane-v1-claims-versus-v2-namespaced-composite-resources](../../comparisons/crossplane-v1-claims-versus-v2-namespaced-composite-resources.md).

**Correction on management policies and deletion.** An earlier statement here, repeated in the pitfalls section, said enabled `managementPolicies` take precedence over or override `deletionPolicy`. The code read on `main` is more specific. For legacy cluster-scoped managed resources, a deprecated `LegacyManagementPoliciesResolver` combines the two fields and deletes the external resource when both the deletion policy and the management policies allow it. Namespaced managed resources, new in v2.0.0, have no `deletionPolicy` at all, and the orphan idiom there is a policy list without `Delete`. `managementPolicies` is still beta in the v2.5 docs (on by default, removal needs two releases of deprecation). Issue 5283 to deprecate `deletionPolicy` is still open, see [examples/crossplane-issue-5283-has-left-deletionpolicy-deprecation-open-since-2024](../../examples/crossplane-issue-5283-has-left-deletionpolicy-deprecation-open-since-2024.md). The mapping from older terms is `ObserveOnly` equals `["Observe"]`, an empty list pauses, `deletionPolicy: Orphan` equals a list without `Delete`, and the default is `["*"]`.

**Conditions.** The async `Synced` problem is not fixed: the current upjet and crossplane-runtime source still reports `ReconcileSuccess` while an async operation runs, see [findings/upjet-and-crossplane-runtime-source-still-reports-reconcilesuccess-while-an-async-operation-runs](../../findings/upjet-and-crossplane-runtime-source-still-reports-reconcilesuccess-while-an-async-operation-runs.md). v2.0.0 made XR and claim conditions persist `observedGeneration`.

**Server-side apply.** The v1.20 SSA concept page has no v2.5 successor. On `main` the composite reconciler applies `resourceRefs` with force ownership under the field owner `apiextensions.crossplane.io/composite`, and issue 7453 is open and not reproduced by a maintainer, see [examples/crossplane-issue-7453-reports-an-external-ssa-writer-losing-a-field-on-a-composite-resource](../../examples/crossplane-issue-7453-reports-an-external-ssa-writer-losing-a-field-on-a-composite-resource.md).

**Deletion and garbage collection.** A cascade that deletes a managed resource without `Delete` in its policies leaves the cloud resource, see [findings/a-managed-resource-without-delete-in-its-management-policies-is-removed-from-kubernetes-but-its-cloud-resource-stays](../../findings/a-managed-resource-without-delete-in-its-management-policies-is-removed-from-kubernetes-but-its-cloud-resource-stays.md). The alpha composition `deletionPolicy` is new in v2.5.0 and sits behind `--enable-function-controlled-deletion`.

**Maturity of Operations.** Operations are alpha, see [findings/crossplane-operations-are-alpha-and-cannot-delete-resources-or-set-owner-references](../../findings/crossplane-operations-are-alpha-and-cannot-delete-resources-or-set-owner-references.md). Earlier text here relied on a CNCF community blog for them.

**Activation policies and scale.** MRDs and MRAPs are alpha in the docs, the Helm chart activates everything by default, and v2.4 and v2.5 add provider scale-to-zero and memory cuts, see [findings/the-default-crossplane-helm-install-activates-every-managed-resource-so-activation-policies-need-the-default-turned-off](../../findings/the-default-crossplane-helm-install-activates-every-managed-resource-so-activation-policies-need-the-default-turned-off.md) and [examples/crossplane-v2-4-and-v2-5-cut-memory-on-clusters-with-hundreds-to-two-thousand-crds](../../examples/crossplane-v2-4-and-v2-5-cut-memory-on-clusters-with-hundreds-to-two-thousand-crds.md). The 2023 family-split decision still stands and now has an alpha alternative, see [decisions/split-a-large-provider-into-families-or-filter-or-lazy-load-its-crds](../../decisions/split-a-large-provider-into-families-or-filter-or-lazy-load-its-crds.md). The scale dossier's statement that no source covered v2 scaling guidance is superseded: there is no single v2 scaling page, but the Pods guide, v2.1.0 notes (API Priority and Fairness, an XR circuit breaker, and `--max-concurrent-reconciles`), and design docs give guidance, and no numeric limits are documented.

**Scanners.** Pluto and kubent carry no Crossplane rules, see [findings/pluto-and-kubent-ship-no-crossplane-rules-so-deprecated-crossplane-gvks-pass-unflagged](../../findings/pluto-and-kubent-ship-no-crossplane-rules-so-deprecated-crossplane-gvks-pass-unflagged.md).
