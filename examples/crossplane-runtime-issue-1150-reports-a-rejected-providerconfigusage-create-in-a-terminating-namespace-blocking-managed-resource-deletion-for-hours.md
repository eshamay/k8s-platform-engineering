---
title: "crossplane-runtime issue 1150 reports a rejected ProviderConfigUsage create in a terminating namespace blocking managed resource deletion for hours"
type: example
status: active
created: 2026-11-26
updated: 2026-12-10
sources:
  - id: research-gap-m2-ownership-gc
    hash: 62aafaded9c0
    ingested: 2026-11-26
  - id: crossplane-runtime-issue-1150
    hash: 7b3ad0642913
    ingested: 2026-12-10
aliases: []
tags: [crossplane, namespace-deletion, providerconfigusage, finalizers, issue]
---

# crossplane-runtime issue 1150 reports a rejected ProviderConfigUsage create in a terminating namespace blocking managed resource deletion for hours

## Scenario

Issue [crossplane/crossplane-runtime#1150](https://github.com/crossplane/crossplane-runtime/issues/1150) is open. Its reporter ran Crossplane v2.3.3 with upjet-based Azure providers on AKS and deleted a namespace that held namespaced managed resources. The namespace stayed `Terminating` for hours. In that time the providers received 825 rejected creates of `ProviderConfigUsage` objects, each a 403 with reason `NamespaceTerminating`, and the namespace controller kept sweeping the namespace's content at about 31.6 deletes per second. RBAC allowed every request, so the cause was namespace lifecycle and not permissions. [[sources/crossplane-runtime-issue-1150]]

The reporter traces it in six steps. The managed reconciler calls `Connect()` before its `WasDeleted` branch, even when the resource already has a deletion timestamp. An upjet provider's `Connect()` begins by tracking provider config usage, which gets and then creates or updates the resource's `ProviderConfigUsage`. The tracker swallows only an internal "not allowed" error and not a real API 403. If the namespace controller's sweep already removed the usage object, the create leg is refused in a terminating namespace, and the error leaves `Connect()`. The reconciler returns early and requeues before it reaches `Delete()` or finalizer removal, so the managed resource keeps its finalizer and the namespace cannot drain. The sweep then runs again and can remove a freshly recreated usage object before the next reconcile. The loop ends only when a create lands between sweeps, so the reporter calls it a race and could not give an upper bound. [[sources/crossplane-runtime-issue-1150]]

## What the thread adds

The reporter asks for either a `WasDeleted()` check before `Connect()` or for the `NamespaceTerminating` 403 to be ignored when the resource is itself being deleted, because the usage object only protects the `ProviderConfig` and that protection is moot once the consumer is going away too. A commenter proposes a patch for the second option. It ignores the error only when the managed resource has a deletion timestamp, and it matches the namespace-terminating status cause and not any 403, so a real RBAC denial still shows. [[sources/crossplane-runtime-issue-1150]]

The same loop was reported on other provider families. A commenter saw 11 namespaces stuck at once with the upstream AWS provider, and another hit the same "namespace is being terminated" tracking error in provider-kubernetes on every end-to-end teardown, with one namespace stuck 18 hours until the finalizers were stripped by hand. The reporter also notes the traffic is hard to find: spread over about 400 resource types, it was about 9.5% of the cluster's audit volume that day and shows up only when grouped by the namespace controller's service account, not by resource type. [[sources/crossplane-runtime-issue-1150]]

## Relation to pull request 1113

A commenter argues that crossplane-runtime pull request 1113, which adds a finalizer to the `ProviderConfigUsage`, removes the usual trigger. With the finalizer, the sweep only sets a deletion timestamp, the tracker's get still finds the object, and it takes the update leg, which a terminating namespace allows. The case 1113 does not remove is a usage object that never existed before the namespace began terminating, where the create leg is still refused. The tracker's error handling is also unchanged by 1113. [[sources/crossplane-runtime-issue-1150]] See [[findings/crossplane-protects-providerconfigs-while-managed-resources-terminate-but-the-credentials-secret-behind-them-is-still-unprotected]].

A read-only lookup of the runtime repository shows that 1113 merged on 2026-09-08 and that the `v2.5.0` tag contains its merge commit, while `v2.4.4` does not descend from it. Whether a given provider release vendors a runtime with 1113 was not checked, and a commenter said provider-kubernetes v1.3.1 predated it. Whether 1113 closes the issue in practice is not established: the issue is still open, no maintainer has commented, and the commenter's claim about the remaining create-leg case was not tested. [[sources/crossplane-runtime-issue-1150]]

## Evidence strength

This is SECONDARY-ONLY. The thread is a user report with a self-traced root cause, so the code path described has not been checked against the source here. The measurements (825 refusals, 31.6 per second, 9.5% of audit volume) are one cluster's numbers from the reporter. [[sources/crossplane-runtime-issue-1150]]

## Where it sits

It is the second documented failure mode of namespace deletion with the provider running, beside the credentials Secret race in [[examples/crossplane-issue-7801-asks-how-to-protect-provider-credentials-during-namespace-deletion-and-is-open-with-no-maintainer-reply]]. The two differ in cause: in 7801 the Secret disappears before managed resources finish, and in 1150 a usage object cannot be recreated. Both end with managed resources holding a finalizer in a namespace that cannot drain, the shape described in [[examples/stuck-terminating-namespace-fixed-through-the-finalize-subresource]]. The thread's remedy for a stuck namespace is the same manual one, stripping finalizers, which orphans anything not yet deleted in the cloud; see [[decisions/remove-a-stuck-finalizer-by-force-or-repair-the-owning-controller]]. The case with the provider absent is not documented in this thread. See [[findings/a-credentials-secret-without-a-finalizer-can-vanish-before-managed-resources-finish-cleanup]]. [[sources/crossplane-runtime-issue-1150]]

## Related

[[entities/crossplane]], [[concepts/finalizers]], [[concepts/managed-resource]], [[entities/upjet]]
