---
title: "Crossplane issue 3037: Reconcile blocked by the external-create-pending annotation"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: crossplane-issue-3037
    hash: a729fea92bc4
    ingested: 2026-12-10
aliases: [Crossplane issue 3037, crossplane/crossplane#3037]
tags: [crossplane, idempotency, external-create-pending, provider-aws, github-issue]
---

# Crossplane issue 3037: Reconcile blocked by the external-create-pending annotation

> [!NOTE]
> **Raw file:** `raw/crossplane-issue-3037` (fetched 2026-12-10 from https://github.com/crossplane/crossplane/issues/3037 through the GitHub API: body, comments and timeline)<br>
> **Repository:** `crossplane/crossplane`. There is no issue 3037 in the Upjet repository, and no `crossplane-contrib/upjet` repository exists. provider-upjet-aws issue 1893 cites this issue as "crossplane/crossplane#3037", which is the likely origin of the "Upjet issue 3037" wording that some pages used.<br>
> **Status:** closed with `state_reason: not_planned` on 2024-05-14 by github-actions[bot] after the stale label. That is an automatic close for inactivity. No maintainer decided to reject the issue.<br>
> **Caveat:** A user-filed bug thread. The causal account comes from one maintainer (negz) and is a working theory, partly confirmed by the reporter.

## Summary

The reporter (iAnomaly, 2022-04-08) saw an SQS queue managed by provider-aws stop reconciling with the event "cannot determine creation result - remove the crossplane.io/external-create-pending annotation if it is safe to proceed". On 2022-04-26 the maintainer explained the mechanism. A provider writes the pending annotation just before it calls a cloud create API and writes the succeeded or failed annotation once the outcome is observed, all within one reconcile. If the reconcile is interrupted in between, for example by a provider Deployment restart, the managed resource is left in the blocked state. Crossplane once looked the external resource up by identifier on the next reconcile, but many cloud APIs return a generated ID (the AWS VPC is the example), so a lost response leaves no identifier to look up, and a second create could leak the first resource. Lookup by tags needs per-resource code and fails where the API has no tags. The maintainer named two improvements: document this, and let resources with deterministic identifiers opt out. In answer to a user asking for a graceful shutdown, the maintainer said providers had no logic for that, and that it would be a good idea.

The thread then widened. Three users reported the blocked state on other providers or versions. Two reports showed the pending annotation together with a succeeded annotation (2023). On 2024-01-30 the maintainer said that having pending and succeeded set together is normal, because the values are timestamps of the latest event, and linked a documentation pull request listing three leak scenarios the annotations guard against. In 2023-12 the original reporter showed a CloudFront Distribution with pending, succeeded and failed all set and no provider restart, which the maintainer's later comment explains as the timestamps of repeated attempts.

## Closure history

The issue was closed and reopened several times, and the stale bot, not a person, closed it each time it ended closed. The timeline shows the stale label applied and the issue closed by github-actions[bot] on 2023-01-31, reopened by a maintainer (jbw976) on 2023-05-23, closed by the bot on 2023-11-13, reopened by the original reporter's comment on 2023-12-18, and closed by the bot on 2024-05-14 with `state_reason: not_planned` after the stale label was applied on 2024-04-30. The last substantive comment was the maintainer's of 2024-01-30. No comment says the behavior will not be changed. Later cross-references show work going on elsewhere: crossplane-runtime pull request 841 (2025-05-28, "Avoid non-requeue for MRs with determinstic external names.") and provider-upjet-aws issue 1893 (2025-10-26).

## Key claims

- Closure: the issue data records `state: closed`, `state_reason: not_planned`, `closed_by: github-actions[bot]`, closed `2024-05-14T01:38:35Z`, labels `bug, docs, stale`. Locator: header fields.
- The last close is a stale-bot close: "This issue has been automatically marked as `stale` because it has had no activity in the last 90 days. It will be closed in 14 days if no further activity occurs." Locator: github-actions[bot] comment of 2024-04-30.
- The symptom: "cannot determine creation result - remove the crossplane.io/external-create-pending annotation if it is safe to proceed". Locator: body, event message.
- The reporter wanted a root cause: "I think it would be good to understand the root cause of this state rather than accepting the removal of the `crossplane.io/external-create-pending` annotation as the accepted solution as that is much harder to scale in a large production deployment IMO." Locator: body.
- Reported trigger: "try to create a resource that was failing to be created due to some IAM configuration issues", then "restart the provider deployment", then "get the error". Locator: Jell, 2022-04-20.
- The mechanism: "Unfortunately this all has to happen in a single reconcile loop iteration. If the reconcile is interrupted before it writes the failed/succeeded annotation the managed resource ends up in this state." Locator: negz, 2022-04-26.
- The history: "This is actually how Crossplane originally worked." Locator: negz, 2022-04-26.
- Why identifiers do not help: "a surprising (and kind of depressing) amount of cloud APIs don't use deterministic identifiers." Locator: negz, 2022-04-26.
- The purpose of the annotation: "ensures that if creation was ambiguous that we stop and ask a human to intervene rather than potentially creating more infrastructure than you actually asked for (e.g. creating a second VPC and leaking the original one)". Locator: negz, 2022-04-26.
- Tag lookup is limited: "this requires a lot of case-by-case code to be added to managed resource controllers and even then isn't possible in all cases". Locator: negz, 2022-04-26.
- Proposed improvements: "1. Document what I wrote here." and "2. Allow resources that do have deterministic identifiers to opt-out of this behavior." Locator: negz, 2022-04-26.
- Graceful shutdown: "I don't think we currently have any logic to handle graceful shutdowns in providers, but yes I agree that would be a good idea." Locator: negz, 2022-04-29.
- A normal rollout can trigger it: "in our case that restart was just a regular deployment, so the probability of this happening again is pretty high (especially at our scale)". Locator: Jell, 2022-04-27.
- The second report was withdrawn in part: "My fault for posting before full do diligence! I've confirmed these resource have had this error long before our cluster upgrade this week". Locator: iAnomaly, 2022-08-23 (the first part of the comment is struck through).
- A suggested fix in the reconciler: "would it make sense to move the current check after the Observe function call, and if Observe returns successfully (Create is not needed) then the annotation could be updated". Locator: bobh66, 2022-08-23.
- Pending and succeeded together is normal: "Of particular note is that having `external-create-pending` and `external-create-succeeded` (etc) annotations set at the same time is normal. The annotation values are timestamps - i.e. the most recent time creation succeeded, the most recent time creation was pending, etc." Locator: negz, 2024-01-30.
- Three leak scenarios: "Leaking resources due to being unable to store non-deterministic, cloud-generated external names." Also "Leaking resources due to eventually consistent cloud APIs reporting that resources don't exist when they do." Also "Leaking resources due to stale cache reads of the MR itself from the controller-runtime cache." Locator: negz, 2024-01-30.
- The maintainer opened a documentation pull request: "I've opened https://github.com/crossplane/docs/pull/688 to document what these annotations are doing." Locator: negz, 2024-01-30.
- A reopening for a developer-experience review: "I think this is worth re-opening and including in our [Developer Experience epic](https://github.com/crossplane/crossplane/issues/3037), at least to look more deeply into this". Locator: jbw976, 2023-05-23. The link in that comment points back at 3037 itself, and the timeline entry of the same minute cross-references issue 3957 "Developer experience improvements", so the epic is most likely 3957.
- Later cross-references: "Avoid non-requeue for MRs with determinstic external names." (crossplane-runtime pull request 841, 2025-05-28) and "Add managed.WithDeterministicExternalName(true) to prevent reconciliation deadlocks and resource leaks (fix for crossplane/crossplane#3037)" (provider-upjet-aws issue 1893, 2025-10-26). Locator: timeline.

## Related pages

[[examples/provider-restart-blocks-a-crossplane-resource-on-external-create-pending]], [[findings/an-ambiguous-create-result-halts-reconciliation-until-a-human-intervenes]], [[findings/provider-upjet-aws-controllers-do-not-set-withdeterministicexternalname-so-deterministically-named-resources-stay-stuck-after-a-transient-error]], [[entities/crossplane]], [[concepts/idempotency]], [[sources/research-idempotency]], [[sources/research-gap-g1-leaked-resources-adoption]]
