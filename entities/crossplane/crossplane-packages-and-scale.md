---
title: "Crossplane: Packages and scale"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/crossplane]]"
sources:
  - id: research-provider
    hash: 7e43edcd71be
    ingested: 2026-11-25
  - id: research-kro-and-abstraction-models
    hash: d43d3775cbbd
    ingested: 2026-11-25
  - id: research-scale-and-sharding
    hash: d082d1d36d7e
    ingested: 2026-11-25
  - id: research-gap-m5-informers-caches
    hash: 1a6a4969c0c2
    ingested: 2026-11-26
  - id: research-gap-o8-crossplane-residuals
    hash: 35c6f2fb6101
    ingested: 2026-11-26
---

# Crossplane: Packages and scale

## Providers as installable packages

The Providers dossier adds the package view of Crossplane providers. A `Provider` object installs an OCI package, each upgrade creates a `ProviderRevision`, `ProviderConfig` and `ClusterProviderConfig` select credentials, and install policies control pull behavior and revision activation. Provider families answered the CRD scaling problem, see [examples/crossplane-provider-families-let-operators-install-only-the-cloud-services-they-use](../../examples/crossplane-provider-families-let-operators-install-only-the-cloud-services-they-use.md). Removing a provider before its managed resources abandons them, see [findings/removing-a-crossplane-provider-before-its-managed-resources-abandons-the-cloud-resources](../../findings/removing-a-crossplane-provider-before-its-managed-resources-abandons-the-cloud-resources.md). Generated providers come from [entities/upjet](../upjet.md). A maintainer-authored positioning against the cloud add-ons is in [comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso](../../comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso.md). [sources/research-provider](../../sources/research-provider.md)

## Packaging and governance in the abstraction-models dossier

An engineer's July 2026 blog describes Crossplane's shape as an XRD plus a Composition function pipeline (patch-and-transform, KCL, Go templating, Python) plus managed resources, distributed as OCI Configuration packages that pin providers and functions, and notes that Upjet generates providers from Terraform providers, which kro lacks. The same post calls Crossplane CNCF Incubating, which conflicts with the graduation recorded above from the project's announcement and InfoQ. The wiki treats the blog label as a likely stale dated claim and does not change this page's status for it. Crossplane v2 XRDs default to Namespaced scope, so an XR can compose only resources in its own namespace, with Cluster and LegacyCluster as alternatives, and breaking schema changes need a new XRD or a conversion webhook. See [comparisons/crossplane-versus-kro-packaging-distribution-and-governance-according-to-an-engineers-blog](../../comparisons/crossplane-versus-kro-packaging-distribution-and-governance-according-to-an-engineers-blog.md), [findings/go-template-compositions-need-hand-written-ordering-and-deletion-guards](../../findings/go-template-compositions-need-hand-written-ordering-and-deletion-guards.md), and [entities/kpt](../kpt.md). [sources/research-kro-and-abstraction-models](../../sources/research-kro-and-abstraction-models.md)

## CRD count, provider families, and scale in the scale dossier

The scale dossier records why Crossplane strains the control plane: providers installed hundreds of CRDs where most add-ons install tens, provider-aws installed more than 900, and installation could leave the API unresponsive for up to an hour. The project chose provider families over CRD filtering or lazy loading, which cuts a typical user from more than 900 CRDs to about 176 at the cost of about 9 provider pods instead of 2. The dossier found no source on cloud API rate limits or on Crossplane v2 scaling guidance after 2023. See [decisions/split-a-large-provider-into-families-or-filter-or-lazy-load-its-crds](../../decisions/split-a-large-provider-into-families-or-filter-or-lazy-load-its-crds.md), [findings/splitting-a-provider-into-a-family-trades-fewer-crds-for-more-pods-and-memory](../../findings/splitting-a-provider-into-a-family-trades-fewer-crds-for-more-pods-and-memory.md), [examples/upbound-tested-a-multi-cloud-control-plane-of-about-2000-managed-resources-and-upstreamed-kubernetes-fixes](../../examples/upbound-tested-a-multi-cloud-control-plane-of-about-2000-managed-resources-and-upstreamed-kubernetes-fixes.md), [concepts/scale-and-sharding](../../concepts/scale-and-sharding.md), and [sources/research-scale-and-sharding](../../sources/research-scale-and-sharding.md).


## Cache and performance guidance in the m5 dossier

Crossplane core strips CRD OpenAPI schemas from typed CRDs in one cache, does not cache Secrets, and defaults to 100 concurrent reconciles. The docs give a one-minute poll interval and a one-hour sync interval. No Crossplane performance or sharding guide was found. See [findings/crossplane-core-strips-crd-schemas-from-its-cache-and-no-crossplane-performance-or-sharding-guide-was-found](../../findings/crossplane-core-strips-crd-schemas-from-its-cache-and-no-crossplane-performance-or-sharding-guide-was-found.md). [sources/research-gap-m5-informers-caches](../../sources/research-gap-m5-informers-caches.md)

## Packages, scaling, and function-kro status (o8 dossier)

Packages: only one revision of a Provider or Configuration is Active, `revisionActivationPolicy` is `Automatic` by default or `Manual`, one Inactive revision is kept by default, and `skipDependencyResolution` ignores dependencies. The resolver is the Lock controller, which never modifies the Lock and creates one missing dependency at a time, and dependency version upgrades and downgrades are alpha. The Function package policy was not found. See [findings/the-crossplane-lock-resolver-never-modifies-the-lock-and-creates-only-the-first-missing-dependency](../../findings/the-crossplane-lock-resolver-never-modifies-the-lock-and-creates-only-the-first-missing-dependency.md), [findings/crossplane-dependency-version-upgrades-and-downgrades-are-alpha-and-downgrades-need-both-feature-flags](../../findings/crossplane-dependency-version-upgrades-and-downgrades-are-alpha-and-downgrades-need-both-feature-flags.md), [findings/crossplane-activation-policy-and-history-defaults-are-documented-for-providers-and-configurations-and-were-not-found-for-functions](../../findings/crossplane-activation-policy-and-history-defaults-are-documented-for-providers-and-configurations-and-were-not-found-for-functions.md), and [decisions/let-crossplane-resolve-package-dependencies-or-pin-versions-and-skip-resolution](../../decisions/let-crossplane-resolve-package-dependencies-or-pin-versions-and-skip-resolution.md).

Scaling: v2.5.0 (2026-11-24) adds an alpha garbage collector for unused CompositionRevisions with `spec.unusedRevisionHistoryLimit` defaulting to 1, see [examples/crossplane-v2-5-0-released-2026-11-24-with-alpha-compositionrevision-garbage-collection-and-an-upgrade-ownership-fix](../../examples/crossplane-v2-5-0-released-2026-11-24-with-alpha-compositionrevision-garbage-collection-and-an-upgrade-ownership-fix.md). Correction note: the docs Pods guide still calls `--max-reconcile-rate` a per-second rate while v2.1.0 renamed it `--max-concurrent-reconciles`, a worker pool size, and no numeric capacity limit or independent benchmark was found. The release that changed the XR circuit breaker default from 50 burst (v2.1.0 notes) to 100 (v2.5.0 source) was not traced.

Status: `function-kro` approximates kro built-in conditions from one run and sets only declared status paths on the desired XR, see [findings/function-kro-approximates-kro-built-in-conditions-from-one-run-and-writes-only-declared-status-paths-to-the-desired-xr](../../findings/function-kro-approximates-kro-built-in-conditions-from-one-run-and-writes-only-declared-status-paths-to-the-desired-xr.md). v2.5.0 reserves `status.crossplane` on modern XRs. [sources/research-gap-o8-crossplane-residuals](../../sources/research-gap-o8-crossplane-residuals.md)
