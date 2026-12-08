---
title: kro (kube-resource-orchestrator)
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: krm-platform-vocabulary
    hash: 731a6941f9db
    ingested: 2026-11-25
  - id: research-universal-control-plane
    hash: 037575049a4c
    ingested: 2026-11-25
  - id: research-server-side-apply-and-field-ownership
    hash: 1f12c486354e
    ingested: 2026-11-25
  - id: research-admission-webhooks-and-cel
    hash: c04dbed76ad9
    ingested: 2026-11-25
  - id: research-owner-references-and-garbage-collection
    hash: bd4cc1219f2d
    ingested: 2026-11-25
aliases: [kube-resource-orchestrator]
tags: [tool, platform]
---

# kro (kube-resource-orchestrator)

A tool that, like Crossplane, adds vocabulary for building internal developer platforms by grouping resources behind a simpler API, expressed as a resource graph. [sources/krm-platform-vocabulary](../sources/krm-platform-vocabulary.md)

## What kro is

Google announced kro on 2025-01-30 as a joint effort of Google, AWS, and Microsoft. A ResourceGraphDefinition expands one end-user CRD into a graph of Kubernetes resources, including cloud resources from [entities/ack](ack.md), [entities/config-connector](config-connector.md), and Azure Service Operator. The announcement describes kro as "a Kubernetes-native framework that lets you create reusable APIs to deploy multiple resources as a single unit." The project site describes an in-cluster controller driven by one CRD that reconciles continuously with drift detection, uses CEL (typed and non-Turing-complete) to reference fields across resources, and calls itself a SIG Cloud Provider subproject. The site showed version 0.10.0, so kro is pre-1.0, and the announcement said it was not production-ready. [sources/research-universal-control-plane](../sources/research-universal-control-plane.md)

Use cases from the announcement are in [examples/self-service-gke-cluster-with-kro](../examples/self-service-gke-cluster-with-kro.md). See [findings/immature-abstractions-in-the-control-plane-ecosystem](../findings/immature-abstractions-in-the-control-plane-ecosystem.md). The dependency-graph and readiness mechanics were not visible in that page, and are covered from the composite resources dossier in [entities/kro/kro-resource-graphs](kro/kro-resource-graphs.md).

## Facets

- [kro (kube-resource-orchestrator): Resource graphs and readiness](kro/kro-resource-graphs.md): Resource graph details; ResourceGraphDefinition schema as a GVK factory; CRD generation from an RGD; Spec schema and status from composed resources; A no-code alternative to a bespoke operator; Conditions and readyWhen; Resource graphs, graph revisions, and readiness; Compositions dossier: CEL bounds, ordering, and maturity; kro and abstraction models dossier
- [kro (kube-resource-orchestrator): Controller, apply and drift](kro/kro-controller.md): Controller tuning; Drift resync and maturity; Server-side apply coverage gap; Admission behavior; Shared queue and tuning defaults; Idempotency coverage gap; Correction on the controller model and adoption evidence; Source-code recheck of tuning defaults, requeue, and conditions (2026-11-26); Informers and cache (m5 dossier); Idempotency (m7 dossier)
- [kro (kube-resource-orchestrator): Deletion and ownership](kro/kro-deletion.md): Instance deletion; Ownership of child resources; Wrapping ACK objects and the deletion-policy annotation (o3 dossier); v0.10.0 fixes and the alpha deletion policy (o4 dossier)
- [kro (kube-resource-orchestrator): Releases, ecosystem and adoption](kro/kro-releases-and-adoption.md): Relationship to GitOps; Hosting under Argo CD and use inside Crossplane; Released version v0.10.0, the Graph API, and governance; First-party pitfall reports from the other-tool pitfalls dossier; Updates from the o5 kro ecosystem dossier; Managed kro on Amazon EKS (EKS Capabilities overview); The bex.co radar post, read in full (secondary)

## Related concepts

[concepts/composite-resource](../concepts/composite-resource.md), [concepts/composition](../concepts/composition.md), [entities/crossplane](crossplane.md)

## To research

Production adopters and scale evidence, the Go source behind the documented condition names, and any promotion timeline for the Graph API (see [open-knowledge-gaps](../open-knowledge-gaps.md)). Dependency and ordering semantics, the status schema, version facts, and governance wording are covered in [entities/kro/kro-releases-and-adoption#released-version-v0100-the-graph-api-and-governance](kro/kro-releases-and-adoption.md#released-version-v0100-the-graph-api-and-governance).

