---
title: "Crossplane package types put activation and history policy on the package and desired state and revision number on the revision"
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: crossplane-package-revision-types
    hash: 7badf81a84d8
    ingested: 2026-12-10
aliases: []
tags: [crossplane, packages, revision, activation-policy, history-limit, upgrade, functions]
---

# Crossplane package types put activation and history policy on the package and desired state and revision number on the revision

## Observation

The Go types for Crossplane packages split the upgrade controls between two objects. The package (the Provider, Configuration, or Function the user applies) carries `revisionActivationPolicy` (Automatic or Manual, default Automatic), `revisionHistoryLimit` (default 1, 0 disables), `packagePullPolicy` (default IfNotPresent), `ignoreCrossplaneConstraints` (default false) and `skipDependencyResolution` (default false). The revision object that the package manager creates carries `desiredState` (Active or Inactive) and a `revision` number, and repeats the pull policy and the two skip flags. [[sources/crossplane-package-revision-types]]

The field comments say what the two policy fields do. The activation policy states "how the package controller should update from one revision to the next", and the history limit states "how the package controller cleans up old inactive package revisions". The revision's number is documented as the thing that "Indicates when the revision will be garbage collected based on the parent's RevisionHistoryLimit". So the revision number and the parent's history limit together decide when an old revision is garbage collected. The docs read in [[findings/crossplane-activation-policy-and-history-defaults-are-documented-for-providers-and-configurations-and-were-not-found-for-functions]] add that only one revision is Active at a time and that a new package source produces a new revision. The types state neither of those, and they do not say who sets `desiredState` on a revision; the `FunctionRevision` comment says only that Crossplane creates the revisions and that users should not edit them.

Three status fields show where a package is during an upgrade. `status.currentRevision` on the package names the newest revision "whether it has been activated or not", so with a Manual policy it can point at a revision that is still Inactive. `status.currentIdentifier` records the last source used and, under `IfNotPresent`, decides whether the package manager checks for an update; removing it by hand makes the manager re-check that the current revision matches the source. On the revision, `foundDependencies`, `installedDependencies` and `invalidDependencies` are counts, and `resolvedImage` shows the package that was installed, which differs from `spec.image` when an image config rewrote the path.

Functions use the same two specs. `FunctionSpec` embeds the shared package spec and `FunctionRevisionSpec` embeds the shared revision spec, so the same fields and defaults exist on a Function and a FunctionRevision. This settles that the fields exist for Functions, which the earlier docs scan could not show. It does not show what the controller does with them, and the types state no behavior for Functions that differs from Providers.

## Why it matters

A platform team that wants reviewed upgrades has one switch, `revisionActivationPolicy: Manual` on the package, and the revision it leaves Inactive is visible in `status.currentRevision`. A team that wants rollback has one dial, `revisionHistoryLimit`, and it is the only field on the package spec that the comments tie to cleaning up old revisions. `ignoreCrossplaneConstraints` and `skipDependencyResolution` are per-package overrides of the version-constraint and dependency checks, and the comment on `skipDependencyResolution` warns that "Setting this value to true may have unintended consequences." The types are silent on how Active is handed from one revision to the next, so anything about the order of that handoff, or whether a failed new revision falls back to the old one, needs controller source or a test.

## Related

[[findings/provider-upgrades-leave-old-revisions-and-block-automatic-downgrades]], [[findings/crossplane-activation-policy-and-history-defaults-are-documented-for-providers-and-configurations-and-were-not-found-for-functions]], [[findings/the-crossplane-lock-resolver-never-modifies-the-lock-and-creates-only-the-first-missing-dependency]], [[decisions/let-crossplane-resolve-package-dependencies-or-pin-versions-and-skip-resolution]], [[entities/crossplane/crossplane-packages-and-scale]]
