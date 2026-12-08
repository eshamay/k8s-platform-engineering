---
title: "Config Connector: Landscape, pitfalls and adoption"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/config-connector]]"
sources:
  - id: medium-config-connector-pitfalls
    hash: c5b9825d753a
    ingested: 2026-11-26
  - id: research-landscape
    hash: d28204a90545
    ingested: 2026-11-25
  - id: research-gap-g1-named-adopters
    hash: 9f6a50098233
    ingested: 2026-11-26
  - id: research-gap-g1-other-tool-pitfalls
    hash: a942f0ae1b1b
    ingested: 2026-11-26
---

# Config Connector: Landscape, pitfalls and adoption

## Landscape view: identity and ordering

The overview says Config Connector "reconciles the configured state against Google Cloud APIs asynchronously" and acts with its own IAM service account, which centralizes authorization, see [findings/controllers-that-act-with-their-own-cloud-identity-give-whoever-can-create-a-resource-that-identity-s-rights](../../findings/controllers-that-act-with-their-own-cloud-identity-give-whoever-can-create-a-resource-that-identity-s-rights.md). A single practitioner blog reports no Terraform-style dependency ordering and unordered deletion under Argo CD, worked around with sync waves and a finalizer-patching CronJob, see [findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering](../../findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering.md). The dossier did not confirm namespaced versus cluster mode details or deletion policies. See [examples/google-cloud-shops-deliver-config-connector-resources-from-git-while-the-controller-s-own-identity-makes-the-cloud-calls](../../examples/google-cloud-shops-deliver-config-connector-resources-from-git-while-the-controller-s-own-identity-makes-the-cloud-calls.md). [sources/research-landscape](../../sources/research-landscape.md)

## Adopters file

The 2026-11-26 adopters dossier found no adopters file at the root of the GoogleCloudPlatform/k8s-config-connector repository, so no named Config Connector adopter is recorded from the project itself. [sources/research-gap-g1-named-adopters](../../sources/research-gap-g1-named-adopters.md)

## First-party pitfall reports from the other-tool pitfalls dossier

The 2026-11-26 dossier read the Config Connector issue tracker (latest release v1.162.0, 2026-11-23). Issue 16444 says multi-cluster leader election can run a stale deletion against live GCP resources after failover ([findings/config-connector-leader-election-across-clusters-can-run-a-stale-deletion-against-live-google-cloud-resources](../../findings/config-connector-leader-election-across-clusters-can-run-a-stale-deletion-against-live-google-cloud-resources.md)). Issue 15930 says Direct-controller resources stick in Terminating when a parent is deleted first, and `deletion-policy: abandon` does not release them ([findings/config-connector-direct-controller-resources-stick-in-terminating-when-a-parent-is-deleted-first-and-abandon-does-not-release-them](../../findings/config-connector-direct-controller-resources-stick-in-terminating-when-a-parent-is-deleted-first-and-abandon-does-not-release-them.md)). The claim in issue 13335 that abandon leaves `managed-by-cnrm` and lease labels is SECONDARY-ONLY and unreproduced. Issue 12944 says a StorageBucket `spec.location` edit reported UpToDate while the bucket stayed put ([findings/a-config-connector-storagebucket-location-edit-reported-uptodate-while-the-bucket-did-not-move](../../findings/a-config-connector-storagebucket-location-edit-reported-uptodate-while-the-bucket-did-not-move.md)). All were open reporter claims, not postmortems. The abandon guidance above therefore has a reported exception. [sources/research-gap-g1-other-tool-pitfalls](../../sources/research-gap-g1-other-tool-pitfalls.md)

## The Medium practitioner post, read in full (secondary)

A Medium post by Michał Marszałek (2023-12-20) describes Config Connector as 100% Kubernetes-native and Google-only, praises deploying buckets, BigQuery datasets and tables, and Pub/Sub resources alongside an application, and names dependency order as the main pain point. It reports that a BigQuery table cannot be created until its dataset exists, which the author fixes with Argo CD sync waves, and that deleting the dataset first leaves the table in `DeleteFailed`, which his CronJob clears by removing the table's finalizers. The claims are one practitioner's, consistent with the first-party reporter claim in issue 534 and with the design document recorded above, and not confirmed independently. See [examples/a-practitioner-ran-a-cronjob-that-removed-finalizers-from-config-connector-bigquery-tables-whose-dataset-was-deleted-first](../../examples/a-practitioner-ran-a-cronjob-that-removed-finalizers-from-config-connector-bigquery-tables-whose-dataset-was-deleted-first.md) and [findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering](../../findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering.md). [sources/medium-config-connector-pitfalls](../../sources/medium-config-connector-pitfalls.md)
