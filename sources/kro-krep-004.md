---
title: "Source: kro KREP-004, ownership and deletion protection for ResourceGraphDefinitions (closed unmerged pull request 763)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: kro-krep-004
    hash: 52120e2d21a0
    ingested: 2026-12-10
aliases: [kro-krep-004, krep-004]
tags: [kro, krep, owner-references, garbage-collection, deletion, admission-policy, proposal]
confidence: medium
---

> [!NOTE]
> Raw file: `raw/kro-krep-004`, the proposal file `docs/design/proposals/rgd-ownership-and-deletion.md` at the head commit of kubernetes-sigs/kro pull request 763.<br>
> Status of the document: a design proposal, not shipped behavior. The pull request was opened as a draft, never approved, and closed by the Kubernetes stale-PR bot. Nothing below describes what a released kro does unless a sentence says so.<br>
> Added lookups outside the raw file: pull request 763 metadata and comments (https://github.com/kubernetes-sigs/kro/pull/763, issue comments API), and the kro v0.10.0 Helm chart (`helm/values.yaml` and the `helm/templates` listing at tag v0.10.0).

## Citation

KREP-004: OwnerReferences and deletion policy for ResourceGraphDefinitions, proposal file in kubernetes-sigs/kro pull request 763, opened 2025-10-31 by jakobmoellerdev, closed unmerged on 2026-10-17. https://github.com/kubernetes-sigs/kro/pull/763

## Summary

The proposal starts from the state before it: a CRD generated from a ResourceGraphDefinition (RGD) was tied to the RGD only by a label, with no owner reference or controller reference. kro needed its own logic to decide when to delete the CRD, switched by the Helm flag `allowCRDDeletion`, and with the flag off (the default) deleting an RGD left the CRD behind. It proposes three coordinated changes: set a controller owner reference from the RGD on the CRD it creates, so Kubernetes garbage collection removes the CRD when the RGD goes; install a ValidatingAdmissionPolicy that denies RGD deletion unless the RGD carries the annotation `kro.run/allow-delete: "true"`; and narrow `allowCRDDeletion` to mean whether kro itself may delete CRDs during reconciliation. It lists four rejected alternatives (labels only, finalizer-based blocking, a validating webhook, hard-coded controller rules), puts migration of existing orphaned CRDs and protection of other dependents out of scope, and requires Kubernetes 1.30 or later for ValidatingAdmissionPolicy. The proposal is a design statement. The pull request was a draft, drew no approval, passed through the stale and rotten lifecycle labels, and was closed by the bot after about a year without a merge.

Two parts of the proposal have counterparts in released kro and one does not, as far as the wiki has checked. The RGD owner reference on the generated CRD is in the v0.10.0 documentation and source read earlier, see [[sources/research-gap-m2-ownership-gc]]. The `allowCRDDeletion` value exists in the v0.10.0 Helm values with the comment "Allow kro to delete CRDs" and a default of false. The v0.10.0 chart has no ValidatingAdmissionPolicy template and no `validation` values block, so the `kro.run/allow-delete` protection the proposal describes is not in that chart.

## Key claims

- The starting problem: generated CRDs "were only linked to their parent by a label" and had "no ownership relation". — §Problem statement
- "When this flag is set to `false` (the default), deleting an RGD **did not delete** its generated CRD, leaving orphaned definitions." — §Problem statement
- "**Ownership introduction** — CRDs now include an `OwnerReference` pointing to the creating RGD." — §Proposal, Overview
- "**Deletion protection** — A `ValidatingAdmissionPolicy` prevents accidental user deletion of RGDs." — §Proposal, Overview
- The controller sets the reference with `ctrl.SetControllerReference(rgd, crd, r.Scheme())`, producing `controller: true` and `blockOwnerDeletion: true` on the CRD. — §Design details 1
- "When an RGD is deleted, its owned CRD is automatically garbage-collected. This is proper behavior as we can still delete RGDs with policy "orphan" to preserve CRDs." — §Design details 1
- "Manual CRD deletion (while RGD still exists) will trigger re-reconciliation, as ownership implies controller responsibility." — §Design details 1
- "The original RGD label remains for traceability, but lifecycle is now managed by native Kubernetes GC." — §Design details 1
- "Because RGD deletion now cascades to delete its CRD, an **admission policy** prevents accidental data loss." — §Design details 2
- "When `config.allowCRDDeletion` is `false` (default), Helm installs a **ValidatingAdmissionPolicy** and **Binding**:" — §Design details 2
- The policy matches DELETE on `resourcegraphdefinitions` in `kro.run/v1alpha1` and passes only when the old object has the annotation named by `validation.admission.policy.rgd.annotation.key`, whose default is `kro.run/allow-delete`, set to `"true"`. — §Design details 2 and the updated values
- "When `allowCRDDeletion: false`: KRO still sets owner references, but **does not itself delete CRDs**." — §Design details 3
- "When `allowCRDDeletion: true`: KRO may directly delete CRDs it manages (e.g., during reconciliation or cleanup). The Helm chart skips installation of the ValidatingAdmissionPolicy, allowing full manual control." — §Design details 3
- "Finalizer-based blocking | Overcomplicates reconciliation; redundant with OwnerReferences and foreground finalizer" — §Other solutions considered
- "Webhook validation | Equivalent logic but adds latency and operational overhead" — §Other solutions considered
- "Migration logic for preexisting orphaned CRDs" — §Scoping, Not in scope
- "Protection for other dependent resources (we only want to look at CRDs)" — §Scoping, Not in scope
- "Kubernetes 1.30+ with `ValidatingAdmissionPolicy` enabled" — §Testing strategy, Requirements
- Lifecycle of the pull request, from the issue comments API: opened 2025-10-31 as a draft, `lifecycle/stale` on 2026-06-20, `lifecycle/rotten` on 2026-07-20, closed by the triage bot on 2026-10-17, merged false. — https://github.com/kubernetes-sigs/kro/pull/763 (comments)
- At tag v0.10.0 the Helm values contain `config.allowCRDDeletion: false` under a comment saying it allows kro to delete CRDs, and `helm/templates` holds `_helpers.tpl`, `cluster-role-binding.yaml`, `cluster-role.yaml`, `deployment.yaml`, `metrics-service.yaml`, `pprof-service.yaml`, `serviceaccount.yaml`, `servicemonitor.yaml` and `user-cluster-role.yaml`, with no admission policy template. — https://github.com/kubernetes-sigs/kro/blob/v0.10.0/helm/values.yaml and the `helm/templates` directory at v0.10.0

## Pages this informed

- [[findings/kro-krep-004-proposed-garbage-collection-of-the-generated-crd-and-an-admission-policy-guarding-rgd-deletion-but-the-pull-request-was-closed-unmerged]] — the proposal as a finding, with the released-versus-proposed comparison
- [[findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory]] — the "not settled" note now says KREP-004 was read and was not merged
- [[entities/kro/kro-deletion]] — ownership section points to the proposal and its status
- [[comparisons/how-tools-garbage-collect-owner-references-inventory-and-finalizers]] — kro row
- [[findings/mechanics-and-accuracy-pass-gap-dispositions]] — KREP-004 moved from not read to read
