---
title: "kro (kube-resource-orchestrator): Resource graphs and readiness"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/kro]]"
sources:
  - id: research-declarative-vs-imperative
    hash: 570767ba4095
    ingested: 2026-11-25
  - id: research-gvk-and-gvr
    hash: 5c56bb1e05a8
    ingested: 2026-11-25
  - id: research-custom-resource-definition
    hash: 6c26f7f89147
    ingested: 2026-11-25
  - id: research-spec-status-split
    hash: 598e6132ea4f
    ingested: 2026-11-25
  - id: research-operator-pattern
    hash: eab72eca2e1b
    ingested: 2026-11-25
  - id: research-conditions
    hash: 97b224c63502
    ingested: 2026-11-25
  - id: research-composite-resource
    hash: 8640896d06b9
    ingested: 2026-11-25
  - id: research-composition
    hash: f57d89652816
    ingested: 2026-11-25
  - id: research-kro-and-abstraction-models
    hash: d43d3775cbbd
    ingested: 2026-11-25
  - id: research-gap-g3-kro
    hash: e8d7c5923d98
    ingested: 2026-11-26
---

# kro (kube-resource-orchestrator): Resource graphs and readiness

## Resource graph details

The overview documentation says a ResourceGraphDefinition holds a schema, resource templates, and CEL expressions, and kro turns it into a CRD and controller. kro infers dependency order from expressions, waits on status values that do not exist yet, supports conditionals and forEach collections, and validates definitions at apply time. CEL is deliberately non-Turing-complete so definitions terminate and are auditable. The example composes an ACK S3 bucket and a Deployment behind a WebApp API, and the page showed version 0.10.0 with a Graph feature in alpha. [sources/research-declarative-vs-imperative](../../sources/research-declarative-vs-imperative.md) See [examples/platform-team-self-service-apis-with-crossplane-and-kro](../../examples/platform-team-self-service-apis-with-crossplane-and-kro.md).

## ResourceGraphDefinition schema as a GVK factory

In an RGD, `schema` declares `apiVersion`, `kind`, and an optional `group` that defaults to `kro.run`. kro converts a SimpleSchema into an OpenAPI v3 schema, generates a CRD named `<plural>.<group>`, and infers status field types from CEL expressions. This is the same GVK-factory idea as Crossplane with a lighter authoring syntax. [sources/research-gvk-and-gvr](../../sources/research-gvk-and-gvr.md) See [examples/xrd-and-rgd-declare-platform-gvks](../../examples/xrd-and-rgd-declare-platform-gvks.md) and [concepts/gvk-and-gvr](../../concepts/gvk-and-gvr.md).

## CRD generation from an RGD

Applying a ResourceGraphDefinition makes kro validate it, generate and register a CRD, and run a dynamic controller for instances, with dependencies inferred from CEL expressions and errors caught at definition time. [sources/research-custom-resource-definition](../../sources/research-custom-resource-definition.md) See [comparisons/crossplane-xrds-versus-kro-resourcegraphdefinitions-as-crd-generators](../../comparisons/crossplane-xrds-versus-kro-resourcegraphdefinitions-as-crd-generators.md).

## Spec schema and status from composed resources

kro lets a platform author define a schema that users fill in and wire resources together with CEL expressions that reference user spec and the status of underlying resources, which also determines dependency order. This is the same spec-and-status split at the platform layer. The dossier read only the kro overview, because the ResourceGraphDefinition concept URL returned 404, so how kro builds and reports its own status schema is not established. [sources/research-spec-status-split](../../sources/research-spec-status-split.md) See [concepts/spec-status-split](../../concepts/spec-status-split.md) and [open-knowledge-gaps](../../open-knowledge-gaps.md).

## A no-code alternative to a bespoke operator

The kro overview says kro "parses the expressions, infers the dependency graph, generates a CRD, and stands up a controller - all at runtime." The operator-pattern dossier treats it as a route to a custom API that avoids writing an operator. [sources/research-operator-pattern](../../sources/research-operator-pattern.md) See [examples/kro-generates-a-crd-and-controller-at-runtime-in-place-of-a-bespoke-operator](../../examples/kro-generates-a-crd-and-controller-at-runtime-in-place-of-a-bespoke-operator.md) and [comparisons/hand-written-operator-versus-crossplane-composition-versus-kro](../../comparisons/hand-written-operator-versus-crossplane-composition-versus-kro.md).

## Conditions and readyWhen

kro's ResourceGraphDefinition reference (v0.10.0) documents `readyWhen` CEL expressions that decide when a child resource counts as ready, with a default of "exists", plus `includeWhen` and RGD conditions such as `Ready`, `GraphAccepted`, `KindReady`, and `ControllerReady`, each with an `observedGeneration` that marks staleness. RGD authors can declare their own instance conditions with `runtime.newCondition()`, which hides kro's four built-in conditions, and expression errors set `state: Error` while keeping the previous conditions. The built-in instance condition names are `InstanceManaged`, `GraphResolved`, `ResourcesReady`, and `Ready`, confirmed from the v0.10.0 documentation (correction note: they were previously inferred). The RGD-level condition set has five members, with `GraphRevisionsResolved` beside the four listed above. [sources/research-gap-g3-kro](../../sources/research-gap-g3-kro.md) [sources/research-conditions](../../sources/research-conditions.md) See [examples/kro-rgd-authors-define-instance-conditions-with-cel-and-readywhen](../../examples/kro-rgd-authors-define-instance-conditions-with-cel-and-readywhen.md) and [comparisons/provider-fixed-versus-author-defined-condition-semantics-crossplane-versus-kro](../../comparisons/provider-fixed-versus-author-defined-condition-semantics-crossplane-versus-kro.md).

## Resource graphs, graph revisions, and readiness

The composite resources dossier read the RGD overview (v0.10.0), the FAQ, and the readiness page. An RGD has `spec.schema` in SimpleSchema and `spec.resources` as templates with CEL expressions. When it is applied, kro validates it, generates and registers a CRD, and starts a dynamic controller for instances. Static analysis at creation covers the schema, the existence of referenced kinds, CEL type checking, and dependency inference including cycle rejection. The computed order lands in `status.topologicalOrder`, creation follows topological order, and deletion follows the reverse. The RGD conditions are `Ready`, `GraphRevisionsResolved`, `GraphAccepted`, `KindReady`, and `ControllerReady`. Independent resources are created in parallel, and `includeWhen` can reference only `schema.spec`. [sources/research-composite-resource](../../sources/research-composite-resource.md)

Each spec change becomes an immutable GraphRevision, and if the latest revision fails compilation, instances stop progressing with no fallback to an older one. Breaking schema changes are blocked unless `kro.run/allow-breaking-changes` is set. `readyWhen` gates dependents in an RGD, but in the newer alpha `Graph` API, which is disabled by default, it only reports health. The FAQ says the API is `v1alpha1`, and the third-party comparison blog cites v0.9.x where the docs show 0.10.0. See [findings/a-kro-graph-revision-that-fails-compilation-stops-all-instances-with-no-fallback](../../findings/a-kro-graph-revision-that-fails-compilation-stops-all-instances-with-no-fallback.md), [findings/kro-readywhen-gates-dependents-in-a-resource-graph-definition-but-only-reports-health-in-the-alpha-graph-api](../../findings/kro-readywhen-gates-dependents-in-a-resource-graph-definition-but-only-reports-health-in-the-alpha-graph-api.md), [findings/platform-api-schemas-are-contracts-and-breaking-changes-are-blocked-or-need-conversion](../../findings/platform-api-schemas-are-contracts-and-breaking-changes-are-blocked-or-need-conversion.md), and [comparisons/composition-revisions-versus-graph-revisions-for-rolling-out-platform-api-changes](../../comparisons/composition-revisions-versus-graph-revisions-for-rolling-out-platform-api-changes.md).

## Compositions dossier: CEL bounds, ordering, and maturity

The kro overview (version 0.10.0) says a ResourceGraphDefinition declares a SimpleSchema and CEL-bound resource templates, and that kro infers the dependency DAG, generates a CRD, and starts a controller. Every CEL field reference creates an edge, creation follows topological order and deletion runs in reverse, circular references fail validation, and the order appears at `status.topologicalOrder`. kro waits for expressions to be resolvable before creating a resource. It began as an AWS experiment in November 2024, renamed `ResourceGroup` to `ResourceGraphDefinition`, became a joint AWS, Azure, and Google Cloud project, and its API is `v1alpha1`. [sources/research-composition](../../sources/research-composition.md)

CEL was chosen because it terminates, has no side effects, and is type-checked at apply time, see [comparisons/where-the-expressiveness-bound-sits-in-crossplane-functions-and-kro-cel](../../comparisons/where-the-expressiveness-bound-sits-in-crossplane-functions-and-kro-cel.md). The dossier did not read kro's Readiness or Controller Tuning pages, which remains tracked in [open-knowledge-gaps](../../open-knowledge-gaps.md).

## kro and abstraction models dossier

The abstraction-models dossier is the widest single read of kro so far and it is what moves this page from draft to active. An RGD holds a `schema` written in SimpleSchema shorthand (for example `image: string | default=nginx`) and a `resources` list of templates that reference fields through `${...}` CEL expressions. kro parses them, infers the dependency graph, generates a CRD, starts a dedicated controller, and propagates status. It can wait for a status field, such as an ACK bucket ARN, that does not exist yet, and it supports `includeWhen` and `forEach`. The FAQ adds that the API is `v1alpha1` and may break, that the alpha `Graph` object bundles resources without defining a new kind and is disabled by default, and that the Helm-style checksum restart can be done with CEL hash functions. See [examples/kro-cel-hash-functions-restart-a-deployment-when-a-configmap-changes](../../examples/kro-cel-hash-functions-restart-a-deployment-when-a-configmap-changes.md).

The instances page describes the states ACTIVE, IN_PROGRESS, DELETING, and ERROR and an observe, compare, act, and report loop. kro avoids default owner references and uses ApplySets with reverse-topological deletion, see [findings/default-owner-references-delete-out-of-order-and-cannot-link-namespaced-to-cluster-scoped-objects-so-kro-uses-applysets](../../findings/default-owner-references-delete-out-of-order-and-cannot-link-namespaced-to-cluster-scoped-objects-so-kro-uses-applysets.md). kro orchestrates only Kubernetes objects and relies on ACK, Azure Service Operator, or Config Connector for cloud resources, and it has no equivalent of Upjet. AWS offers kro as a managed EKS capability. The dossier found no named production postmortem and no scale benchmark, and it did not cover the scaling limits of one dedicated controller per RGD. Governance is a Kubernetes SIG Cloud Provider subproject, and a blog's statement that it is not a CNCF project is tracked in [open-knowledge-gaps](../../open-knowledge-gaps.md).

Comparisons: [comparisons/crossplane-versus-kro-packaging-distribution-and-governance-according-to-an-engineers-blog](../../comparisons/crossplane-versus-kro-packaging-distribution-and-governance-according-to-an-engineers-blog.md), [comparisons/render-time-versus-controller-driven-abstraction-helm-kustomize-kpt-score-crossplane-kro-and-radius](../../comparisons/render-time-versus-controller-driven-abstraction-helm-kustomize-kpt-score-crossplane-kro-and-radius.md), and the worked build in [examples/build-the-same-storageapp-api-with-kro-and-with-a-crossplane-go-templating-composition](../../examples/build-the-same-storageapp-api-with-kro-and-with-a-crossplane-go-templating-composition.md). [sources/research-kro-and-abstraction-models](../../sources/research-kro-and-abstraction-models.md)
