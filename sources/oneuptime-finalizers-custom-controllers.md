---
title: "OneUptime blog: How to Use Finalizers in Custom Controllers for Cleanup Logic (Nawaz Dhandala, 2026)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: oneuptime-finalizers-custom-controllers
    hash: 63595790863c
    ingested: 2026-12-10
aliases: []
tags: [finalizers, controller-runtime, cleanup, idempotency, vendor-blog, secondary-source, targeted-pass]
---

# OneUptime blog: How to Use Finalizers in Custom Controllers for Cleanup Logic (Nawaz Dhandala, 2026)

> [!NOTE]
> **Raw file:** `raw/oneuptime-finalizers-custom-controllers` (sha256 prefix 63595790863c)<br>
> **URL:** https://oneuptime.com/blog/post/2026-02-09-finalizers-custom-controllers-cleanup/view<br>
> **Author and date:** Nawaz Dhandala (OneUptime), published 2026-02-09, shown as updated 2026-06-04<br>
> **Kind:** Vendor how-to blog. It is a secondary source: it cites no Kubernetes documentation and its code is illustrative, so confidence is medium for the general pattern and low for any detail the post does not demonstrate.<br>
> **Located:** Through the oneuptime.com blog sitemap, because web search returned nothing for the "OneUptime controller-author blog" row in [[findings/mechanics-and-accuracy-pass-gap-dispositions]]. It is the post that row was looking for, though the earlier row did not name it, so the match rests on the topic and not on a recorded URL.<br>
> **Ingested:** 2026-12-10

## Summary

The post teaches controller authors how to use a finalizer to run cleanup for custom resources that provision things outside the cluster, such as a storage bucket, a database, or a DNS record. It walks through five Go snippets written against controller-runtime: adding the finalizer, running cleanup on deletion and then removing the finalizer, collecting errors during cleanup, holding several finalizers from different controllers on one object, and deleting owned Deployments and Services by label. It closes with a short best-practice list.

Almost all of it repeats the pattern the wiki already holds from [[sources/research-finalizers]] and [[sources/kubernetes-finalizers-blog]]. The post adds no API rule that the primary sources do not cover. Its value is a second, independent statement of the controller-author practice, and a few places where its own examples are looser than its advice, listed under Limits.

## Key claims

- The post defines a finalizer as a plain string in the resource's metadata list: "A finalizer is just a string in the resource's metadata.finalizers list." When a delete arrives, Kubernetes sets `deletionTimestamp` and keeps the object until every finalizer is gone (Understanding Finalizers).
- Cleanup survives controller downtime: "The resource waits in the deleting state until" the controller returns, so the cleanup is not lost if the controller was down at delete time (Understanding Finalizers).
- Register the finalizer early: "Add finalizers early in the resource lifecycle, ideally during creation or" first reconciliation (Best Practices, and the Adding Finalizers snippet).
- The first example returns early when deletion has started, with the comment "Do not add finalizers after deletion has started" (Adding Finalizers snippet). The post does not say the API server refuses such a write.
- The deletion branch checks that the finalizer is present, runs cleanup, returns the error without removing the finalizer if cleanup fails, and removes the finalizer and updates the object only on success (Implementing Cleanup Logic snippet).
- Cleanup must tolerate re-runs: "Make cleanup idempotent. It might run multiple times if the controller" restarts during cleanup (Best Practices).
- Failure handling: "Handle cleanup failures gracefully." The post's rule is to keep the finalizer until cleanup succeeds, and its failure snippet attempts each external deletion, logs each error, and returns one error so the reconcile is retried (Best Practices; Handling Cleanup Failures snippet).
- Name finalizers under your own domain: "Use descriptive finalizer names with your domain." The stated reason is avoiding conflicts with other controllers (Best Practices).
- Bound external calls: "Set reasonable timeouts for cleanup operations." The snippet wraps cleanup in a two-minute context timeout and returns a timeout error (Timeout for Cleanup snippet; Best Practices).
- Several controllers can each hold their own finalizer on one object (storage, network and database in the example), and each is removed only after its own cleanup (Using Multiple Finalizers snippet).
- The post recommends finalizers for "whenever your custom resources provision external resources" and also shows a finalizer that deletes in-cluster Deployments and Services found by label, instead of owner references (Conclusion; Finalizer for Owned Resources snippet).
- The post warns that finalizer bugs can leave resources stuck in the deleting state forever, and advises testing deletion scenarios (Best Practices).

## Entities and concepts

- Concepts: [[concepts/finalizers]], [[concepts/idempotency]], [[concepts/reconciliation-loop]].
- Entities: [[entities/controller-runtime]].

## Limits

The post is a vendor how-to with no cited Kubernetes documentation, so it corroborates the pattern but cannot settle a disputed detail. Reading its snippets against the advice, four points are the reader's observations and not claims the post makes:

- The multi-finalizer example removes each finalizer from the in-memory object and sends one update at the end. If the network cleanup fails after storage cleanup succeeded, the update never happens and the next reconcile repeats the storage cleanup, so the idempotency advice is what keeps this correct.
- The failure-handling snippet returns an error whose text is only a count of failures, so the reconcile is retried with the framework's default backoff and no cleanup progress is recorded on the object.
- The timeout snippet returns on timeout but leaves the cleanup goroutine running, so a slow external call can still finish after the reconcile has been retried.
- The owned-resources snippet deletes dependents by label inside the finalizer. The wiki's existing guidance is that in-cluster dependents are normally handled by owner references and the garbage collector, and finalizers are for external resources, see [[concepts/finalizers]] and [[concepts/owner-references-and-garbage-collection]]. The post does not discuss this tradeoff.

The post says nothing about RBAC for the finalizers subresource, `blockOwnerDeletion`, conflict retries on the update that adds the finalizer, a not-found external resource, or how platform tools such as Crossplane, ACK, Config Connector and kro name their finalizers.

## Pages touched

[[concepts/finalizers]], [[findings/cleanup-that-always-errors-or-assumes-the-external-resource-exists-strands-the-object]], [[findings/a-finalizer-added-after-the-delete-request-is-too-late-and-new-ones-are-refused]], [[examples/kubebuilder-reconcile-adds-a-finalizer-before-external-work-and-removes-it-after-cleanup]], and [[findings/mechanics-and-accuracy-pass-gap-dispositions]].
