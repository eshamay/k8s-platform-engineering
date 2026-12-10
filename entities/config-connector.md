---
title: Config Connector
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: research-gap-m1-finalizers
    hash: 014549e333b6
    ingested: 2026-11-26
  - id: research-universal-control-plane
    hash: 037575049a4c
    ingested: 2026-11-25
aliases: [KCC, Google Config Connector]
tags: [tool, provider, gcp]
---

# Config Connector

Config Connector (KCC) is Google's set of provider controllers that expose Google Cloud resources as Kubernetes custom resources, so they receive the same RBAC and GitOps flow as any other object. It is one of the controllers that act directly on an external system, which is the "direct control" pattern described in the Kubernetes controller documentation. [[sources/research-universal-control-plane]]

## Deletion and acquisition behavior

Deleting a Config Connector resource deletes the associated Google Cloud resource by default. Setting the annotation `deletion-policy: abandon` retains the cloud resource. Config Connector also acquires an existing cloud resource when the manifest name matches it, which helps with migration but can collide with resources that were never meant to be managed. See [[findings/destructive-deletion-of-external-resources]] and [[findings/immutable-fields-and-drift-collisions]].

## Facets

- [[entities/config-connector/config-connector-reconciliation|Config Connector: Reconciliation and drift]]: Reconciliation strategy; Ignoring unspecified fields; Controller types; Coverage gap in the operator-pattern dossier; Reconcile interval and drift cadence in the reconcile-defaults dossier; Cache choices (m5 dossier); Conflict handling when two objects target one resource (m7 dossier); Controller kind per resource and cadence from the o9 dossier
- [[entities/config-connector/config-connector-apply-and-status|Config Connector: Apply, status and admission]]: Status semantics; Conditions; Status semantics read from source in the m3 dossier; Server-side apply and field managers (m4 dossier); Admission and CRD footprint
- [[entities/config-connector/config-connector-deletion|Config Connector: Deletion and acquisition]]: Idempotent create by acquisition; Deletion policy and finalizer behavior; Abandon policy versus owner references; Acquire by name and the abandon annotation; Acquisition side effects and a failed create in the leaked-resources dossier; Install modes, deletion policy, and known issues (o4 dossier)
- [[entities/config-connector/config-connector-integrations|Config Connector: Platforms and integrations]]: Role in platforms; Credentials and GitOps role; Leaf provider beneath composite layers; Permission model beneath compositions; Provider behavior in the Providers dossier; Named as a kro-compatible leaf provider; Under a GitOps agent (o3 dossier)
- [[entities/config-connector/config-connector-adoption|Config Connector: Landscape, pitfalls and adoption]]: Landscape view: identity and ordering; Adopters file; First-party pitfall reports from the other-tool pitfalls dossier; The Medium practitioner post, read in full (secondary)

## To research

The dossier read only the delete and manage page, through a summarizing fetch. Scale behavior is unknown. Correction note 2026-11-26: resource coverage by controller and the reconcile interval are now read from source, see [[entities/config-connector/config-connector-reconciliation#Controller kind per resource and cadence from the o9 dossier|entities/config-connector/config-connector-reconciliation#controller-kind-per-resource-and-cadence-from-the-o9-dossier]]. See [[open-knowledge-gaps]].

