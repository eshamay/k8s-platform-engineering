---
title: "kro sets no owner references on instance children and tracks them with labels and an ApplySet inventory"
type: finding
status: active
created: 2026-11-26
updated: 2026-12-10
sources:
  - id: research-gap-m2-ownership-gc
    hash: 62aafaded9c0
    ingested: 2026-11-26
  - id: kro-krep-004
    hash: 52120e2d21a0
    ingested: 2026-12-10
  - id: kro-krep-014
    hash: d4dc964e9c09
    ingested: 2026-12-10
aliases: []
tags: [kro, owner-references, labels, applyset, garbage-collection, deletion]
---

# kro sets no owner references on instance children and tracks them with labels and an ApplySet inventory

## Observation

The kro v0.10.0 instances page says "kro does not set Kubernetes owner references on managed resources by default. This is intentional for two reasons": owner references trigger garbage collection "without ordering guarantees", and a namespaced owner cannot own a cluster-scoped child. Ownership is expressed with labels and the Kubernetes ApplySet specification instead. [[sources/research-gap-m2-ownership-gc]] URL: https://github.com/kubernetes-sigs/kro/blob/v0.10.0/website/docs/docs/concepts/rgd/06-instances.md

Each child carries `kro.run/owned`, `kro.run/kro-version`, `kro.run/instance-id`, `kro.run/instance-name`, `kro.run/instance-group`, `kro.run/instance-version`, `kro.run/instance-kind`, `kro.run/node-id`, `app.kubernetes.io/managed-by: kro`, and `applyset.kubernetes.io/part-of`. A namespaced instance adds `kro.run/instance-namespace`, and `forEach` collection items add `kro.run/collection-index` and `kro.run/collection-size`. Long instance names or groups are hashed into label values with an `h-` prefix, and the full value is kept in an `internal.kro.run/...` annotation. The label constants are in `pkg/metadata/labels.go`. The docs say children do not carry `resource-graph-definition-*` labels. [[sources/research-gap-m2-ownership-gc]]

kro stores each child's dependency wave in the `internal.kro.run/apply-order` annotation and deletes in reverse order, one wave at a time. It finds children from the instance's persisted ApplySet inventory and not by re-evaluating the graph, so cleanup can proceed when an external reference is gone. Children without a valid annotation, for example those created before an upgrade, go in a final unordered wave. [[sources/research-gap-m2-ownership-gc]]

## Where kro does use owner references

kro stamps a `ResourceGraphDefinition` owner reference on the CRD it generates and on GraphRevision objects, and the controller re-adopts orphaned revisions by stamping the reference again. The alpha Graph API sets no owner references and cleans up from `status.managedResources` and a Graph finalizer. [[sources/research-gap-m2-ownership-gc]] See [[findings/a-kro-graph-has-no-revision-history-and-sets-no-owner-references-on-the-resources-it-creates]].

## Why it matters

A tool that follows owner references to draw a hierarchy, or that relies on garbage collection for cleanup, will not see kro's children as owned by the instance. Users must read the labels or the ApplySet inventory. The docs allow adding owner references by hand in a template and warn that resources "may be garbage collected out of order", that cross-namespace or cluster-scoped children fail validation, and that timing can conflict with kro's reconciliation. The kro FAQ (https://kro.run/docs/faq) gives Argo CD users a recipe for this case: add an `ownerReference` and an `argocd.argoproj.io/tracking-id` annotation to every templated resource so that Argo CD attributes the children to the Application. [[sources/research-gap-m2-ownership-gc]] The worked example is [[examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd]]. See [[decisions/give-kro-children-manual-owner-references-or-leave-them-to-applyset-labels]] and [[findings/default-owner-references-delete-out-of-order-and-cannot-link-namespaced-to-cluster-scoped-objects-so-kro-uses-applysets]].

## Not settled

KREP-004 (owner references and deletion policy for RGD and CRD lifecycle) was listed as draft in the v1 roadmap. Its proposal file has since been read from kubernetes-sigs/kro pull request 763: it proposes a controller owner reference from the RGD on the generated CRD, a ValidatingAdmissionPolicy that denies RGD deletion without the `kro.run/allow-delete: "true"` annotation, and a narrower `allowCRDDeletion` flag. The pull request was closed unmerged by the stale-PR bot on 2026-10-17, so it is a design statement and not shipped behavior. See [[findings/kro-krep-004-proposed-garbage-collection-of-the-generated-crd-and-an-admission-policy-guarding-rgd-deletion-but-the-pull-request-was-closed-unmerged]] and [[sources/kro-krep-004]]. KREP-014, a per-resource `lifecycle` field for retaining resources and migrating them between RGDs, has also been read and was closed unmerged on 2026-11-16, see [[findings/kro-krep-014-proposed-a-cel-lifecycle-field-for-retain-and-migration-but-the-pull-request-was-closed-unmerged-and-released-kro-uses-a-deletion-policy]] and [[sources/kro-krep-014]]. [[sources/research-gap-m2-ownership-gc]]

## Related

[[entities/kro]], [[concepts/owner-references-and-garbage-collection]], [[examples/kro-deletes-instance-resources-in-reverse-dependency-waves]], [[examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd]]
