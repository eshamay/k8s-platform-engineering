---
title: "KREP-004 proposed garbage collection of the generated CRD and an admission policy guarding RGD deletion, but the pull request was closed unmerged"
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: kro-krep-004
    hash: 52120e2d21a0
    ingested: 2026-12-10
aliases: [kro-rgd-crd-ownership-proposal]
tags: [kro, krep, owner-references, garbage-collection, deletion, admission-policy, proposal]
confidence: medium
---

> [!IMPORTANT]
> KREP-004 is a design proposal from a pull request that was closed without merging. It describes what its author wanted kro to do, not what kro does. Where this page says "the proposal", read "proposed".

## Observation

KREP-004 asked kro to give a ResourceGraphDefinition (RGD) a real Kubernetes relationship to the CustomResourceDefinition (CRD) it generates. Before the change it describes, the CRD carried only the label `kro.run/resourcegraphdefinition`, so the controller needed its own deletion logic, switched by the Helm flag `allowCRDDeletion`. With the flag at its default of false, deleting an RGD left the CRD behind, and a user could delete an RGD without realizing it orphaned a CRD that custom resources still depended on. [[sources/kro-krep-004]]

The proposal has three parts. First, the controller sets a controller owner reference from the RGD on the CRD (`controller: true`, `blockOwnerDeletion: true`), so the garbage collector removes the CRD when the RGD is deleted, and a user who wants to keep the CRD deletes the RGD with the orphan propagation policy. A manual delete of the CRD while the RGD exists would be re-created by reconciliation, because the RGD is its controller. Second, since RGD deletion now cascades to the CRD and so to every custom resource of that type, the Helm chart installs a ValidatingAdmissionPolicy and binding that deny DELETE on RGDs unless the object carries the annotation `kro.run/allow-delete: "true"`. Third, `allowCRDDeletion` is narrowed to mean whether kro itself may delete CRDs while reconciling. With it false, kro sets the owner reference and leaves deletion to the garbage collector, and the admission policy stays installed. With it true, kro may delete CRDs directly, and the chart skips the admission policy. [[sources/kro-krep-004]]

The document rejects four alternatives: keep labels only (no lifecycle tracking, against Kubernetes API semantics), finalizer-based blocking (more reconciliation complexity, and redundant with owner references and the foreground finalizer), a validating webhook (same logic with added latency and operations), and hard-coded controller rules (less flexible than garbage collection plus an admission policy). It leaves out migration of CRDs already orphaned, protection for dependents other than CRDs, and multi-owner sharing. It needs Kubernetes 1.30 or later for ValidatingAdmissionPolicy. [[sources/kro-krep-004]]

## Status of the proposal

The proposal was a draft pull request, kubernetes-sigs/kro pull request 763, opened 2025-10-31 and never approved. It went stale on 2026-06-20 and rotten on 2026-07-20, and the Kubernetes triage bot closed it on 2026-10-17 with `merged: false`. The closing text is the bot's inactivity notice, so the record shows the proposal lapsed from inactivity and does not show a maintainer rejecting its design. [[sources/kro-krep-004]] Earlier wiki pages knew KREP-004 only as a "draft" row in the in-repo roadmap, see [[sources/research-gap-m2-ownership-gc]] and [[findings/the-kro-in-repo-roadmap-predates-the-v0-10-0-release-and-gives-no-graph-promotion-timeline]].

## Proposed versus released

The wiki's read of kro v0.10.0 already records that kro stamps an RGD owner reference on the CRD it generates, see [[findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory]]. So the first part of the proposal matches released behavior in outline, though this ingest did not trace which change introduced it or whether it carries the `blockOwnerDeletion` flag the proposal shows. The `allowCRDDeletion` value is also in the v0.10.0 Helm values, default false. The second part is not in the v0.10.0 chart: its templates hold no ValidatingAdmissionPolicy and its values have no `validation` block, so a user cannot rely on a chart-installed `kro.run/allow-delete` guard in that release. [[sources/kro-krep-004]] This page does not claim the semantics of `allowCRDDeletion` in v0.10.0 match the narrowed meaning in the proposal, because the controller code was not read here.

## Why it matters

The proposal states a risk that applies to any controller that generates CRDs from a higher-level object: deleting the generator can delete the API type and, through the API server, every object of that type. Owner references make that cascade automatic, and the author chose an admission policy over a finalizer or a webhook to make it deliberate. For the general mechanism see [[concepts/owner-references-and-garbage-collection]] and [[concepts/admission-webhooks-and-cel]], and for how kro handles instance children, which is a different question, see [[entities/kro/kro-deletion]].

## Not settled

Whether any maintainer commented on the design before the bot closed it, beyond the 13 review comments counted on the pull request, was not read. Whether a successor proposal exists is not known. Which kro release first set the owner reference on the generated CRD is not established here.

## Related

[[entities/kro]], [[comparisons/how-tools-garbage-collect-owner-references-inventory-and-finalizers]], [[findings/destructive-deletion-of-external-resources]], [[findings/foreground-deletion-waits-only-for-dependents-with-blockownerdeletion-true]]
