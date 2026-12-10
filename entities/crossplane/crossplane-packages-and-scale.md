---
title: "Crossplane: Packages and scale"
type: entity
status: active
created: 2026-11-25
updated: 2026-12-10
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
  - id: crossplane-pods-guide
    hash: acc73d5ef3c1
    ingested: 2026-12-10
  - id: crossplane-package-revision-types
    hash: 7badf81a84d8
    ingested: 2026-12-10
---

# Crossplane: Packages and scale

## Providers as installable packages

The Providers dossier adds the package view of Crossplane providers. A `Provider` object installs an OCI package, each upgrade creates a `ProviderRevision`, `ProviderConfig` and `ClusterProviderConfig` select credentials, and install policies control pull behavior and revision activation. Provider families answered the CRD scaling problem, see [[examples/crossplane-provider-families-let-operators-install-only-the-cloud-services-they-use]]. Removing a provider before its managed resources abandons them, see [[findings/removing-a-crossplane-provider-before-its-managed-resources-abandons-the-cloud-resources]]. Generated providers come from [[entities/upjet]]. A maintainer-authored positioning against the cloud add-ons is in [[comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso]]. [[sources/research-provider]]

## Crossplane pods and the RBAC manager (Pods guide)

A base install is two pods in `crossplane-system`. The `crossplane` pod runs an init container, which installs the core CRDs (CompositeResourceDefinitions, Compositions, Configurations, Providers, Locks, DeploymentRuntimeConfigs), configures webhooks and installs supplied packages, and then a core container that enforces desired state, runs leader election and serves webhooks. The `crossplane-rbac-manager` pod waits in an init container for the `CompositeResourceDefinition` and `ProviderRevision` resources, then creates and binds roles for Provider ServiceAccounts, lets the `crossplane` ServiceAccount create managed resources, and creates ClusterRoles for Crossplane resources. It is on by default and is disabled with `rbacManager.deploy: false` or by deleting its deployment, at the price of defining permissions by hand. See [[findings/the-crossplane-admin-and-edit-clusterroles-grant-full-access-to-every-secret-in-the-cluster]].

Running more than one Crossplane pod needs `--leader-election`, since multiple pods without it are unsupported. The guide says redundancy is not needed in most deployments because Kubernetes restarts failed pods. Editing the Deployment restarts the pod, and flags such as `--poll-interval`, `--sync-interval` and `--max-reconcile-rate` are set there or in Helm values. Reconcile rate and worker-pool wording: [[findings/the-crossplane-v2-5-docs-describe-max-reconcile-rate-as-a-rate-but-source-treats-it-as-a-worker-pool-size-alias]]. [[sources/crossplane-pods-guide]]

## Packaging and governance in the abstraction-models dossier

An engineer's July 2026 blog describes Crossplane's shape as an XRD plus a Composition function pipeline (patch-and-transform, KCL, Go templating, Python) plus managed resources, distributed as OCI Configuration packages that pin providers and functions, and notes that Upjet generates providers from Terraform providers, which kro lacks. The same post calls Crossplane CNCF Incubating, which conflicts with the graduation recorded above from the project's announcement and InfoQ. The wiki treats the blog label as a likely stale dated claim and does not change this page's status for it. Crossplane v2 XRDs default to Namespaced scope, so an XR can compose only resources in its own namespace, with Cluster and LegacyCluster as alternatives, and breaking schema changes need a new XRD or a conversion webhook. See [[comparisons/crossplane-versus-kro-packaging-distribution-and-governance-according-to-an-engineers-blog]], [[findings/go-template-compositions-need-hand-written-ordering-and-deletion-guards]], and [[entities/kpt]]. [[sources/research-kro-and-abstraction-models]]

## CRD count, provider families, and scale in the scale dossier

The scale dossier records why Crossplane strains the control plane: providers installed hundreds of CRDs where most add-ons install tens, provider-aws installed more than 900, and installation could leave the API unresponsive for up to an hour. The project chose provider families over CRD filtering or lazy loading, which cuts a typical user from more than 900 CRDs to about 176 at the cost of about 9 provider pods instead of 2. The dossier found no source on cloud API rate limits or on Crossplane v2 scaling guidance after 2023. See [[decisions/split-a-large-provider-into-families-or-filter-or-lazy-load-its-crds]], [[findings/splitting-a-provider-into-a-family-trades-fewer-crds-for-more-pods-and-memory]], [[examples/upbound-tested-a-multi-cloud-control-plane-of-about-2000-managed-resources-and-upstreamed-kubernetes-fixes]], [[concepts/scale-and-sharding]], and [[sources/research-scale-and-sharding]].


## Cache and performance guidance in the m5 dossier

Crossplane core strips CRD OpenAPI schemas from typed CRDs in one cache, does not cache Secrets, and defaults to 100 concurrent reconciles. The docs give a one-minute poll interval and a one-hour sync interval. No Crossplane performance or sharding guide was found. See [[findings/crossplane-core-strips-crd-schemas-from-its-cache-and-no-crossplane-performance-or-sharding-guide-was-found]]. [[sources/research-gap-m5-informers-caches]]

## Packages, scaling, and function-kro status (o8 dossier)

Packages: only one revision of a Provider or Configuration is Active, `revisionActivationPolicy` is `Automatic` by default or `Manual`, one Inactive revision is kept by default, and `skipDependencyResolution` ignores dependencies. The resolver is the Lock controller, which never modifies the Lock and creates one missing dependency at a time, and dependency version upgrades and downgrades are alpha. The Function package policy was not found. See [[findings/the-crossplane-lock-resolver-never-modifies-the-lock-and-creates-only-the-first-missing-dependency]], [[findings/crossplane-dependency-version-upgrades-and-downgrades-are-alpha-and-downgrades-need-both-feature-flags]], [[findings/crossplane-activation-policy-and-history-defaults-are-documented-for-providers-and-configurations-and-were-not-found-for-functions]], and [[decisions/let-crossplane-resolve-package-dependencies-or-pin-versions-and-skip-resolution]].

Scaling: v2.5.0 (2026-11-24) adds an alpha garbage collector for unused CompositionRevisions with `spec.unusedRevisionHistoryLimit` defaulting to 1, see [[examples/crossplane-v2-5-0-released-2026-11-24-with-alpha-compositionrevision-garbage-collection-and-an-upgrade-ownership-fix]]. Correction note: the docs Pods guide still calls `--max-reconcile-rate` a per-second rate while v2.1.0 renamed it `--max-concurrent-reconciles`, a worker pool size, and no numeric capacity limit or independent benchmark was found. The release that changed the XR circuit breaker default from 50 burst (v2.1.0 notes) to 100 (v2.5.0 source) was not traced.

Status: `function-kro` approximates kro built-in conditions from one run and sets only declared status paths on the desired XR, see [[findings/function-kro-approximates-kro-built-in-conditions-from-one-run-and-writes-only-declared-status-paths-to-the-desired-xr]]. v2.5.0 reserves `status.crossplane` on modern XRs. [[sources/research-gap-o8-crossplane-residuals]]
## Package and revision API types

The Go types for packages put the upgrade policy on the package and the activation state on the revision. A package has `revisionActivationPolicy` (Automatic or Manual, default Automatic), `revisionHistoryLimit` (default 1, 0 disables), `packagePullPolicy` (default IfNotPresent), `ignoreCrossplaneConstraints` and `skipDependencyResolution` (both default false). Each revision has `desiredState` (Active or Inactive) and a `revision` number that its comment links to garbage collection under the parent's history limit. Functions embed the same package and revision specs, so these fields exist on them too.

The package status shows upgrade progress: `currentRevision` names the newest revision "whether it has been activated or not", and `currentIdentifier` records the source last used and decides whether `IfNotPresent` checks for an update. A revision's status carries dependency counts (found, installed, invalid), owned-object references, capabilities, and `resolvedImage`, which differs from `spec.image` when an image config rewrites the path. See [[findings/crossplane-package-types-put-activation-and-history-policy-on-the-package-and-desired-state-and-revision-number-on-the-revision]]. [[sources/crossplane-package-revision-types]]
