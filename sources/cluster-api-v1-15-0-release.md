---
title: "Source: Cluster API v1.15.0 release notes (final release, 2026-12-08)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: cluster-api-v1-15-0-release
    hash: 864fd109904e
    ingested: 2026-12-10
aliases: [cluster-api-v1-15-0-release, cluster api v1.15.0 release notes]
tags: [cluster-api, release, clusterclass, machinehealthcheck, feature-gates]
confidence: high
---

> [!NOTE]
> Raw file: `raw/cluster-api-v1-15-0-release`, the GitHub release body for tag v1.15.0, fetched 2026-12-10 with `gh api`. The release was published 2026-12-08T15:53:01Z and is not a prerelease.<br>
> Status of the document: maintainer release notes, the final release that follows v1.15.0-rc.0.<br>
> Added lookups outside the raw file, read-only `gh api` on 2026-12-10, all at tag v1.15.0 of kubernetes-sigs/cluster-api: `api/core/v1beta2/machinehealthcheck_types.go`, `docs/book/src/user/guide/lifecycle/healthchecking.md`, and `pkg/features/features.go`. The base URL is https://github.com/kubernetes-sigs/cluster-api/blob/v1.15.0/ followed by the path.

## Citation

Cluster API v1.15.0 release notes, kubernetes-sigs/cluster-api, published 2026-12-08. https://github.com/kubernetes-sigs/cluster-api/releases/tag/v1.15.0

## Summary

v1.15.0 is the final release of the v1.15 line. It supports management clusters on Kubernetes v1.34 to v1.37 and workload clusters on v1.32 to v1.37. The highlights graduate the `PriorityQueue` and `ReconcilerRateLimiting` gates to GA, and promote `ClusterTopology` and `MachineTaintPropagation` to Beta and on by default. The release notes list in-place update extension improvements, support for ClusterClass without template objects, and CEL-based MachineHealthCheck rules. KubeadmControlPlane remediation also changes: it does not remediate machines that have been unhealthy since before `MinHealthyPeriod` expires, and the retry counter resets when the KCP spec changes or an in-place update starts.

The notes report two breaking changes, the removal of the CAPD Docker resources and the controller-runtime v0.25 bump, and they warn that the v1beta1 API and the v1beta1 contract are on track to be dropped in v1.16.

The notes do not mention `maxUnhealthy`, `unhealthyRange`, `unhealthyLessThanOrEqualTo` or any change to the remediation short-circuit default.

## Checks at the tag

The read-only lookups confirm the following for the wiki's existing statements.

- The v1beta2 `MachineHealthCheckRemediationTriggerIf` type at the tag has `unhealthyLessThanOrEqualTo` and `unhealthyInRange`, and the field comment says `unhealthyInRange` takes precedence. The `MachineHealthCheckChecks` type has `unhealthyExpressions` with a limit of 10 items. The spec comment on `remediation` says that if `remediation` or `remediation.triggerIf` is not set, remediation is always triggered.
- The user guide at the tag says the default for `unhealthyLessThanOrEqualTo` is 100 percent and that the short-circuit is disabled by default. It also says that when the percentage is not a whole number, the allowed number is rounded down, and that KubeadmControlPlane remediation with `maxRetry` unset is retried forever.
- `pkg/features/features.go` at the tag registers `ClusterTopology` as `{Default: true, PreRelease: featuregate.Beta}` with the comments "alpha: v0.4" and "beta: v1.15". `ClusterClassInlineTemplates` and `ClusterTopologyWorkerVersionPinning` are Alpha and off by default. `MachineTaintPropagation` is Beta and on by default. No gate for ClusterClass is GA.

## Key claims

- Release status: "published_at: 2026-12-08T15:53:01Z" and "prerelease: false" — header block
- "Management Cluster: v1.34.x -> v1.37.x" — §Kubernetes version support
- "PriorityQueue and ReconcilerRateLimiting feature gates to GA (#14079)" — §Highlights, Graduations
- "ClusterTopology to beta and enabled per default (#14398)" — §Highlights, Graduations
- "MachineTaintPropagation feature gate to beta and enabled per default (#14395)" — §Highlights, Graduations
- "MHC now supports CEL-based health check rules, thus allowing CAPI users to express more sophisticated health checking rules (#14297)" — §Highlights, MachineHealthCheck improvements
- "MachineHealthCheck: Fix MHC expression (#14450)" — §Bug Fixes
- "ClusterClass: ClusterClass without template objects (#14092)" — §New Features
- "ClusterClass: Promote ClusterTopology to beta and enabled per default (#14398)" — §New Features
- "KCP should not remediate machines unhealthy since before MinHealthyPeriod expires (#14331)" — §Highlights, KCP remediation improvements
- "CAPD: Remove Docker resources (#14000)" — §Breaking Changes
- "The v1beta1 API version in core Cluster API, CABPK and KCP is on track to be unserved in CAPI v1.16." — §Deprecation Warning
- Outside the raw file: `api/core/v1beta2/machinehealthcheck_types.go` at v1.15.0 defines `remediation.triggerIf.unhealthyLessThanOrEqualTo` and `unhealthyInRange` (types file, `MachineHealthCheckRemediationTriggerIf`), and `maxUnhealthy` appears there only in a status comment.
- Outside the raw file: `docs/book/src/user/guide/lifecycle/healthchecking.md` at v1.15.0 says the default for `unhealthyLessThanOrEqualTo` is 100 percent and the short-circuiting mechanism is disabled by default (§Remediation Short-Circuiting).
- Outside the raw file: `pkg/features/features.go` at v1.15.0 lists `ClusterTopology` as `Default: true, PreRelease: featuregate.Beta` (`defaultClusterAPIFeatureGates` map).
