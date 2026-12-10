---
title: The pitfalls dossier draws on index summaries and an older Crossplane version, and primary-source pages cover most of its named incidents
type: finding
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: spotify-kubecon-2019-gke-cluster-deletion-transcript
    hash: 335758d1f8ed
    ingested: 2026-11-26
  - id: reddit-pi-day-outage-postmortem
    hash: 195bd85b2856
    ingested: 2026-11-26
  - id: skyscanner-namespace-deletion-postmortem
    hash: 4930a0cb876a
    ingested: 2026-11-26
  - id: research-pitfalls-and-case-studies
    hash: 9407913c2448
    ingested: 2026-11-25
  - id: research-gap-g1-outage-postmortems
    hash: 0487bcf071d6
    ingested: 2026-11-26
  - id: research-gap-g1-gitops-drift-incidents
    hash: 0a1a75f3cab5
    ingested: 2026-11-26
  - id: research-gap-g1-named-incident-reports
    hash: 3c7df7bb12f1
    ingested: 2026-11-26
  - id: research-gap-g1-other-tool-pitfalls
    hash: a942f0ae1b1b
    ingested: 2026-11-26
aliases: ["The pitfalls dossier rests on index summaries, an older Crossplane version, and few primary incident reports"]
tags: [source-quality, evidence, postmortems, crossplane, caveat]
---

# The pitfalls dossier draws on index summaries and an older Crossplane version, and primary-source pages cover most of its named incidents

## Observation

The dossier read three first-party postmortems in full: Zalando, Grafana, and loveholidays. The Monzo and Airbnb cases appear only as k8s.af index summaries, because the scraper returned empty pages or the reports were not fetched, and the Airbnb talk is unread. The Skyscanner, Reddit, Spotify and Jetstack cases are covered by primary-source pages, and primary pages also cover the OpenAI and Neon outages, see the sections below. The Crossplane documentation page behind the dossier is v1.20 while the latest was v2.5, and issue 5283 to deprecate `deletionPolicy` is open. The official Kubernetes finalizers and server-side apply pages were too large to read. The failure index is mostly 2017 to 2021 stories, and its Codeberg copy lists 78 entries with the newest dated 2023 (Reddit). The claim that its source repository was archived in 2020 was not checked. [[sources/research-pitfalls-and-case-studies]] URLs: https://k8s.af/ and https://github.com/hjacobs/kubernetes-failure-stories

The primary pages are [[examples/jetstack-s-2019-gke-master-upgrade-stalled-on-an-unresponsive-opa-validating-webhook]], [[examples/an-openai-outage-shows-many-api-clients-can-overload-the-control-plane]] and [[examples/neon-s-may-2025-delayed-start-incidents-exhausted-subnet-ips-after-a-slow-control-plane-database-query]], plus the Skyscanner, Reddit and Spotify pages below. [[sources/research-gap-g1-outage-postmortems]]

## Why it matters

Claims about deletion cascades and webhook outages in the cases that remain index-only (Monzo and Airbnb) are second-hand, and current-version Crossplane behavior may differ from the v1.20 documentation the dossier read. Other pages should treat those cases as leads and not as established evidence. See [[findings/admission-webhook-outages-are-a-recurring-failure-class]] and [[findings/older-observeonly-and-deletionpolicy-advice-needs-translation-to-managementpolicies]].

## Related

[[open-knowledge-gaps]], [[concepts/pitfalls-and-case-studies]]

## GitOps incidents

The GitOps incidents dossier adds reporter-level incident evidence. Skyscanner's 2021 GitOps outage is documented by a first-party post, see [[examples/skyscanner-s-2021-global-outage-an-incorrect-template-change-was-reconciled-by-argo-cd-into-deleting-478-services]]. The other GitOps incidents found are anonymous reports, and no named-organization postmortem exists for a GitOps revert loop or for controller retry amplification, see [[findings/no-named-organization-postmortem-was-found-for-a-gitops-revert-loop-a-gitops-outage-or-controller-retry-amplification]] and [[sources/research-gap-g1-gitops-drift-incidents]].

## Other tools

The issue trackers and release notes for kro, Config Connector, ACK, and Cluster API were read, and no named-organization postmortems were found. See [[findings/no-named-organization-postmortem-was-found-for-kro-config-connector-ack-or-cluster-api]]. [[sources/research-gap-g1-other-tool-pitfalls]]

## Skyscanner

The Skyscanner 2021 GitOps outage is documented by the primary post, summarized in [[sources/skyscanner-namespace-deletion-postmortem]] and [[examples/skyscanner-s-2021-global-outage-an-incorrect-template-change-was-reconciled-by-argo-cd-into-deleting-478-services]].

## Reddit

The Reddit Pi-Day outage is documented by the primary post, see [[sources/reddit-pi-day-outage-postmortem]] and [[examples/reddit-s-march-2023-pi-day-outage-a-kubernetes-1-24-upgrade-removed-the-master-node-label-that-calico-route-reflectors-selected]].

## Spotify

The Spotify cluster-deletion incidents are documented by the speaker's talk, read from a user-supplied transcript and slide deck, see [[sources/spotify-kubecon-2019-gke-cluster-deletion-transcript]] and [[examples/spotify-deleted-one-production-gke-cluster-by-console-click-and-two-more-through-terraform-with-no-end-user-impact]]. With Skyscanner, Reddit and Jetstack, the four named incident reports rest on primary sources. [[sources/research-gap-g1-named-incident-reports]]
