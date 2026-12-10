---
title: "Crossplane package API types: revision_types.go and package_types.go"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: crossplane-package-revision-types
    hash: 7badf81a84d8
    ingested: 2026-12-10
aliases: []
tags: [crossplane, packages, revision, activation-policy, history-limit, upgrade, source-code]
---

# Crossplane package API types: revision_types.go and package_types.go

> [!NOTE]
> **Raw file:** `raw/crossplane-package-revision-types.md` (sha256 prefix 7badf81a84d8)<br>
> **Kind:** Go API type definitions from https://github.com/crossplane/crossplane/blob/main/apis/pkg/v1/revision_types.go and `apis/pkg/v1/package_types.go`, at commit 179431d8eb1c066089fd48c26c569640c68d01ab (the last commit touching the path), fetched 2026-12-10. The old path `apis/pkg/v1/revision.go` returns 404.<br>
> **Extra lookup, not in the raw file:** `apis/pkg/v1/function_types.go` at the same commit (read with `gh api`, 2026-12-10), cited below as `function_types.go`. It shows that `FunctionSpec` embeds `PackageSpec` and `FunctionRevisionSpec` embeds `PackageRevisionSpec`.<br>
> **Locators:** `raw:N` is a line number in the raw file. The file holds type definitions and field doc comments only, so it says what the fields mean and nothing about controller code.

## Summary

The two files define the API objects behind Crossplane's package manager. `PackageSpec` is the user-facing spec of a package (what you apply to install a Provider, Configuration, or Function), and `PackageRevisionSpec` is the spec of the revision objects the package manager creates from it. The split is clear in the field comments. Policy fields that govern change over time, `revisionActivationPolicy` and `revisionHistoryLimit`, exist only on the package. The per-revision object carries `desiredState` (Active or Inactive) and a `revision` number, and its comment ties that number to garbage collection against the parent's history limit.

The types do not describe how a controller moves from one revision to the next. They state what each field is for, the defaults, and what the status fields report, and the wiki's account of an upgrade stays within that.

## Key claims

- The desired state of a revision has two values: "DesiredState of the PackageRevision. Can be either Active or Inactive." (`raw:42`). The constants are `PackageRevisionActive` and `PackageRevisionInactive` (`raw:34-37`).
- The activation policy is a field of the package, not of the revision: "update from one revision to the next. Options are Automatic or Manual." (`raw:165`), with the preceding comment line "RevisionActivationPolicy specifies how the package controller should" (`raw:164`) and "Default is Automatic." (`raw:166`).
- The history limit is also a package field: "RevisionHistoryLimit dictates how the package controller cleans up old" inactive package revisions (`raw:171-172`), with "Defaults to 1. Can be disabled by explicitly setting to 0." (`raw:173`).
- Each revision carries a number that ties it to the parent's history limit: "Revision number. Indicates when the revision will be garbage collected" based on the parent's RevisionHistoryLimit (`raw:62-63`).
- Pull policy is on both objects, defaults to IfNotPresent, and also covers images the package pulls: "PackagePullPolicy defines the pull policy for the package. It is also" applied to any images pulled for the package, such as a provider's controller image (`raw:54-56`). The package-level comment is shorter and gives the same default (`raw:183-184`).
- Crossplane version constraints can be bypassed per package: "IgnoreCrossplaneConstraints indicates to the package manager whether to" honor Crossplane version constraints specified by the package (`raw:66-67`, default false at `raw:68`; the same field is at `raw:189-191`).
- Dependency resolution can be skipped, with a warning in the comment: "SkipDependencyResolution indicates to the package manager whether to skip" resolving dependencies for a package (`raw:73`), and "unintended consequences." (`raw:76`). Default is false (`raw:77`).
- A package may have no `package` value when revisions are managed elsewhere: "when revisions are managed externally, in which case the package manager" will not manage revisions for the package, but will propagate the status of any externally-managed revisions (`raw:158-159`).
- The package status names the newest revision whether or not it is active: "CurrentRevision is the name of the current package revision. It will" (`raw:219`) "reflect the most up to date revision, whether it has been activated or" not (`raw:220-221`).
- The package status records the last source used, which gates update checks under IfNotPresent: "CurrentIdentifier is the most recent package source that was used to" produce a revision (`raw:224-225`), and "packagePullPolicy is set to IfNotPresent. Manually removing this field" will cause the package manager to check that the current revision is correct for the given package source (`raw:227-229`).
- The revision status reports dependency counts as three integers, `FoundDependencies`, `InstalledDependencies` and `InvalidDependencies` (`raw:102-104`), plus conditions (`raw:96`), owned-object references (`raw:98-99`) and capabilities: "Capabilities of this package. Capabilities are opaque strings that" may be meaningful to package consumers (`raw:115-116`).
- Image configs can change what is installed: "ResolvedPackage is the name of the package that was installed. It may be" (`raw:110`) "different from spec.image if the package path was rewritten using an" image config (`raw:111-112`). The recorded reasons are SetImagePullSecret, VerifyImage, RewriteImage and ConfigureRuntime (`raw:257-266`).
- Functions use the same package and revision specs. `FunctionSpec` embeds `PackageSpec` inline and `FunctionRevisionSpec` embeds `PackageRevisionSpec` inline (`function_types.go`, `FunctionSpec` and `FunctionRevisionSpec` definitions; not in the raw file). The `FunctionRevision` comment says Crossplane creates the revisions and that they should not be edited directly (`function_types.go`, `FunctionRevision` doc comment).
