---
title: Crossplane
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
  - id: research-admission-webhooks-and-cel
    hash: c04dbed76ad9
    ingested: 2026-11-25
  - id: research-gap-b1-unverified-claims
    hash: d152f98abb04
    ingested: 2026-11-26
aliases: []
tags: [tool, platform]
---

# Crossplane

A Kubernetes extension that turns the cluster into a [[concepts/universal-control-plane]] for external infrastructure. It introduces [[concepts/provider|providers]], [[concepts/managed-resource|managed resources]], [[concepts/composite-resource|composite resources]], and [[concepts/composition|compositions]]. [[sources/krm-platform-vocabulary]]

## Compositions and functions

A CompositeResourceDefinition (XRD) defines a platform-team-owned API schema, and a Composition maps each composite resource to a pipeline of functions. Functions are gRPC servers that receive observed state, accumulated desired state, and input, and return new desired state. Crossplane applies that state and re-observes on each reconcile. The documentation summarizes this as "A pipeline of functions accumulates desired state." This moves composition logic out of YAML templating and into code with state feedback on each loop. The Crossplane home page frames the project as a way to "Extend Kubernetes to manage any resource anywhere" but names no adopters. Crossplane applies composed resources with its own service account, so RBAC on the composite resource API is the main guardrail. [[sources/research-universal-control-plane]]

See [[comparisons/ordering-models-flux-argo-cd-kro-crossplane]] and [[findings/blast-radius-and-privilege-centralization]].

## Facets

- [[entities/crossplane/crossplane-reconciliation|Crossplane: Reconciliation and drift]]: Declarative framing; Reconcile cadence; Convergence behavior; Drift behavior of managed resources; Observe, Create, Update, Delete and create tracking; Idempotency and external names; Reconcile rate as an external API budget; Poll interval defaults in the reconcile-defaults dossier; Issue 7221 from the operator loop dossier; Create-pending opt-out in the leaked-resources dossier; External-name default by kind (m7 dossier)
- [[entities/crossplane/crossplane-apply-and-status|Crossplane: Apply, status and admission]]: Spec and status of composite resources; Server-side apply; Admission behavior; Conditions: Synced and Ready; Source-code recheck of status, SSA, and scaling (2026-11-26)
- [[entities/crossplane/crossplane-deletion|Crossplane: Deletion and ownership]]: Finalizers, deletion policy, and teardown ordering; Owner references and composite deletion policy; Managed resource management policies, usages, and scale; Deletion and drift guard rails in the pitfalls dossier; Namespace deletion and the owner-reference cascade
- [[entities/crossplane/crossplane-compositions|Crossplane: Compositions and XRDs]]: XRDs as GVK factories; XRD scope, versions, and immutability; Composition as a replacement for a bespoke controller; Composite resources, composition functions, claims, and v2; Composition authoring history and function operations; Four layers, v2 changes, and CNCF graduation; Update from the v2.5 verification pass (2026-11-26)
- [[entities/crossplane/crossplane-packages-and-scale|Crossplane: Packages and scale]]: Providers as installable packages; Packaging and governance in the abstraction-models dossier; CRD count, provider families, and scale in the scale dossier; Cache and performance guidance in the m5 dossier; Packages, scaling, and function-kro status (o8 dossier)
- [[entities/crossplane/crossplane-adoption|Crossplane: Adoption and integrations]]: Hosting Crossplane under a GitOps agent; Adoption patterns, costs, and alternatives; Position in the tooling landscape; Adopters file re-read; Composing ACK or Config Connector objects (o3 dossier); Config Connector comparison and poll defaults (o4 dossier); A Terraform user's objections, disaster recovery, and a dated flag (secondary)

## Related concepts

[[concepts/custom-resource-definition]], [[concepts/finalizers]], [[concepts/self-healing-and-drift-detection]]

## To research

Architecture, composition functions, provider scaling, claims, adoption stories, pitfalls, and a ramp-up tutorial. See the Compositions versus kro gap in [[open-knowledge-gaps]].

