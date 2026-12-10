---
title: "Source: Config Connector docs, Choosing an installation type"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: config-connector-installation-types
    hash: a5e3cf36b072
    ingested: 2026-12-10
aliases: [config-connector-installation-types]
tags: [config-connector, installation, gke-add-on, config-controller, namespaced-mode, identity, upgrades]
confidence: medium
---

> [!NOTE]
> Raw file: `raw/config-connector-installation-types`, the Google Cloud documentation page at https://docs.cloud.google.com/config-connector/docs/concepts/installation-types, fetched 2026-12-10.<br>
> The URL in the earlier todo, `concepts/ways-to-install`, redirects and then returns 404. This page is the one that exists.<br>
> The page is a short decision guide. It does not describe controller pods, namespaces for the controller manager, field managers, or server-side apply.

## Citation

"Choosing an installation type", Config Connector documentation, Google Cloud. https://docs.cloud.google.com/config-connector/docs/concepts/installation-types

## Summary

The page names three ways to install Config Connector and compares them. Manual installation with the Kubernetes operator is the recommended route. It offers namespaced mode, which the page recommends for most use cases, or cluster mode, and the installer chooses the version and when to upgrade. Config Controller is a hosted service that includes Config Connector: Google manages the version and updates it automatically as versions qualify, it bundles Config Sync, and it restricts custom workloads. The GKE Config Connector add-on installs Config Connector at cluster creation, works on GKE Standard only (not Autopilot), is tied to the cluster's GKE minor version, and can lag the latest release by 12 months or more.

On identity, the page tells GKE users to use Workload Identity Federation for GKE, so that a Kubernetes service account impersonates an IAM service account and Config Connector can create only what that IAM account's roles allow. For on-premises or multi-cloud clusters it points to a Cloud Identity account with an IAM service account key imported as a Secret, and warns that keys are a security risk. On tenancy, a manual install chooses between one cluster-wide service account (cluster mode) and one service account per namespace (namespaced mode), with namespaced mode favored for better permission isolation.

What the page leaves out is relevant to the questions that sent us to it. It says nothing about how many controller-manager pods each mode runs or where they live, nothing about how upgrades are applied beyond who controls the timing, and nothing about field managers or server-side apply. Those answers come from the operator source and other pages, see [[findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential]].

Findings from this source: [[findings/config-connector-has-three-installation-types-and-they-differ-in-who-picks-the-version-whether-custom-workloads-can-share-the-cluster-and-which-clusters-qualify]] and [[findings/config-connector-identity-uses-workload-identity-federation-on-gke-and-an-imported-service-account-key-elsewhere]].

## Key claims

- "You can install Config Connector in one of three ways:" — opening paragraph
- "Manually installing with the [Kubernetes operator](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) gives you the most flexibility." — Manual installation bullet
- "Manual installation lets you control the exact version of Config Connector you install and when you upgrade." — Manual installation bullet
- "Config Controller is a hosted service that includes Config Connector." — Config Controller bullet
- "The Config Connector version in Config Controller is managed by Google and automatically updated regularly as versions qualify." — Config Controller bullet
- "The Config Connector add-on is available on only GKE Standard clusters, and not" — GKE add-on bullet, followed by a link labelled Autopilot
- "The add-on is tied to your cluster's GKE minor version and can lag behind the latest Config Connector releases by 12 months or more." — GKE add-on bullet
- "Can run with any custom workload in the same cluster." — table, manual installation advantages
- "Restriction on custom workloads." — table, Config Controller disadvantages
- "Includes [Config Sync](https://docs.cloud.google.com/kubernetes-engine/config-sync/docs/overview.md.txt)." — table, Config Controller advantages
- "Significant lag behind the latest Config Connector version." — table, add-on disadvantages
- "Config Connector uses that Kubernetes ServiceAccount within your cluster to create new resources. Config Connector can only create resources with the roles that you grant the IAM service account." — Authentication
- "Service account keys are a security risk if not managed correctly." — Authentication note
- "When installing Config Connector manually, you can choose between a single, cluster-wide service account (**cluster mode**) or multiple service accounts, one for each namespace (**namespaced mode**)." — Managing resources with service accounts
- "Namespaced mode is the recommended approach for most use cases, as it provides better permission isolation." — Managing resources with service accounts

## Relation to the wiki

The earlier dossier [[sources/research-gap-o4-config-connector-ack]] already cited this page through a summarizing fetch (page dated 2026-11-19 there). This is the first full read. It adds Config Controller, the Autopilot exclusion, the custom workload restriction, and the authentication guidance for non-GKE clusters.
