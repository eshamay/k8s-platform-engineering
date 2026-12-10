---
title: "Config Connector has no Terraform-style dependency graph, and a practitioner reports that Argo CD deletes children without ordering"
type: finding
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: medium-config-connector-pitfalls
    hash: c5b9825d753a
    ingested: 2026-11-26
  - id: research-landscape
    hash: d28204a90545
    ingested: 2026-11-25
  - id: research-gap-o4-config-connector-ack
    hash: c0d708f1d445
    ingested: 2026-11-26
aliases: ["Config Connector has no Terraform-style dependency graph, and Argo CD deletes children without ordering"]
tags: [pitfall, config-connector, argo-cd, ordering, practitioner-report]
---

# Config Connector has no Terraform-style dependency graph, and a practitioner reports that Argo CD deletes children without ordering

## Observation

A single practitioner reports that Config Connector does not order resource creation by dependency the way Terraform's graph does. The same author reports that under Argo CD, deletion has no ordering either, so children can end in a DeleteFailed state after the parent is removed. The author's workaround is Argo CD sync waves for creation plus a CronJob that patches finalizers on orphaned objects (https://medium.com/@michamarszaek/navigating-config-connector-challenges-a-guide-to-overcoming-pitfalls-a63777ae7ed1). [[sources/research-landscape]]

## Evidence strength

The Config Connector half is corroborated by more than the post. A Google design document confirms the mechanism that blocks a child when its parent is deleted first, and no read documentation describes ordered teardown. Open issues 534 and 2894 repeat the ordering claim as reporter reports. The pattern is consistent with [[findings/ordering-and-dependency-failures]].

The Argo CD half rests on the practitioner alone. Argo CD documents that pruning runs in reverse wave order, see [[entities/argo-cd]] and [[examples/argo-cd-sync-waves-order-crds-operators-and-workloads]], so for pruned resources the documented behavior is an order and not the absence of one. No read source says whether deleting an Application with the resources finalizer, which cascades the delete to its children, honors sync waves, so the practitioner's claim is neither confirmed nor contradicted for cascade deletion. The author cites Argo CD issue 14505 for the lack of deletion ordering, and that issue was not read.

The post is a single-author secondary account and has not been checked against Config Connector documentation. The landscape dossier says Crossplane Compositions and Kratix workflows centralize ordering in one abstraction without describing their failure behavior, and that Flux uses `dependsOn` between Kustomizations, which is general knowledge and not from a fetched source.

## Why it matters

Per-resource provisioning controllers push ordering onto the delivery tool, and delivery tools order creation better than deletion. The finalizer cleanup in the workaround ties to [[concepts/finalizers]], and the sync-wave part to [[examples/argo-cd-sync-waves-order-crds-operators-and-workloads]]. See also [[findings/background-deletion-gives-no-teardown-ordering-between-dependents]].

## Related

[[entities/config-connector]], [[entities/argo-cd]], [[concepts/tooling-landscape]]

## Corroboration for the Config Connector half

A Google design document confirms the mechanism that blocks a child when its parent is deleted first, and no read documentation describes ordered teardown, see [[findings/a-config-connector-design-document-says-a-child-whose-parent-was-deleted-first-sticks-on-dependencynotfound-and-no-read-documentation-describes-ordered-teardown]]. Open issues 534 and 2894 repeat the ordering claim as reporter reports. The Argo CD half is not confirmed by these sources. [[sources/research-gap-o4-config-connector-ack]]

## What the post adds

The Medium post by Michał Marszałek, dated 2023-12-20, adds three details to the Observation. The author says Config Connector resolves a reference such as `datasetRef` by the dataset's manifest name, so a table cannot be created until its dataset exists, and he fixes creation with Argo CD sync waves, the dataset at `-1` and the table at `0`. He cites Config Connector issue 384 for the creation-order complaint and Argo CD issue 14505 for the lack of deletion ordering, and neither issue was read, so both statements stay with him. His CronJob runs every five minutes, finds tables in `DeleteFailed`, and removes their finalizers when the dataset object is gone, see [[examples/a-practitioner-ran-a-cronjob-that-removed-finalizers-from-config-connector-bigquery-tables-whose-dataset-was-deleted-first]]. The evidence is one practitioner and secondary. [[sources/medium-config-connector-pitfalls]]
