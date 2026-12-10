---
title: "Source: crossplane-runtime issue 1150, Connect() before the WasDeleted check (full thread)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: crossplane-runtime-issue-1150
    hash: 7b3ad0642913
    ingested: 2026-12-10
aliases: [crossplane-runtime-issue-1150, crossplane-runtime-1150]
tags: [crossplane, crossplane-runtime, namespace-deletion, providerconfigusage, finalizers, issue, upjet]
confidence: medium
---

> [!NOTE]
> Raw file: `raw/crossplane-runtime-issue-1150`, the issue body, three comments and the timeline cross-references, fetched 2026-12-10 with `gh api`.<br>
> Status of the document: a user bug report with a root-cause trace by the reporter and a patch proposed in a comment by another user. Nothing in it is a maintainer statement. The issue is open and no maintainer comment appears in the thread.<br>
> Added lookups outside the raw file, read-only `gh api` on 2026-12-10: pull request 1113 (https://github.com/crossplane/crossplane-runtime/pull/1113) merge commit 9b2fb6b, merged 2026-09-08T07:46:56Z; the release list of crossplane/crossplane-runtime; and the compare endpoint between that merge commit and the tags. The compare result for `v2.5.0` (published 2026-11-23) is "ahead", so v2.5.0 contains the merge commit. The result for `v2.4.4` is "diverged", so that tag does not descend from it. A search for the string `NamespaceTerminating` in the repository's issues returns only issue 1150. The code lines the reporter cites were not re-read.

## Citation

crossplane/crossplane-runtime issue 1150, "Connect() runs before the WasDeleted check, so a rejected ProviderConfigUsage create can block deletion of a managed resource in a terminating namespace", opened 2026-09-09 by mattlykeaya, open. https://github.com/crossplane/crossplane-runtime/issues/1150

## Summary

The reporter ran Crossplane v2.3.3 with upjet-based Azure providers at v2.7.0 on AKS and saw a namespace stay in `Terminating` for hours. Over that time the Azure providers got 825 HTTP 403 responses with reason `NamespaceTerminating` when they tried to create `providerconfigusages.azure.m.upbound.io` in the namespace, while the Kubernetes namespace controller swept the namespace's content at about 31.6 deletes per second. RBAC allowed every request, so the rejection came from namespace lifecycle and not from permissions.

The root cause is traced in six steps. The managed reconciler calls `Connect()` before its `WasDeleted` branch, even for a resource that already has a deletion timestamp. Upjet providers' `Connect()` first calls the `ProviderConfigUsageTracker.Track()` method, which gets and then creates or updates the resource's `ProviderConfigUsage`. `Track()` swallows only an internal "not allowed" error produced by its own update predicate, not a real API 403. If the usage object was already removed by the namespace controller's `deletecollection` sweep, the create leg gets a 403 that propagates out of `Connect()`. The reconciler then returns early with a requeue, so `Delete()` and finalizer removal never run in that cycle. Because the managed resource keeps its finalizer, the namespace never drains, the sweep runs again, and it can strip a freshly recreated usage object before the next reconcile. The loop ends only when a create lands in a gap between sweeps, so the reporter calls the resolution "a race, not a guarantee" and could not give an upper bound.

The reporter asks for one of two fixes: check `WasDeleted()` before `Connect()` when deletion does not need a fresh usage object, or treat a `NamespaceTerminating` 403 during tracking as ignorable for a resource that is itself being deleted, since the usage object's job of protecting the `ProviderConfig` is moot at that point. They add that the traffic was hard to see because it spread over about 400 resource types, about 543 calls each, roughly 9.5% of the cluster's audit volume that day, and shows up only when grouped by the namespace controller's service account.

The first comment, from a user on AWS, links the issue to older issue 1010 and says 11 namespaces were stuck at once with `provider-upjet-aws` 2.7.x. It argues that pull request 1113 (merged 2026-09-08, adding a finalizer to the usage object) removes step 4 in the common case, because the sweep then only sets a deletion timestamp and `Track()` takes its update leg, which a terminating namespace allows. It says 1113 does not close the case where the usage object never existed before the namespace began terminating, and that `Track()`'s error handling is unchanged. It proposes a two-hunk patch that ignores `NamespaceTerminating` only when the managed resource has a deletion timestamp, and notes that Kubernetes' own controllers use the same status-cause check. The comment says 1113 was on `main` only and in no tag at the time. The second comment, from a user of provider-kubernetes v1.3.1, reports the same error message on every e2e teardown, one namespace stuck 18 hours, unblocked by stripping finalizers.

The timeline lists later cross-references: provider-gitlab issue 429 and pull request 438, Crossplane issue 7801, and provider-opentofu issue 231 and pull request 232 (2026-10-14 and 2026-11-26).

## Key claims

- The reporter's environment: "On a Crossplane v2 cluster (v2.3.3, upjet-based Azure providers v2.7.0) we observed a namespace take **hours** to finish terminating." — §Body, What happened
- "RBAC allowed every one of these — the rejection is namespace lifecycle, not permissions." — §Body, What happened
- "`Reconcile()` calls `r.external.Connect(externalCtx, managed)` unconditionally — **before** the `meta.WasDeleted(managed)` branch that leads to `external.Delete()` and `RemoveFinalizer()`." — §Body, Root cause step 1
- "`Track()`'s only swallowed error class is `IsNotAllowed` (`pkg/resource/resource.go`)" — §Body, Root cause step 3
- "returns early with `Requeue: true` — **before ever reaching the deletion branch**." — §Body, Root cause step 5
- "The loop only breaks when a `Track()` create happens to land in a timing gap between namespace-controller sweeps, so resolution looks like a race, not a guarantee." — §Body, Root cause
- "We could not establish an upper bound on how long this can take, or whether it can wedge indefinitely under sustained contention." — §Body, Root cause
- The two fixes asked for: "the reconciler should check `WasDeleted()` before calling `Connect()` when deletion doesn't require re-establishing a fresh `ProviderConfigUsage`." and "a `NamespaceTerminating` 403 encountered while tracking usage should be treated as ignorable for a resource that is itself already being deleted" — §Body, Expected behavior
- "the aggregate was ~9.5% of total cluster audit volume that day" — §Body, Additional context
- A second report on another provider family: "We hit this independently on AWS — EKS, `provider-upjet-aws` v2.7.x, `*.m.upbound.io` MRs — with 11 namespaces stuck in `Terminating` at once" — §Comment by chlunde, 2026-09-11T10:00:35Z
- On pull request 1113: "So #1113 already removes step 4 of your root cause in the common case." — §Comment by chlunde, 2026-09-11T10:00:35Z
- What 1113 leaves: "if the PCU never existed before the namespace went `Terminating` (resource created and namespace deleted before the first successful `Track`), the create leg is still taken and still 403s." — §Comment by chlunde, 2026-09-11T10:00:35Z
- Release state at the time: "Worth noting #1113 is `main`-only — it is not in any tag yet, including `v2.5.0-rc.0` (cut 2026-08-13, before the merge)." — §Comment by chlunde, 2026-09-11T10:00:35Z
- On why the patch matches the cause only: "Matching on `corev1.NamespaceTerminatingCause` rather than `kerrors.IsForbidden` is deliberate: a genuine RBAC denial should still surface, otherwise this would mask misconfiguration." — §Comment by chlunde, 2026-09-11T10:00:35Z
- Legacy trackers are not affected: "legacy PCUs are cluster-scoped, so namespace termination cannot reach them." — §Comment by chlunde, 2026-09-11T10:00:35Z
- A third report, on provider-kubernetes: "every run of our e2e teardown, one namespace stuck 18h. Stripping the finalizers unblocks it." — §Comment by John2020-cyber, 2026-09-30T16:38:50Z
- "provider-kubernetes `main` already vendors a runtime with #1113 but v1.3.1 predates it, so there's no release with it yet." — §Comment by John2020-cyber, 2026-09-30T16:38:50Z
- Thread state: state open, state_reason null, labels empty, created 2026-09-09T18:59:43Z, three comments (2026-09-11, 2026-09-11, 2026-09-30), none by a maintainer. — raw file header and §Timeline
- Cross-references after the last comment: provider-gitlab issue 429 "bug: namespace deletion hangs and leaks GitLab resources when the namespaced ProviderConfig is deleted with it", provider-gitlab pull request 438, Crossplane issue 7801, provider-opentofu issue 231 "Namespaced ProviderConfigUsage has no finalizer; namespace deletion can hang for namespaced Workspaces" and pull request 232 "Fix/release 1.1 crossplane runtime 1113". — §Timeline
- Added lookup: pull request 1113 merged 2026-09-08T07:46:56Z, merge commit 9b2fb6b1d1ffc4ff8885d9b9230f69e163bbc1d8; the compare endpoint reports `v2.5.0` as "ahead" of that commit. — https://github.com/crossplane/crossplane-runtime/pull/1113 (`gh api` pulls and compare, 2026-12-10)

## Pages this informed

- [[examples/crossplane-runtime-issue-1150-reports-a-rejected-providerconfigusage-create-in-a-terminating-namespace-blocking-managed-resource-deletion-for-hours]] — corrected and completed from the full thread
- [[findings/crossplane-protects-providerconfigs-while-managed-resources-terminate-but-the-credentials-secret-behind-them-is-still-unprotected]] — what 1113 does and does not remove
- [[findings/a-credentials-secret-without-a-finalizer-can-vanish-before-managed-resources-finish-cleanup]] — the provider-running neighbor
- [[entities/crossplane/crossplane-deletion]] — the neighbor-case sentence
- [[findings/mechanics-and-accuracy-pass-gap-dispositions]] — issue 1150 moved from partly read to read
- [[concepts/finalizers]], [[concepts/managed-resource]], [[entities/upjet]]
