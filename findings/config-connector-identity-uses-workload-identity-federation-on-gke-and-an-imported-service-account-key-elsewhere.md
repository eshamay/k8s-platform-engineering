---
title: "Config Connector identity uses Workload Identity Federation on GKE and an imported service account key elsewhere"
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: config-connector-installation-types
    hash: a5e3cf36b072
    ingested: 2026-12-10
aliases: []
tags: [config-connector, identity, workload-identity, service-account-key, namespaced-mode, cluster-mode]
confidence: medium
---

# Config Connector identity uses Workload Identity Federation on GKE and an imported service account key elsewhere

## Observation

Google's installation-types page splits authentication by where the cluster runs. On GKE, it says to use Workload Identity Federation for GKE: a Kubernetes service account impersonates an IAM service account, Config Connector uses that Kubernetes service account to create resources, and it "can only create resources with the roles that you grant the IAM service account". On on-premises or multi-cloud clusters, it says to create an account in Cloud Identity, create a service account key in IAM, and import the key's credentials as a Secret in the cluster. It adds a warning that such keys are a security risk and that an organization may have key creation disabled. [[sources/config-connector-installation-types]]

The same page ties identity to tenancy for manual installs. Cluster mode uses a single cluster-wide service account, and namespaced mode uses one service account per namespace, with namespaced mode favored for permission isolation. Setting up the per-namespace object is in [[findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential]].

## Why it matters

The bound on what Config Connector can do is the role set granted to the IAM account, so the choice between one account and many sets the blast radius of anyone who can create a resource, see [[findings/anyone-who-can-create-a-provider-managed-object-gets-the-controllers-cloud-permissions]]. Off GKE, the credential is a long-lived key stored in the cluster, which puts a secret at rest where GKE needs none. The page does not say how the identity differs for Config Controller or the add-on.

## Related

[[entities/config-connector]], [[decisions/scope-provider-credentials-per-namespace-or-cluster-wide]], [[findings/config-connector-has-three-installation-types-and-they-differ-in-who-picks-the-version-whether-custom-workloads-can-share-the-cluster-and-which-clusters-qualify]]
