---
title: "Argo CD: Architecture, pitfalls and adoption"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/argo-cd]]"
sources:
  - id: research-gitops-pull-based-delivery
    hash: 335ba8f50b2b
    ingested: 2026-11-25
  - id: research-flux-deep-dive
    hash: e640ec8046bc
    ingested: 2026-11-25
  - id: research-landscape
    hash: d28204a90545
    ingested: 2026-11-25
  - id: research-gap-g1-gitops-drift-incidents
    hash: 0a1a75f3cab5
    ingested: 2026-11-26
---

# Argo CD: Architecture, pitfalls and adoption

## Pitfalls

Hooks run on every sync, so they must be idempotent (see [concepts/idempotency](../../concepts/idempotency.md)). Correction note, 2026-11-26: one CNCF blog author reports that a self-heal run is a partial sync that skips hooks, so a hook is not guaranteed to run on every reconciliation, see [findings/argo-cd-self-heal-runs-a-partial-sync-that-skips-hooks-according-to-one-author-so-a-migration-hook-can-be-missed](../../findings/argo-cd-self-heal-runs-a-partial-sync-that-skips-hooks-according-to-one-author-so-a-migration-hook-can-be-missed.md). A PreSync hook can run before the ConfigMaps or Secrets it needs, and a long migration can hit a timeout while it is still running. See [findings/ordering-and-dependency-failures](../../findings/ordering-and-dependency-failures.md).

## Architecture and best practices

Argo CD has three components: an API server that serves the UI, CLI, and CI systems and handles RBAC, credentials, and webhooks; a repository server that caches Git and renders manifests; and an application controller that compares live to target state, flags OutOfSync, optionally corrects it, and runs PreSync, Sync, and PostSync hooks. Its best practices recommend separate repositories for config and application source, pinning remote Helm and Kustomize references to tags or SHAs, and leaving fields owned by other controllers (such as HPA replica counts) out of Git. Rollback is blocked while automated sync is on. Hosting Crossplane needs custom Lua health checks and annotation tracking. [sources/research-gitops-pull-based-delivery](../../sources/research-gitops-pull-based-delivery.md) See [comparisons/flux-versus-argo-cd-architecture](../../comparisons/flux-versus-argo-cd-architecture.md), [findings/rollback-is-blocked-while-automated-sync-is-on](../../findings/rollback-is-blocked-while-automated-sync-is-on.md), [findings/mutable-remote-references-change-what-a-commit-renders](../../findings/mutable-remote-references-change-what-a-commit-renders.md), and [examples/crossplane-resources-hosted-by-argo-cd](../../examples/crossplane-resources-hosted-by-argo-cd.md).

## Contrast with Flux in the Flux deep dive

A vendor comparison in the Flux deep dive describes Argo CD as centralized, with sync phases (pre-sync, sync, post-sync) for ordering and Projects for tenant isolation, whereas Flux uses distributed controllers, `dependsOn`, and namespaces with RBAC. The source is a vendor blog, and its claim that Flux lacks a native UI is flagged as dated. [sources/research-flux-deep-dive](../../sources/research-flux-deep-dive.md) See [comparisons/flux-versus-argo-cd-isolation-ordering-and-interface-according-to-a-vendor-blog](../../comparisons/flux-versus-argo-cd-isolation-ordering-and-interface-according-to-a-vendor-blog.md).

## Position in the tooling landscape

Argo CD sits in the delivery layer of [concepts/tooling-landscape](../../concepts/tooling-landscape.md). The architecture documentation describes an API server (gRPC and REST for the UI, CLI, CI, RBAC, and webhooks), a repository server that caches repositories and renders manifests from URL, revision, path, and template settings, and an application controller that "continuously monitors running applications and compares the current, live state against the desired target state" (https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/). The excerpt did not cover ApplicationSet or app-of-apps. Akuity, an Argo CD vendor, reports that it runs in nearly 60% of clusters according to the 2025 Argo CD End User Survey, that AppProjects give per-tenant RBAC, and that Kargo handles promotion, and it calls Argo CD's footprint heavier than Flux's. These are vendor claims, see [findings/landscape-comparisons-of-argo-cd-flux-port-and-kratix-come-from-vendors-with-no-independent-benchmarks](../../findings/landscape-comparisons-of-argo-cd-flux-port-and-kratix-come-from-vendors-with-no-independent-benchmarks.md). A practitioner also reports that Argo CD deletes Config Connector children without ordering, see [findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering](../../findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering.md). [sources/research-landscape](../../sources/research-landscape.md)

## Incidents and adopters from the GitOps incidents dossier

Argo CD's USERS.md lists 452 self-reported organizations ([examples/the-argo-cd-users-file-lists-452-self-reported-adopters](../../examples/the-argo-cd-users-file-lists-452-self-reported-adopters.md)), and CNCF documents Subaru's move to Argo CD with Helmfile ([examples/subaru-adopted-argo-cd-with-helmfile-to-replace-manual-deployment-procedures](../../examples/subaru-adopted-argo-cd-with-helmfile-to-replace-manual-deployment-procedures.md)). Reported incidents include a self-heal run that skipped a migration hook ([examples/argo-cd-self-heal-after-a-deny-sync-window-closed-skipped-the-migration-hook-on-two-of-five-regional-applications](../../examples/argo-cd-self-heal-after-a-deny-sync-window-closed-skipped-the-migration-hook-on-two-of-five-regional-applications.md)) and cascading deletes ([findings/deleting-or-recreating-an-argo-cd-parent-can-cascade-to-everything-it-managed](../../findings/deleting-or-recreating-an-argo-cd-parent-can-cascade-to-everything-it-managed.md)). Source: [sources/research-gap-g1-gitops-drift-incidents](../../sources/research-gap-g1-gitops-drift-incidents.md).


## Skyscanner 2021 outage

In Skyscanner's published account, Argo CD reconciled clusters against an incorrect configuration with no valid namespaces and deleted all 478 services across every availability zone and region. The post does not describe the sync policy or prune settings in use, so it establishes the behavior and not a specific misconfiguration. See [examples/skyscanner-s-2021-global-outage-an-incorrect-template-change-was-reconciled-by-argo-cd-into-deleting-478-services](../../examples/skyscanner-s-2021-global-outage-an-incorrect-template-change-was-reconciled-by-argo-cd-into-deleting-478-services.md).
