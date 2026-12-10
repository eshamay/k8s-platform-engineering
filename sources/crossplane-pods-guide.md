---
title: "Crossplane docs: Crossplane Pods guide (crossplane/docs master)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: crossplane-pods-guide
    hash: acc73d5ef3c1
    ingested: 2026-12-10
aliases: []
tags: [crossplane, pods, rbac-manager, poll-interval, sync-interval, leader-election, real-time-compositions, crossplane-docs]
---

# Crossplane docs: Crossplane Pods guide (crossplane/docs master)

> [!NOTE]
> **Raw file:** `raw/crossplane-pods-guide` (sha256 prefix acc73d5ef3c1)<br>
> **URL:** https://docs.crossplane.io/latest/guides/crossplane-pods/<br>
> **Repo source:** `content/master/guides/pods.md` in crossplane/docs at commit f980fe4ab435, read through the GitHub contents API because the rendered page scraped empty<br>
> **Kind:** First-party reference documentation for the Crossplane project, in Hugo markdown with shortcodes left in the saved text<br>
> **Ingested:** 2026-12-10, closing the "Needs manual fetch" entry for this page in [[findings/mechanics-and-accuracy-pass-gap-dispositions]]

## Summary

The guide describes the two pods of a base Crossplane install, `crossplane` and `crossplane-rbac-manager`, both in the `crossplane-system` namespace. For the `crossplane` pod it covers the init container (core CRDs, webhooks, supplied packages), the core container (reconcile loop, watch versus poll, sync interval, reconcile rate, real-time compositions), then the RBAC manager (what it creates, the four ClusterRoles), leader election, and how to change pod settings through Helm values or by editing the Deployment.

The wiki had read this page earlier only through a dossier that used the v2.5 copy of the same file ([[sources/research-gap-b1-recheck-kro-crossplane]]). This ingest reads the master copy in full. Its text matches what the dossiers recorded about polling and the one-hour sync, and it adds material the wiki lacked: the watch-versus-poll split, real-time compositions, the RBAC manager and its ClusterRoles, and the leader-election warning.

## Key claims

- "The base Crossplane installation consists of two pods, the `crossplane` pod and the `crossplane-rbac-manager` pod. Both pods install in the `crossplane-system` namespace by default."
- Init container: "installs the core Crossplane Custom Resource Definitions (`CRDs`), configures Crossplane webhooks and installs any supplied Providers or Configurations." The core CRDs it installs include CompositeResourceDefinitions, Compositions, Configurations and Providers, Locks "to manage package dependencies", and DeploymentRuntimeConfigs "to apply settings to installed Providers and Functions".
- Core container: "enforces the desired state of Crossplane resources, manages leader elections and process webhooks." A note adds: "The Crossplane pod only reconciles core Crossplane components, including composite resources. Providers are responsible for reconciling their managed resources."
- Watch versus poll: Crossplane monitors resources "through a Kubernetes watch or through periodic polling. Some resources may be both watched and polled." Watched objects "include Providers, managed resources and CompositeResourceDefinitions."
- Polling: "For objects that Kubernetes can't provide a watch for, Crossplane periodically poll the resource... The default polling rate is one minute. Change the polling rate with the `--poll-interval` pod argument." A smaller value increases load on the pod and "more frequent provider API calls"; a larger value increases "the maximum time until Crossplane discovers changes in the cloud provider".
- "Managed resources use polling." The note: "Managed resources watch for Kubernetes events like deletion or changes to their `spec`. Managed resources rely on polling to detect changes in the external system."
- Per-resource controls: the `crossplane.io/poll-interval` annotation overrides the poll interval for one resource, and the `crossplane.io/reconcile-requested-at` annotation triggers an immediate reconcile.
- Sync interval: "Crossplane double-checks all resources to confirm they're in the desired state. Crossplane does this every one hour by default. Use the `--sync-interval` Crossplane pod argument to change this interval."
- Reconcile rate: "The `--max-reconcile-rate` rate defines the rate, in times per second, Crossplane reconciles resources." A lower value reduces CPU use but lengthens "the amount of time until changed resources are fully synced"; a higher value does the opposite. "Most Providers use their own `--max-reconcile-rate`... Applying the `--max-reconcile-rate` to Crossplane only controls the rate for core Crossplane resources."
- "The `--max-reconcile-rate` setting configures the number of times per second Crossplane or a provider attempts to correct a resource. The default value is 10 times per second." Elsewhere the same section says the flag's "second value" is "the number of resources that Crossplane can reconcile at once".
- Real-time compositions: "With real time compositions enabled Crossplane watches every composed resource with a Kubernetes watch" and receives events when a composed resource changes, for example when a provider sets `Ready` to true. "Real time compositions are a beta feature. Crossplane enables beta features by default." Yet the page also says to enable it with the `--enable-realtime-compositions` argument. "With real time compositions enabled, Crossplane doesn't use the `--poll-interval` settings."
- RBAC manager: it "automates required Kubernetes RBAC permissions for Crossplane and Crossplane Providers." It is installed and enabled by default, and disabling it "requires manual Kubernetes permissions definitions". Disable it after install by deleting the `crossplane-rbac-manager` deployment, or before install by setting `rbacManager.deploy` to `false` in Helm values.
- RBAC manager init container: the manager "requires the `CompositeResourceDefinition` and `ProviderRevision` resources to be available before starting", and its init container waits for them.
- RBAC manager container tasks: creating and binding RBAC roles to Provider ServiceAccounts, allowing the `crossplane` ServiceAccount to create managed resources, and creating ClusterRoles to access Crossplane resources in all namespaces.
- Three of the four ClusterRoles are described. `crossplane-admin`: "full access to all Crossplane types", "full access to all secrets and namespaces (even those unrelated to Crossplane)", read-only access to cluster RBAC roles, CRDs and events, and "ability to bind RBAC roles to other entities". `crossplane-edit`: full access to all Crossplane types, "full access to all secrets (even those unrelated to Crossplane)", read-only namespaces and events. `crossplane-view`: read-only access to all Crossplane types, plus read-only namespaces and events. The page says "four" roles but documents three.
- Leader election: "By default only a single Crossplane pod runs in a cluster." With more than one pod, a leader election keeps one in control and "Other Crossplane pods standby until the leader fails." Both the Crossplane pod and the RBAC manager pod support it, enabled with `--leader-election`. "Running multiple Crossplane pods without leader election is unsupported." Redundant pods "aren't required in most deployments", since Kubernetes restarts failed pods.
- Changing settings: edit the Helm `values.yml` before install or the `Deployment` after. "Updating the Crossplane deployment restarts the Crossplane pod." The core pod also reads environment variables at startup.

## Entities and concepts

- Entities: [[entities/crossplane]], [[entities/helm]].
- Concepts: [[concepts/managed-resource]], [[concepts/composite-resource]], [[concepts/reconciliation-loop]], [[concepts/provider]].

## Limits

The saved text is the master branch of the docs repository, so it tracks unreleased wording. It is a guide, not source code: where it names a default or a flag meaning, the v2.5.0 source read in [[sources/research-gap-b1-recheck-kro-crossplane]] is the check. It says "four" ClusterRoles but lists three, so the fourth is unknown from this source. The page gives no numbers for CPU or memory, no benchmark, and no guidance on what poll interval suits a given quota. Its Hugo shortcodes (hints, hover labels) are left in the saved text and carry no extra claims.

## Pages touched

[[entities/crossplane/crossplane-reconciliation]], [[entities/crossplane/crossplane-packages-and-scale]], [[comparisons/reconcile-cadence-and-off-switches-across-tools]], [[findings/crossplane-poll-interval-defaults-differ-by-layer-with-one-minute-in-core-and-runtime-and-ten-minutes-in-upjet-providers]], [[findings/the-crossplane-v2-5-docs-describe-max-reconcile-rate-as-a-rate-but-source-treats-it-as-a-worker-pool-size-alias]], [[decisions/single-replica-versus-leader-election]], [[findings/duplicate-work-from-replicas-without-leader-election]], [[concepts/managed-resource]], and the new [[findings/crossplane-watches-managed-resources-for-spec-changes-and-deletion-but-polls-them-to-see-external-drift]], [[findings/crossplane-real-time-compositions-watch-every-composed-resource-and-switch-off-poll-interval-for-composites]], and [[findings/the-crossplane-admin-and-edit-clusterroles-grant-full-access-to-every-secret-in-the-cluster]].
