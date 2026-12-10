---
title: The Crossplane admin and edit ClusterRoles grant full access to every Secret in the cluster
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: crossplane-pods-guide
    hash: acc73d5ef3c1
    ingested: 2026-12-10
aliases: []
tags: [crossplane, rbac, rbac-manager, secrets, clusterrole, least-privilege, pitfall]
---

# The Crossplane admin and edit ClusterRoles grant full access to every Secret in the cluster

## Observation

Crossplane ships an RBAC manager pod that creates ClusterRoles for people who work with Crossplane resources. The Pods guide documents three of them, and two grant much more than Crossplane types. [[sources/crossplane-pods-guide]]

- `crossplane-admin`: full access to all Crossplane types, "full access to all secrets and namespaces (even those unrelated to Crossplane)", read-only access to cluster RBAC roles, CRDs and events, and the ability to bind RBAC roles to other entities.
- `crossplane-edit`: full access to all Crossplane types and "full access to all secrets (even those unrelated to Crossplane)", with read-only namespaces and events.
- `crossplane-view`: read-only access to Crossplane types, namespaces and events, with no Secret access.

The page says the manager creates four ClusterRoles but documents three, so the fourth is not known from this source.

## Why it matters

Granting someone the ability to edit Crossplane objects also grants read and write access to every Secret in every namespace, including Secrets that have nothing to do with Crossplane. A platform team that hands `crossplane-edit` to application teams so they can create claims or composites hands over the cluster's credentials as well. The ability to bind roles in `crossplane-admin` goes further, since it allows privilege escalation to anything the binder can grant. The guide describes this as a property of the roles and does not call it a risk.

## Mitigations

Bind `crossplane-view` where read access is enough, and write narrower namespace-scoped roles for teams that create composites, in place of the cluster-wide edit role. The guide notes the RBAC manager can be disabled, but then every permission Crossplane and its providers need must be defined by hand. See [[findings/without-lockdown-flags-a-flux-kustomization-applies-with-the-controllers-own-identity]] for a comparable identity-scope pitfall in Flux, and [[entities/crossplane]] and [[concepts/provider]].
