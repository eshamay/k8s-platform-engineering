---
title: "Source: Argo CD ApplicationSet overview and Generators overview"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-applicationset-generators
    hash: 57d011ce3892
    ingested: 2026-12-10
aliases: [argo-cd-applicationset-generators]
tags: [argo-cd, applicationset, generators, multi-cluster, hub-and-spoke, templating]
confidence: high
---

> [!NOTE]
> Raw file: `raw/argo-cd-applicationset-generators`, two Argo CD operator-manual pages joined into one file: https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/applicationset/index.md and https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/applicationset/Generators.md (rendered at https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/). Read at commit 7dd93473823a50d2b5bb4f6c133d355a441e246b on the master branch and fetched 2026-12-10 through `gh api`.<br>
> The old path `docs/operator-manual/applicationset.md` returns 404 because the page became a directory with `index.md`. The per-generator pages (Cluster, Git, Matrix, Merge, SCM Provider, Pull Request, Cluster Decision Resource, Plugin, OCI, Post Selector) are only linked from these two pages and are not in the raw file, so their details here rest on one-line descriptions.<br>
> The pages are documentation, not a measurement. They give no scale figure for how many clusters or Applications one controller handles.

## Citation

"Introduction to ApplicationSet controller" and "Generators", Argo CD operator manual, `docs/operator-manual/applicationset/index.md` and `Generators.md`. https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/applicationset/index.md

## Summary

The ApplicationSet controller is a Kubernetes controller that adds an `ApplicationSet` CRD to Argo CD. It exists to manage Applications "across a large number of clusters and within monorepos" and to let tenants of a shared cluster deploy without involving a cluster administrator. It is bundled with Argo CD starting at v2.3.

An ApplicationSet has two halves. `generators` produce parameters, which are key-value pairs, and `template` is an Application spec with `{{...}}` placeholders. The controller renders the template once per parameter set, turns each result into an Argo CD `Application` in the Argo CD namespace, and leaves syncing to the Argo CD controller. The documented example uses the List generator with three clusters and `goTemplate: true` with `missingkey=error`, so a missing parameter fails the render and does not produce an empty string. Edits to the ApplicationSet, such as a new list entry, flow to the generated Applications.

Generators are classed by their data source. The Generators page names ten, though its text says nine: List (a literal list), Cluster (the clusters registered in Argo CD, reacting to additions and removals), Git (files or directory structure of a repository), Matrix (combines two generators), Merge (merges two or more, later ones overriding the base), SCM Provider (discovers repositories in an organization), Pull Request (discovers open pull requests), Cluster Decision Resource (defers to a custom resource that decides which clusters), Plugin (HTTP RPC), and OCI (files or directory structure of an OCI artifact). A Post Selector filters the output of any of them. For fleets, Cluster is the generator that reads membership from Argo CD itself, List holds it in the manifest, and Git or OCI holds it in a repository or artifact.

The intro page also lists a security warning and points at a separate Security page, not in the raw file.

Findings, example and comparison from this source: [[findings/an-applicationset-turns-fleet-membership-into-generator-data-and-the-generated-applications-are-ordinary-applications]], [[examples/an-applicationset-list-generator-fans-one-guestbook-template-out-to-three-clusters]], and [[comparisons/argo-cd-applicationset-generators-versus-flux-multi-cluster-patterns]].

## Key claims

- "enables both automation and greater flexibility managing [Argo CD](../../index.md) Applications across a large number of clusters and within monorepos" — index.md, Introduction
- "Starting with Argo CD v2.3, the ApplicationSet controller is bundled with Argo CD." — index.md, Introduction
- "The ability to use a single Kubernetes manifest to target multiple Kubernetes clusters with Argo CD" — index.md, Introduction, first bullet
- "Within multitenant clusters, improves the ability of individual cluster tenants to deploy applications using Argo CD (without needing to involve privileged cluster administrators in enabling the destination clusters/namespaces)" — index.md, Introduction, fourth bullet
- "Generators, such as the List generator, are responsible for generating *parameters*. Parameters are key-values pairs that are substituted into the `template:` section of the ApplicationSet resource during template rendering." — index.md, The ApplicationSet resource
- "Each rendered template is converted into an Argo CD `Application` resource, which is then created (or updated) within the Argo CD namespace." — index.md, Parameter substitution into templates, step 3
- "Finally, the Argo CD controller is notified of these `Application` resources and is responsible for handling them." — index.md, Parameter substitution into templates, step 4
- "The ApplicationSet controller will ensure that any changes, updates, or deletions made to `ApplicationSet` resources are automatically applied to the corresponding `Application`(s)." — index.md, Parameter substitution into templates
- "Rather than a literal list of clusters (as with the list generator), the cluster generator automatically generates cluster parameters based on the clusters that are defined within Argo CD." — index.md, generator list
- "Similar to the Git generator, but uses OCI artifacts as the source. This is useful for distributing pre-rendered manifests as versioned, immutable artifacts." — index.md, generator list, OCI
- "As of this writing there are nine generators:" — Generators.md
- "(which includes automatically responding to cluster addition/removal events from Argo CD)" — Generators.md, Cluster generator
- "The Merge generator may be used to merge the generated parameters of two or more generators. Additional generators can override the values of the base generator." — Generators.md, Merge generator
- "The SCM Provider generator uses the API of an SCM provider (eg GitHub) to automatically discover repositories within an organization." — Generators.md, SCM Provider generator
- "The Cluster Decision Resource generator is used to interface with Kubernetes custom resources that use custom resource-specific logic to decide which set of Argo CD clusters to deploy to." — Generators.md, Cluster Decision Resource generator
- "The Plugin generator makes RPC HTTP requests to provide parameters." — Generators.md, Plugin generator
- "All generators can be filtered by using the" Post Selector — Generators.md, closing paragraph (the link target is `Generators-Post-Selector.md`)
- "If you are new to generators, begin with the **List** and **Cluster** generators." — Generators.md
