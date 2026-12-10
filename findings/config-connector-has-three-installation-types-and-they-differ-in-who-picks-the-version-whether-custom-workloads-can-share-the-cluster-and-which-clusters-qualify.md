---
title: "Config Connector has three installation types and they differ in who picks the version, whether custom workloads can share the cluster, and which clusters qualify"
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: config-connector-installation-types
    hash: a5e3cf36b072
    ingested: 2026-12-10
aliases: []
tags: [config-connector, installation, gke-add-on, config-controller, upgrades, version-lag]
confidence: medium
---

# Config Connector has three installation types and they differ in who picks the version, whether custom workloads can share the cluster, and which clusters qualify

## Observation

Google's installation-types page offers manual installation with the operator, Config Controller, and the GKE add-on. [[sources/config-connector-installation-types]]

| Type | Who controls the version | Cluster restrictions | What the page lists against it |
|---|---|---|---|
| Manual, operator | The installer, who also picks when to upgrade | Any cluster; custom workloads may run alongside | Operational cost |
| Config Controller | Google, upgrades automatic as versions qualify | A Google-hosted control plane; custom workloads are restricted | May not be the newest version; restricted workloads |
| GKE add-on | Tied to the cluster's GKE minor version | GKE Standard only, not Autopilot | Significant lag, 12 months or more |

Manual installation is the only type with a choice of namespaced or cluster mode. The page lists no tenancy choice for the other two, so whether they fix one mode is not stated there. Config Controller also includes Config Sync, which makes it a hosted pairing of a delivery agent and a provider controller.

## What it implies for upgrade control

Upgrade control runs from fully yours (manual) to fully Google's (Config Controller) to bound to a different product's release train (add-on). Only the manual type lets a team pin a version in order to match a tested release, and it is the type whose cost the page names as operations work.

## What the page does not say

It does not describe controller-manager topology, such as how many pods run or which namespace holds them in each mode. That detail is partly in [[findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential]], which reads the operator CRD. The 12-month lag figure and Google's discouragement of the add-on for production are in [[findings/the-gke-config-connector-add-on-can-lag-the-latest-release-by-12-months-or-more-and-google-discourages-it-for-production]].

## Related

[[entities/config-connector]], [[comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso]], [[findings/config-connector-identity-uses-workload-identity-federation-on-gke-and-an-imported-service-account-key-elsewhere]]
