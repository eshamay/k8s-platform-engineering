---
title: An ApplicationSet turns fleet membership into generator data, and the generated Applications are ordinary Applications
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-applicationset-generators
    hash: 57d011ce3892
    ingested: 2026-12-10
aliases: []
tags: [argo-cd, applicationset, generators, multi-cluster, hub-and-spoke, templating]
confidence: medium
---

# An ApplicationSet turns fleet membership into generator data, and the generated Applications are ordinary Applications

## Observation

The ApplicationSet controller does not deploy anything itself. A generator produces parameters, the template is rendered once per parameter set, and each result becomes an Argo CD `Application` in the Argo CD namespace. The Argo CD controller then handles those Applications as it handles any other. The docs say: "Finally, the Argo CD controller is notified of these `Application` resources and is responsible for handling them." [[sources/argo-cd-applicationset-generators]]

The consequence for a fleet is that the question "which clusters get this app" moves out of the manifest and into the generator's data source. The page names several places that data can live: a literal list in the ApplicationSet (List), the clusters registered in Argo CD, with additions and removals picked up automatically (Cluster), files or directories in a Git repository (Git), an OCI artifact (OCI), organization repositories or open pull requests on an SCM provider, a custom resource that decides which clusters to use (Cluster Decision Resource), or an HTTP endpoint (Plugin). Matrix and Merge combine generators, so cluster membership from one can be crossed with per-app data from another. The Post Selector filters any of them.

## Why this matters for a hub

Because the output is a set of Application objects in the hub's own namespace, a fleet of N clusters and M apps is N times M Applications on one control plane. The docs describe the benefit (one manifest targets many clusters) and give no figure for how many Applications one controller or one Argo CD instance carries. For that limit see [[entities/argo-cd/argo-cd-scale]] and [[examples/argo-cd-application-controller-shards-clusters-and-tunes-processor-counts]].

Changes follow the same path in both directions. "The ApplicationSet controller will ensure that any changes, updates, or deletions made to `ApplicationSet` resources are automatically applied to the corresponding `Application`(s)." Editing the template edits every generated Application, and removing a cluster from the generator's data removes its Application. Where the removal cascades into the workloads is covered in [[findings/deleting-or-recreating-an-argo-cd-parent-can-cascade-to-everything-it-managed]] and [[examples/argo-cd-issue-20440-an-applicationset-generated-application-was-deleted-with-its-namespaces-and-argo-cd-itself]].

## Parameters fail loudly only if asked

The documented example sets `goTemplate: true` with `goTemplateOptions: ["missingkey=error"]`. The page does not explain the option, but Go templates substitute a placeholder string for a missing key by default, and `missingkey=error` makes the render fail instead. The example is the only place the page shows it, and the page does not say what the older `{{param}}` form does on a missing parameter. That part is not covered by this source.

## Related

[[entities/argo-cd]], [[findings/applicationset-generators-have-documented-limits-matrix-takes-two-children-nesting-is-once-and-pull-request-polling-defaults-to-30-minutes]], [[findings/argo-cd-reaches-into-registered-clusters-from-a-hub-and-the-argocd-agent-pull-model-is-a-labs-project-of-unverified-maturity]], [[comparisons/argo-cd-applicationset-generators-versus-flux-multi-cluster-patterns]]
