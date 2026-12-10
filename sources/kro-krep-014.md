---
title: "Source: kro KREP-014, resource lifecycles (closed unmerged pull request 1091)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: kro-krep-014
    hash: d4dc964e9c09
    ingested: 2026-12-10
aliases: [kro-krep-014, krep-014]
tags: [kro, krep, lifecycle, orphan, retain, adoption, migration, cel, proposal]
confidence: medium
---

> [!NOTE]
> Raw file: `raw/kro-krep-014`, the proposal file `docs/design/proposals/resource-lifecycles.md` at the head commit (f7b5bda) of kubernetes-sigs/kro pull request 1091.<br>
> Status of the document: a design proposal, not shipped behavior. The pull request was never approved and was closed by the Kubernetes triage bot. Nothing below describes what a released kro does unless a sentence says so.<br>
> Added lookups outside the raw file: pull request 1091 metadata and issue comments (https://github.com/kubernetes-sigs/kro/pull/1091, `gh api` read-only), and pull request 1445 (https://github.com/kubernetes-sigs/kro/pull/1445), the merged change that added the released `deletionPolicy`.

## Citation

KREP-014: Resource lifecycles, proposal file in kubernetes-sigs/kro pull request 1091, opened 2026-03-05 by NicholasBlaskey, closed unmerged on 2026-11-16. https://github.com/kubernetes-sigs/kro/pull/1091

## Summary

The proposal answers three user stories: avoid deleting risky resources such as databases through kro, migrate existing resources into kro safely, and migrate resources between RGDs or instances without downtime. For deletion it adds a `lifecycle` field on each RGD resource whose value is a CEL expression. The expression calls a `policy()` function and evaluates to a map, with `policy().withRetain()` keeping the resource when the instance is deleted and `policy().withDelete()` as the default. A static map such as `deletePolicy: retain` would also be accepted but is discouraged. Instance deletion and pruning (deleting a resource the definition no longer requires) share one orphan mechanism: kro evaluates the expression, and on retain it removes the kro-applied labels and leaves the object. It leaves kro's server-side apply field manager on the object, so other systems must apply with force. The expression may read the instance schema, so a production RGD can retain while a non-production one deletes, and references to other resources are disallowed at first.

For adoption the proposal adds nothing: existing behavior already applies to objects no kro instance manages. It recommends a future `kro preview` CLI command with an interactive diff, and rejects `AdoptOrCreate`, `AdoptOnly` and `CreateOnly` policies as much less safe than a preview, because a successful adoption can still apply a harmful update such as setting memory to 10 bytes. Migration is the sequence: add retain to the old RGD, delete the old RGD so the resources are orphaned, then create new RGDs that adopt them. Rejected alternatives are adoption matching by server-side dry run, an annotation in place of a field, a static CRD field in place of a CEL library, and a top-level default policy. Other lifecycle policies (run on delete, create without update, read only, deletion order) and singletons are out of scope.

The proposal is a design statement. The pull request carried the `kind/krep` and `lifecycle/rotten` labels, drew a suggestion from a reviewer to use a policies field with creation, update and delete subfields, failed an integration presubmit on 2026-04-15, and was closed by the bot after inactivity. Released kro took a different route to the same orphan goal, see [[findings/kro-krep-014-proposed-a-cel-lifecycle-field-for-retain-and-migration-but-the-pull-request-was-closed-unmerged-and-released-kro-uses-a-deletion-policy]].

## Key claims

- The scope in one line: "all this document proposes is adding the lifecycle field with policy() CEL function support." — §Scoping, What is in scope
- "To avoid deleting resources we will add a new `lifecycle` field that accepts a CEL expression:" — §Proposal
- "`policy().withRetain()` - Retain resource when instance is deleted" and "`policy().withDelete()` - Delete resource (default)" — §Proposal
- "For the purpose of orphaning, we consider both deleting an RGD or instance and pruning (where a resource is deleted because the instance or RGD definition no longer requires it) to apply the same mechanism." — §Overview, Orphan
- "When orphaning, we will evaluate the lifecycle expression and check if deletePolicy is set to retain, then remove Kro-applied labels instead of deleting the object." — §Overview, Orphan
- "We will leave the Kro field manager for simplicity." and "It will require other systems to run with force=true but this is pretty common, Kro does it." — §Overview, Orphan
- "CEL expressions that reference the schema will be allowed." and "We will avoid allowing dependencies to other resources for simplicity initially." — §Overview, Orphan
- "The proposal is to let adoption be handled by the current behaviour." — §Proposal
- "The current behaviour applies over other resources as long as they are not being managed by a Kro instance." — §Proposal
- "We will recommend using future CLI commands like `kro preview` to help customers understand the actions that will be taken on their cluster." — §Overview, Adoption
- "The user will be responsible for understanding and confirming this diff is correct." — §Overview, Adoption
- "If you successfully adopt a database resource, but during that adoption set memory to 10 bytes, you just caused an outage." — §Other solutions considered, Adoption safety policies
- "Performing the diff will be non-trivial since we will intend to make some updates like adding labels." — §Other solutions considered, Adoption matching
- "This approach is also not perfect, admission webhooks with side effects could be skipped." — §Other solutions considered, Adoption matching
- "The reason to use a CRD field instead of an annotation is type safety. It would be too easy for a customer to accidentally typo the annotation then delete their production database." — §Other solutions considered, CRD field vs annotation
- "Using CEL allows adding new policy behaviors by extending the library without requiring CRD schema migrations." — §Other solutions considered, Static CRD fields vs CEL library
- "A potential enhancement would be to orphan all resources in an RGD." — §Other solutions considered, Top level
- "I want to control deletion order because I may have implicit dependencies or a more complicated teardown workflow needed for resource cleanup." — §Scoping, Other CRUD policies (out of scope)
- "I want to define applications with resources that are defined only once across all Kro instances because resources like PrivateEndpoint are one per cluster." — §Scoping, Singletons and resource contribution (out of scope)
- "pruning behavior respects lifecycle policies" — §Testing strategy, Test plan
- Lifecycle of the pull request, from the pull request API and issue comments: opened 2026-03-05, `/ok-to-test` on 2026-03-17, a reviewer comment on 2026-03-26 proposing a `policies` field with creation, update and delete subfields, a failed integration presubmit on 2026-04-15, labels `kind/krep` and `lifecycle/rotten`, closed by the triage bot on 2026-11-16, merged false. — https://github.com/kubernetes-sigs/kro/pull/1091 (pull request and issue comments)
- Released kro's merged alternative: pull request 1445, merged 2026-10-29, adds an alpha per-resource `deletionPolicy` field to RGD resources behind the `DeletionPolicy` feature gate, which is off by default, with values `Delete` and `Orphaned`, and only allowed on `template` resources. — https://github.com/kubernetes-sigs/kro/pull/1445 (description)

## Pages this informed

- [[findings/kro-krep-014-proposed-a-cel-lifecycle-field-for-retain-and-migration-but-the-pull-request-was-closed-unmerged-and-released-kro-uses-a-deletion-policy]] — the proposal as a finding, with the proposed-versus-released comparison
- [[entities/kro/kro-deletion]] — the "KREP-014 was not read" sentence now states what it proposed
- [[comparisons/how-tools-garbage-collect-owner-references-inventory-and-finalizers]] — kro row
- [[findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory]] — the KREP-014 sentence
- [[findings/mechanics-and-accuracy-pass-gap-dispositions]] — KREP-014 moved from not read to read
