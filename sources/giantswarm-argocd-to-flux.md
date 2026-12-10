---
title: "Giant Swarm blog: GitOps with Flux (2021 account of choosing Flux over Argo CD)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: giantswarm-argocd-to-flux
    hash: ef2855105a31
    ingested: 2026-12-10
aliases: []
tags: [flux, argo-cd, giant-swarm, migration, multi-tenancy, adopters, vendor-blog]
---

# Giant Swarm blog: GitOps with Flux (2021 account of choosing Flux over Argo CD)

> [!NOTE]
> **Raw file:** `raw/giantswarm-argocd-to-flux` (staged on 2026-12-10 from https://www.giantswarm.io/blog/gitops-with-flux-giant-swarm)<br>
> **Author and date:** Ross Fairbanks, Giant Swarm, 2021-11-09. It is the second post in a series; the first covers Argo CD.<br>
> **Caveat:** A vendor blog by a managed-Kubernetes company, written in 2021 against Flux v2 "close to general release". Both tools have changed since, and Argo CD has gained multi-tenancy features. The migration account is two sentences; the rest is an overview of Flux.

## Summary

Giant Swarm, a managed Kubernetes provider, says in this 2021 post that it first used Argo CD because it liked Argo CD's config management plugin support, and that it now uses Flux internally and offers Flux as a managed service in its management clusters for managing apps and clusters. The stated reason for choosing Flux is multi-tenancy. The post gives no cluster counts, migration steps, dates for the switch or problems met. It is a named-organization account, written by an engineer at the organization, and it is the only primary Argo CD-to-Flux account the wiki holds.

The remaining text describes Flux v2 as of late 2021: the GitOps Toolkit controllers, bootstrapping, image automation and Flagger. Its conclusion says Flux lagged Argo CD in features and maturity, and that Argo CD had several multi-tenancy mechanisms where Flux's were still evolving. That conclusion sits beside the author's own statement that multi-tenancy made Flux the better choice for Giant Swarm, so the post does not give one verdict on multi-tenancy for both tools. The second view is dated 2021 and has not been re-checked against either project's current documentation.

## Key claims

- Adoption order: "We initially used [ArgoCD](/blog/gitops- with-argocd-giant-swarm) as we liked its config management plugin support." Locator: intro paragraph.
- Current use: "However, we now use both Flux internally and offer it as a managed service in our management clusters for managing apps and clusters." Locator: intro paragraph.
- Reason for choosing Flux: "Choosing between ArgoCD and Flux is not a straightforward decision but in our case our multi tenancy requirements make Flux the better choice." Locator: intro paragraph.
- The post lists Giant Swarm as an adopter: "In fact Giant Swarm is a recent [adopter of Flux](https://fluxcd.io/adopters/)!" Locator: intro paragraph.
- Flux's state in 2021: "As I write, Flux v2 is close to general release, with its APIs now stable." Locator: "Some History".
- Flux v1 and v2 differ: "Not just a normal server progression, however, but two distinct versions that are entirely different, and incompatible." Locator: "Some History".
- The GitOps Engine collaboration ended: "the Flux project eventually decided to go their own way, and [dropped their involvement](https://fluxcd.io/docs/migration/faq-migration/#is-the-gitops-toolkit-related-to-the-gitops-engine) with the GitOps Engine". Locator: "Some History".
- Controller split: "One of the main aims of the big re-write was to separate out the core features into a number of discrete components that follow the Kubernetes controller pattern." Locator: "GitOps Toolkit".
- Image automation depends on CI maturity: "This level of automation isn’t for everyone, as it necessarily relies on a mature CI/CD pipeline for success." Locator: "Image Automation Controllers".
- Bootstrap is idempotent, and the Argo project's equivalent was young: "The bootstrapping mechanism is idempotent, and is useful for both, creating and re-creating clusters. The Argo project has a similar, fledgling mechanism called [Autopilot](https://argocd-autopilot.readthedocs.io/en/stable/)." Locator: "Bootstrapping".
- Flagger moved under Flux: "it has [recently been brought under the Flux umbrella](https://fluxcd.io/blog/2021/01/january-2021-update/#flagger-moves-under-flux-cd)". Locator: "Flagger".
- Multi-tenancy view in the conclusion (2021): "whilst ArgoCD has a number of different mechanisms to manage multi-tenancy environments, this is something that’s [still evolving](https://github.com/fluxcd/flux2/pull/582) for Flux." Locator: "Conclusion".
- Scope difference by design: "ArgoCD can ‘read’ Kubernetes configuration from a wide number of tools, whereas the Flux project has deliberately chosen to limit the scope to Kustomize and Helm charts." Locator: "Conclusion".
- The author asks for reader accounts: "Did you swap ArgoCD for Flux or the other way around?" Locator: last paragraph.

## Relevance

This is the wiki's first named account of an organization moving from Argo CD to Flux, recorded in [[examples/giant-swarm-chose-flux-over-argo-cd-in-2021-because-of-its-multi-tenancy-requirements]]. It adds a dated, vendor-authored data point to [[entities/flux/flux-adoption]], [[entities/argo-cd/argo-cd-adoption]] and [[comparisons/flux-versus-argo-cd-isolation-ordering-and-interface-according-to-a-vendor-blog]], and evidence on the open gap "Argo CD versus Flux head-to-head behavior" (g-20261125-acc1). Giant Swarm also appears among the vendors and consultancies in [[sources/flux-adopters]]. The multi-tenancy mechanisms the post compares are read from current documentation in [[examples/flux-multi-tenancy-repository-isolates-tenants-with-service-account-impersonation]] and [[comparisons/flux-versus-argo-cd-drift-and-prune-defaults]].
