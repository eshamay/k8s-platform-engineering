---
title: "KREP-014 proposed a CEL lifecycle field for retain and migration, but the pull request was closed unmerged and released kro uses a deletion policy"
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: kro-krep-014
    hash: d4dc964e9c09
    ingested: 2026-12-10
aliases: [kro-lifecycle-field-proposal]
tags: [kro, krep, lifecycle, orphan, retain, adoption, migration, cel, proposal]
confidence: medium
---

> [!IMPORTANT]
> KREP-014 is a design proposal from a pull request that was closed without merging. It describes what its author wanted kro to do, not what kro does. Where this page says "the proposal", read "proposed".

## Observation

KREP-014 set out to let a kro user keep a resource when its instance goes away, and to make moving resources between RGDs or instances safe. It proposed a `lifecycle` field on each RGD resource holding a CEL expression, with a `policy()` function whose `withRetain()` keeps the resource and `withDelete()` (the default) deletes it. Instance deletion, RGD deletion and pruning all go through one orphan path: kro evaluates the expression, and on retain it strips the labels it applied and does not delete the object. The kro field manager stays on the object, so any other writer must apply with force. The expression can read the instance schema, which would let a production RGD retain a database while a development RGD deletes it, but it cannot read other resources. [[sources/kro-krep-014]]

The proposal's migration recipe is three steps: add retain to the old RGD, delete the old RGD so the resources are orphaned, and create new RGDs that adopt them, because adoption works for any object no kro instance manages. It adds no adoption feature. It points to a future `kro preview` command with an interactive diff, and argues that `AdoptOrCreate`, `AdoptOnly` and `CreateOnly` policies are much less safe than a preview, because a successful adoption can still apply a disruptive update. It also declines adoption matching by server-side dry run, noting that admission webhooks with side effects could be skipped and the object could change between the dry run and the apply. [[sources/kro-krep-014]]

Three design choices carry reasoning worth keeping. A CRD field was chosen over an annotation for type safety, since a mistyped annotation key would silently delete a production database. A CEL library was chosen over a static schema so new policies can be added without a CRD migration. A top-level default policy for a whole RGD was set aside, on the expectation that per-RGD defaults would be solved more generally. [[sources/kro-krep-014]]

## Status of the proposal

The proposal was pull request 1091 in kubernetes-sigs/kro, opened 2026-03-05, labeled `kind/krep`, and never approved. A reviewer suggested a `policies` field with creation, update and delete subfields in place of one retain switch, an integration presubmit failed on 2026-04-15, and the Kubernetes triage bot closed it on 2026-11-16 after it went rotten, with `merged: false`. The closing text is the bot's inactivity notice, so the record shows the proposal lapsed and does not show a maintainer rejecting the design. [[sources/kro-krep-014]] Earlier wiki pages knew it only as a roadmap row, see [[sources/research-gap-m2-ownership-gc]].

## Proposed versus released

Released kro reached the orphan goal through a different change. Pull request 1445, merged 2026-10-29 while 1091 sat idle, adds an alpha per-resource `deletionPolicy` field with the values `Delete` and `Orphaned`, behind a `DeletionPolicy` feature gate that is off by default, and only for `template` resources. [[sources/kro-krep-014]] The mechanism overlaps with the proposal: both treat instance deletion and pruning alike, and both release the object by removing kro's labels. They differ in the points below.

| Point | KREP-014 (proposed) | Released kro (v0.10.0 and the merged policy) |
|---|---|---|
| Field | `lifecycle`, a CEL expression using `policy()` | `deletionPolicy`, a plain enum, alpha behind a feature gate |
| Per-environment choice | CEL over the instance schema | A static value per resource |
| Where the policy is read | The RGD, evaluated at orphan time | The live object, so it must be set and visible before removal |
| Other kro metadata on release | Labels removed, field manager left | The ApplySet label and added keys removed, and a few other kro keys left in place |
| Adoption safety | A future `kro preview` diff | Not part of the policy |

The released side of the table is from pull request 1445 and the finding [[findings/kro-deletion-policy-orphaned-releases-a-resource-by-stripping-kro-labels-but-leaves-template-owner-references-in-place]]. The proposal's CEL form, `policy()` library and `kro preview` command are not in those sources. This page did not read the kro CLI, so whether a preview command exists is not established.

## Why it matters

The proposal states the safety trade for adopting objects: guard rails on whether to adopt are weaker than a view of what the adoption would change. It also shows why orphaning is tied to adoption in kro, since a released resource carries no kro tracking and a later instance can take it over, see [[examples/kro-moves-a-resource-between-graphs-by-orphaning-it-and-letting-a-later-instance-adopt-it]]. For the general retain-or-delete choice see [[decisions/delete-or-retain-the-external-resource-when-the-kubernetes-object-is-deleted]] and [[comparisons/deletion-policies-across-gitops-and-provider-tools]].

## Not settled

The reviewer discussion in the 87 review comments on the pull request was not read, so whether maintainers objected to the CEL form specifically is unknown. Whether a successor proposal or a `kro preview` command exists is not known.

## Related

[[entities/kro]], [[entities/kro/kro-deletion]], [[findings/kro-v0-10-0-fixes-partial-apply-cleanup-and-duplicate-rgd-identities-and-pull-request-1445-adds-an-alpha-deletion-policy-behind-an-off-by-default-gate]], [[findings/kro-krep-004-proposed-garbage-collection-of-the-generated-crd-and-an-admission-policy-guarding-rgd-deletion-but-the-pull-request-was-closed-unmerged]]
