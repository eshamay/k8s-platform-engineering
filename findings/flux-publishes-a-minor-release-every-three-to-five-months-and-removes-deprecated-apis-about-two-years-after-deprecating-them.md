---
title: Flux publishes a minor release every three to five months and removes deprecated APIs about two years after deprecating them
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: flux-release-history
    hash: 1dc65cb45743
    ingested: 2026-12-10
aliases: [flux release cadence, flux minor release dates]
tags: [flux, release-cadence, deprecation, api-graduation, upgrade]
---

# Flux publishes a minor release every three to five months and removes deprecated APIs about two years after deprecating them

> [!NOTE]
> **Evidence:** the tag list and release notes in [[sources/flux-release-history]], read from https://github.com/fluxcd/flux2/releases. Day counts are computed from the publish dates.<br>
> **Scope:** fluxcd/flux2 only. The controllers are versioned separately, and the component versions are listed in each release body.

## Observation

From v2.2.0 onward, the gap between minor releases of Flux ranged from 98 to 153 days. The minors were v2.2.0 on 2023-12-12, v2.3.0 on 2024-05-13, v2.4.0 on 2024-09-30, v2.5.0 on 2025-02-20, v2.6.0 on 2025-05-29, v2.7.0 on 2025-09-30, v2.8.0 on 2026-02-24, v2.9.0 on 2026-06-30 and v2.10.0 on 2026-10-26, with intervals of 153, 140, 143, 98, 124, 147, 126 and 118 days. Patch releases fill the gaps: the v2.9 line has six patches between 2026-07-07 and 2026-10-01, and v2.8 has eight between 2026-02-27 and 2026-05-20. The v2.7 line received patches until v2.7.5 on 2025-11-27, three months before v2.8.0, so patches are not limited to the newest minor's first weeks.

## Deprecation and removal

The release notes announce API removals in the Upgrade procedure section. v2.7.0 removed `v1beta1` and `v2beta1` (deprecated in 2023), v2.8.0 removed `v1beta2` and `v2beta2` (deprecated in 2024), and v2.9.0 removed `image.toolkit.fluxcd.io/v1beta2` and `notification.toolkit.fluxcd.io/v1beta2`. The gap between deprecation and removal was therefore close to two years for the 2023 and 2024 deprecations, although the v2.2.0 and v2.6.0 upgrade steps said deprecated versions "will be removed after 6 months". A team that pins old `apiVersion` values in Git has several minors of warning, but the removal is not optional: for v2.7.0 the notes require running `flux migrate` before upgrading unless Flux Operator manages the controllers.

New stable APIs arrive in the same cadence. v2.4.0 promoted `Bucket` to v1, v2.6.0 made the OCI artifact APIs generally available, v2.7.0 did the same for the image automation APIs, and v2.10.0 promoted the notification `Event`, `Alert` and `Provider` kinds to v1. Features that change behavior also ship in minors and can break an upgrade: v2.10.0 made the artifact storage backend the default for `ImageRepository` tags, so the first reconciliation rescans every repository, and it removed the default `create` permission on `serviceaccounts/token`.

## Why it matters

A platform that tracks Flux has to plan roughly three minor upgrades a year, and each one can carry an API removal or a default change. Kubernetes support follows the same rhythm, because every minor lists the three Kubernetes versions it supports and says Flux supports only the latest three Kubernetes minors. For comparison with other tools, see [[findings/no-neutral-benchmark-or-cncf-comparison-of-argo-cd-and-flux-was-found-so-the-comparison-rests-on-each-project-s-own-documentation]] and [[comparisons/reconcile-cadence-and-off-switches-across-tools]], and for the Flux tool itself see [[entities/flux/flux-adoption]] and [[entities/flux/flux-reconciliation]].

## Key claims

- Minor intervals are 153, 140, 143, 98, 124, 147, 126 and 118 days from v2.2.0 to v2.10.0. [[sources/flux-release-history]], section 1.
- Removal of old API versions is announced in v2.7.0, v2.8.0 and v2.9.0. [[sources/flux-release-history]], Upgrade procedure sections.
