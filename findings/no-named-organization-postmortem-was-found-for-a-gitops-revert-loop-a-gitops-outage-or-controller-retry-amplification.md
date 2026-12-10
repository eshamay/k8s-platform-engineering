---
title: No named-organization postmortem was found for a GitOps revert loop with an autoscaler or for controller retry amplification
type: finding
status: active
created: 2026-11-26
updated: 2026-11-26
sources:
  - id: skyscanner-namespace-deletion-postmortem
    hash: 4930a0cb876a
    ingested: 2026-11-26
  - id: research-gap-g1-gitops-drift-incidents
    hash: 0a1a75f3cab5
    ingested: 2026-11-26
  - id: research-gap-g1-operator-loop-failures
    hash: baca2cdf965d
    ingested: 2026-11-26
aliases: ["No named-organization postmortem was found for a GitOps revert loop, a GitOps outage, or controller retry amplification"]
tags: [evidence-gap, postmortem, gitops, k8s-af, skyscanner, airbnb]
---

# No named-organization postmortem was found for a GitOps revert loop with an autoscaler or for controller retry amplification

## Observation

The dossier found real incidents but no named organization's primary postmortem for a GitOps revert loop with an autoscaler, or for Kubernetes controller retry amplification and stale caches. The incidents it did find for those cases are anonymous issue reports and one unnamed customer story. [[sources/research-gap-g1-gitops-drift-incidents]]

A named, first-party postmortem does exist for a GitOps-caused outage. Skyscanner's 2021 post describes a template change that Argo CD reconciled into deleting 478 services in every region, see [[sources/skyscanner-namespace-deletion-postmortem]] and [[examples/skyscanner-s-2021-global-outage-an-incorrect-template-change-was-reconciled-by-argo-cd-into-deleting-478-services]].

## Unread leads

The k8s.af index lists a 2021 Skyscanner post as "involved: Gitops, templating, namespace deletion" with a global outage, and the primary post was read in full from a Wayback Machine capture. It lists Airbnb's KubeCon NA 2020 talk with "involved: MutatingAdmissionWebhook, CPU Limits, OOMKill, kube2iam, HPA", which is unread and SECONDARY-ONLY. The archive is mostly 2017 to 2021 stories, with 2023 as the newest entry. A page at johal.in that claimed a 2026 postmortem scraped empty, and its claims are not recorded.

## Caveats

The web search tool returned empty results for most queries, so this absence is weak evidence. The evidence that does exist is listed in [[sources/research-gap-g1-gitops-drift-incidents]], and the control-plane postmortems are in [[findings/no-primary-postmortem-was-found-for-a-crd-deletion-cascade-or-an-etcd-quota-alarm]].

## Related

[[findings/retry-storms-and-unbounded-retries]], [[concepts/pitfalls-and-case-studies]], [[findings/the-pitfalls-dossier-rests-on-index-summaries-an-older-crossplane-version-and-few-primary-incident-reports]], [[examples/the-argo-cd-users-file-lists-452-self-reported-adopters]]

## Operator loop evidence

The operator loop dossier also found no named-organization postmortem of controller retry amplification or stale caches. It did find issue-level cases that touch the same ground, namely [[examples/longhorn-issue-14121-a-backup-target-outage-grew-longhorn-manager-memory-about-25-fold]] for retries and [[examples/kubernetes-issue-115658-a-client-go-relist-could-drop-the-delete-event-for-a-short-lived-object]] for a lost event, and the absence is recorded in [[findings/no-formal-organization-authored-postmortem-of-an-operator-failure-was-found]]. Source: [[sources/research-gap-g1-operator-loop-failures]].
