---
title: A provider restart blocks a Crossplane resource on external-create-pending
type: example
status: active
created: 2026-11-25
updated: 2026-12-10
sources:
  - id: research-idempotency
    hash: 4704ffd77903
    ingested: 2026-11-25
  - id: research-gap-g1-leaked-resources-adoption
    hash: 472b18eb451a
    ingested: 2026-11-26
  - id: crossplane-issue-3037
    hash: a729fea92bc4
    ingested: 2026-12-10
aliases: []
tags: [crossplane, idempotency, external-create-pending, provider-aws]
---

# A provider restart blocks a Crossplane resource on external-create-pending

## Scenario

Crossplane issue 3037 (`crossplane/crossplane`) collects reports of managed resources that stop reconciling after a provider restart. The original report involves an SQS queue on provider-aws, filed 2022-04-08. A user in the thread traced the trigger to a plain Deployment rollout of the provider while a create was failing on IAM errors. Later comments add other providers and Crossplane versions, and a related report about a GCP resource lives in a separate issue (4099). [[sources/crossplane-issue-3037]]

## What happens

Within a single reconcile the provider writes `crossplane.io/external-create-pending` before it calls the cloud create API, and writes `external-create-succeeded` or `external-create-failed` afterward. When the provider restarts between those writes, the next reconcile finds the pending marker with no outcome. The managed resource is blocked and an event says "cannot determine creation result - remove the crossplane.io/external-create-pending annotation if it is safe to proceed." A person has to decide whether a cloud resource exists and then remove the annotation. [[sources/research-idempotency]]

## Why Crossplane stops

A maintainer explains that Crossplane originally looked the resource up by identifier on the next reconcile. Many cloud APIs return a generated ID, such as an AWS VPC ID, so if the response is lost the controller has no identifier to look up, and a second create could leak the first resource. Looking up by tags or labels needs per-resource code and fails where tagging is unsupported. In the thread the maintainer named two improvements: document the behavior, and let resources with deterministic identifiers opt out. The documentation followed in crossplane/docs pull request 688 (2024-01-30). [[sources/crossplane-issue-3037]]

The issue's closed-as-not-planned status needs care. The thread was closed and reopened several times, and the last close, on 2024-05-14, was made by github-actions[bot] after the stale label, with the GitHub reason `not_planned`. Nobody on the Crossplane team decided to reject the fix, and the last maintainer comment (2024-01-30) points to documentation work. Read "not planned" here as "went stale", not as "declined". [[sources/crossplane-issue-3037]]

## Lesson

Failing safe protects against duplicates and leaked cost, but it does not scale because every ambiguity needs a human. See [[findings/an-ambiguous-create-result-halts-reconciliation-until-a-human-intervenes]] and [[decisions/recover-from-an-ambiguous-create-by-halting-searching-or-tagging]].

## Related

[[entities/crossplane]], [[concepts/managed-resource]], [[findings/a-create-that-succeeds-while-the-status-write-fails-can-leak-an-external-resource]]

## Update from the leaked-resources dossier

The 2026-11-26 dossier read issue 3037 again, with the maintainer's later comments, and corrects the "proposed" status of the opt-out. The maintainer (Nic Cope) said the pending marker "ensures that if creation was ambiguous that we stop and ask a human to intervene rather than potentially creating more infrastructure", and later listed three leak scenarios the annotations cover: cloud-generated names that cannot be stored, eventually consistent APIs reporting that a resource does not exist, and stale cache reads of the managed resource. The opt-out for deterministic identifiers did ship in crossplane-runtime as `WithDeterministicExternalName`, but an open upjet issue says upjet controllers do not set it, so deterministically named resources still wedge. See [[findings/provider-upjet-aws-controllers-do-not-set-withdeterministicexternalname-so-deterministically-named-resources-stay-stuck-after-a-transient-error]] and [[decisions/set-withdeterministicexternalname-for-resources-whose-names-the-user-chooses]].

Repository and status. The issue is `crossplane/crossplane` issue 3037. It is not an Upjet issue: the Upjet repository has no issue 3037, and provider-upjet-aws issue 1893 cites it as "crossplane/crossplane#3037". The issue page confirms the closed-as-not-planned status, and the cause is the stale bot, as described under "Why Crossplane stops". [[sources/crossplane-issue-3037]]

The maintainer also said that having `external-create-pending` and `external-create-succeeded` set together is normal, because the values are timestamps of the latest attempt, so a resource that was deleted in the cloud console and recreated shows a pending time newer than its succeeded time. Reports of both annotations at once (2023) therefore do not by themselves show the blocked state. The blocked state is a pending annotation with no outcome after it. [[sources/crossplane-issue-3037]]

Reported triggers in the thread are a normal Deployment rollout of the provider after a create that was failing on IAM errors and a cluster upgrade that replaced all nodes (that second report was struck through by its author, who confirmed the resources had been failing since creation). The maintainer also said providers had no graceful shutdown handling for in-flight creates at the time. crossplane-runtime issue 340 (2022-07-14) shows provider-terraform leaving the annotation stuck when its pod is terminated mid-apply. A dated, named cost case is [[examples/provider-upjet-aws-issue-2199-a-lost-external-name-after-a-provider-restart-became-a-409-retry-loop-reported-at-about-155-dollars-over-15-days]]. [[sources/research-gap-g1-leaked-resources-adoption]]
