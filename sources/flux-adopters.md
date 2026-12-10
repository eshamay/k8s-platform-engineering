---
title: "Flux adopters list (fluxcd/website data files)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: flux-adopters
    hash: b8607eb07423
    ingested: 2026-12-10
aliases: []
tags: [flux, flagger, adopters, self-reported, gitops]
---

# Flux adopters list (fluxcd/website data files)

> [!NOTE]
> **Raw file:** `raw/flux-adopters` (staged on 2026-12-10 from https://github.com/fluxcd/website/tree/main/data/adopters at commit 8692e419ef59246141b8b83e7018c104d40eb43b, rendered at https://fluxcd.io/adopters/)<br>
> **Kind:** The adopters page text, the contributing instructions for it, and the three YAML data files `1-flux-v2.yaml`, `2-flagger.yaml` and `3-flux-v1.yaml`.<br>
> **Caveat:** Each entry carries only a name, a URL and a logo path. The list is self-reported and has no use-case, scale or date field.

## Summary

The data files hold 244 entries in three groups, one group per project: 127 for Flux (the GitOps Toolkit controllers), 36 for Flagger and 81 for legacy Flux v1 and Helm Operator. There are no other categories. No name repeats inside a file, but some organizations appear in more than one file, so 244 is a count of entries and not of distinct organizations. The page describes the list as "a selection of organisations who self-identified as using any of the Flux projects in production", and the contributing page says an organization is added by a pull request that adds a `name`, `url` and `logo`. The list therefore shows that an organization listed itself. It does not show how, at what scale or how well it uses Flux.

## Key claims

- The page front matter reads: "On this page you can see a selection of organisations who self-identified as using any of the Flux projects in production."
- The adopters page says: "Organisations below all are using the [Flux family of projects](/) in production."
- Entry is by pull request. The contributing page says: "You just need to add an entry for your company and upon merging it will automatically be added to our website." and "Add an entry to the YAML file with the `name` of your organisation, `url` that links to its website, and the path to the `logo`."
- The file split is by project: "Flux or the GitOps Toolkit controllers, you are looking for `1-flux-v2.yaml`", "Flagger, it's `2-flagger.yaml`" and "Flux (legacy) or Helm Operator, take a look at `3-flux-v1.yaml`".
- The legacy file is described as "All of these organisations have been using Flux and Helm Operator." and the contributing page notes "Flux Legacy and Helm Operator have reached their EOL and have been archived."
- Entry counts, by `- name:` lines in the raw file: `1-flux-v2.yaml` has 127 (lines 76 to 454), `2-flagger.yaml` has 36 (lines 464 to 561) and `3-flux-v1.yaml` has 81 (lines 578 to 762), 244 in all. No name repeats inside any one file after removing the `&shy;` soft hyphens in "MediaMarktSaturn". Locator: raw file, `data/adopters` sections.
- The Flux file includes Xenit, Sortlist, Tietoevry, Nexxiot, SoulCycle, Luma Health, SAP SE, Volvo Cars, Maersk, Grafana Labs, Cisco and Chick-fil-A, and also vendors and consultancies such as Giant Swarm, Syntasso, Kratix, Sonatype, Replicated and AppsCode. Locator: `1-flux-v2.yaml`, `name:` lines.
- Entries carry no per-organization write-up: each is only `name`, `url` and `logo`, for example "- name: Xenit", "url: https://xenit.se/", "logo: logos/xenit.png".

## Relevance

The 127-entry Flux count replaces an earlier "more than 200 organizations" figure on [[entities/flux/flux-adoption]] and [[entities/flux/flux-architecture-and-scale]] that could not be reproduced from the file. The list is the same kind of evidence as the Argo CD list in [[examples/the-argo-cd-users-file-lists-452-self-reported-adopters]] and the data-file reading in [[examples/the-flux-adopters-data-file-lists-xenit-sortlist-tietoevry-nexxiot-soulcycle-and-luma-health-among-others-with-no-write-ups]]. The one Flux adopter with a scale claim is [[examples/morgan-stanley-runs-flux-across-more-than-500-clusters-with-self-service-onboarding]]. It adds a named, dated entry count to the gap "Named GitOps adopters and GitOps-caused outages" (g-20261125-feca) and settles none of its outage half. Release history for the same project is in [[sources/flux-release-history]].
