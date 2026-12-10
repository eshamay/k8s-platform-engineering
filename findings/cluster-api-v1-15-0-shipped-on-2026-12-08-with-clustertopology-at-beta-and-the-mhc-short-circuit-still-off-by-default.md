---
title: Cluster API v1.15.0 shipped on 2026-12-08 with ClusterTopology at Beta and the MachineHealthCheck short-circuit still off by default
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: cluster-api-v1-15-0-release
    hash: 864fd109904e
    ingested: 2026-12-10
  - id: research-gap-b1-recheck-capi-argocd
    hash: 8ddfe827b22b
    ingested: 2026-12-10
aliases: [cluster api v1.15.0 final released, cluster api v1.15.0 shipped]
tags: [cluster-api, release, clusterclass, machinehealthcheck, feature-gates, verified]
confidence: high
---

# Cluster API v1.15.0 shipped on 2026-12-08 with ClusterTopology at Beta and the MachineHealthCheck short-circuit still off by default

## Observation

Cluster API v1.15.0 was published on 2026-12-08T15:53:01Z and is not a prerelease. The release notes list "ClusterTopology to beta and enabled per default (#14398)" and "MHC now supports CEL-based health check rules, thus allowing CAPI users to express more sophisticated health checking rules (#14297)", plus a bug fix titled "MachineHealthCheck: Fix MHC expression (#14450)". [[sources/cluster-api-v1-15-0-release]] URL: https://github.com/kubernetes-sigs/cluster-api/releases/tag/v1.15.0

The tag confirms what the earlier release candidate reads showed. `pkg/features/features.go` registers `ClusterTopology` as Beta and on by default, and the same file registers `ClusterClassInlineTemplates` and `ClusterTopologyWorkerVersionPinning` as Alpha and off by default. The v1beta2 MachineHealthCheck type at the tag keeps `remediation.triggerIf.unhealthyLessThanOrEqualTo` and `unhealthyInRange`, with `unhealthyInRange` taking precedence, and keeps `checks.unhealthyExpressions` with at most 10 items. The release notes mention neither `maxUnhealthy` nor `unhealthyRange`, and the user guide at the tag still says the default for `unhealthyLessThanOrEqualTo` is 100 percent, so the short-circuit is disabled by default. [[sources/cluster-api-v1-15-0-release]] URL: https://github.com/kubernetes-sigs/cluster-api/blob/v1.15.0/api/core/v1beta2/machinehealthcheck_types.go

## Why it matters

Statements about Cluster API v1.15 no longer need to be read as release candidate claims. `ClusterTopology` is Beta, so ClusterClass is on by default but is not GA, and no gate at the tag is GA for it. The MachineHealthCheck guidance stands: a check without a configured threshold remediates every unhealthy machine whatever the state of the cluster.

## Mitigations

Name the release with any maturity claim, since the v1.14 docs still label ClusterClass alpha. Set `unhealthyLessThanOrEqualTo` or `unhealthyInRange` on each MachineHealthCheck, and set `maxRetry` on KubeadmControlPlane remediation. The same release adds a KubeadmControlPlane rule that machines unhealthy since before `MinHealthyPeriod` expires are not remediated, and resets the retry counter when the KCP spec changes. The release notes also say v1beta1 is on track to be unserved in v1.16. This page replaces [[findings/cluster-api-v1-15-0-final-was-not-released-on-2026-11-26-so-every-v1-15-statement-is-a-release-candidate-claim]]. The release candidate and `main` reads that preceded it are in [[sources/research-gap-b1-recheck-capi-argocd]]. See [[examples/cluster-api-v1beta2-machine-health-check-short-circuits-remediation-and-hands-off-to-external-controllers]], [[findings/the-cluster-api-machine-health-check-short-circuit-is-off-by-default-so-remediation-is-unbounded-until-a-threshold-is-set]], [[findings/cluster-api-clusterclass-maturity-labels-disagree-across-doc-versions-and-the-original-proposal-still-says-provisional]], [[examples/cluster-api-v1-15-0-rc-0-promotes-clustertopology-to-beta-and-adds-cel-health-check-rules]], and [[entities/cluster-api]].
