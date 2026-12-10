---
title: An ApplicationSet List generator fans one guestbook template out to three clusters
type: example
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-applicationset-generators
    hash: 57d011ce3892
    ingested: 2026-12-10
aliases: []
tags: [argo-cd, applicationset, list-generator, multi-cluster, templating]
confidence: high
---

# An ApplicationSet List generator fans one guestbook template out to three clusters

## Scenario

The ApplicationSet introduction uses one manifest named `guestbook` to deploy an app to three clusters: `engineering-dev`, `engineering-prod` and `finance-preprod`. The manifests come from one Git repository, with a directory per cluster. [[sources/argo-cd-applicationset-generators]]

## How it works

The `generators` field holds a List generator with three elements, each carrying a `cluster` name and a `url`. The `template` names each Application `{{.cluster}}-guestbook`, points `source.path` at `guestbook/{{.cluster}}`, and sets `destination.server` to `{{.url}}`. The spec turns on `goTemplate` and `missingkey=error`.

The controller renders the template three times and creates three Applications, for example `engineering-dev-guestbook` with the destination `https://1.2.3.4`. The rendered Application is plain: a `source` with `repoURL`, `targetRevision` and `path`, and a `destination` with `server` and `namespace`. Argo CD then syncs each one. Adding a fourth list entry creates a fourth Application, and an edit to the template changes all of them.

## What to take from it

The example is the smallest form of the hub-and-spoke pattern: one Argo CD instance, one template, one Application per target cluster, and the cluster address kept as data in the ApplicationSet. Replacing the List generator with the Cluster generator would take the same list from the clusters already registered in Argo CD. The page describes the swap in general terms and does not show it as a worked example. The cluster URLs are documentation placeholder addresses, and the page says nothing about credentials or how the clusters were registered, which is the push-from-a-hub part covered in [[findings/argo-cd-reaches-into-registered-clusters-from-a-hub-and-the-argocd-agent-pull-model-is-a-labs-project-of-unverified-maturity]].

## Related

[[findings/an-applicationset-turns-fleet-membership-into-generator-data-and-the-generated-applications-are-ordinary-applications]], [[entities/argo-cd]], [[comparisons/argo-cd-applicationset-generators-versus-flux-multi-cluster-patterns]]
