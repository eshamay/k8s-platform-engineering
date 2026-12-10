---
title: Giant Swarm chose Flux over Argo CD in 2021 because of its multi-tenancy requirements
type: example
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: giantswarm-argocd-to-flux
    hash: ef2855105a31
    ingested: 2026-12-10
aliases: []
tags: [use-case, flux, argo-cd, migration, multi-tenancy, case-study, giant-swarm]
---

# Giant Swarm chose Flux over Argo CD in 2021 because of its multi-tenancy requirements

## Scenario

Giant Swarm, a managed Kubernetes provider, wrote on 2021-11-09 that it first used Argo CD, which it liked for its config management plugin support, and later moved to Flux. By that post it used Flux internally and offered it as a managed service in its management clusters for managing apps and clusters. The author gives the reason in one sentence: "in our case our multi tenancy requirements make Flux the better choice." [[sources/giantswarm-argocd-to-flux]]

## What the account does and does not say

The post names the organization, the author's employer and the reason, which makes it a primary account. It gives no date for the switch, no number of clusters or tenants, no description of how Argo CD fell short on tenancy, and no migration steps. Giant Swarm sells managed platforms, so the post is also marketing for its Flux offering. The post's own conclusion says Argo CD had several multi-tenancy mechanisms while Flux's were "still evolving", so the preference reflects Giant Swarm's requirements and not a general ranking of the two tools.

## Dating the claim

The post was written when Flux v2 was "close to general release". Both tools have changed since: Flux's multi-tenancy model of namespaces, RBAC and service account impersonation is described in [[examples/flux-multi-tenancy-repository-isolates-tenants-with-service-account-impersonation]], and Argo CD's tenancy mechanisms and ApplicationSet features have grown since 2021. The post therefore says what Giant Swarm chose in 2021. It does not say which tool handles multi-tenancy better now.

## What to take from it

It is the only named Argo CD-to-Flux account the wiki holds, and it is a single, dated, vendor-authored data point. A search for a Flux-to-Argo CD account found no primary, named-organization account; the near-misses were a vendor piece with no named organization, an opinion post and a vendor how-to, see [[findings/other-tool-coverage-pass-gap-dispositions]]. It is the same kind of evidence as the adopter write-ups in [[examples/morgan-stanley-runs-flux-across-more-than-500-clusters-with-self-service-onboarding]] and [[examples/subaru-adopted-argo-cd-with-helmfile-to-replace-manual-deployment-procedures]]: self-reported, and not an independent audit.

## Related

[[entities/flux/flux-adoption]], [[entities/argo-cd/argo-cd-adoption]], [[comparisons/flux-versus-argo-cd-isolation-ordering-and-interface-according-to-a-vendor-blog]], [[comparisons/flux-versus-argo-cd-architecture]], [[sources/flux-adopters]]
