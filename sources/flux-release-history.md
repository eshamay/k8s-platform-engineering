---
title: "Flux (fluxcd/flux2) release history and minor-release notes"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: flux-release-history
    hash: 1dc65cb45743
    ingested: 2026-12-10
aliases: []
tags: [flux, release-history, release-cadence, api-graduation, deprecation, github-releases]
---

# Flux (fluxcd/flux2) release history and minor-release notes

> [!NOTE]
> **Raw file:** `raw/flux-release-history` (staged from https://github.com/fluxcd/flux2/releases through the releases API on 2026-12-10)<br>
> **Kind:** Tag, date and prerelease list for all 218 fluxcd/flux2 releases, plus full release notes for minors v2.4.0 to v2.10.0. Notes for v2.3.0 and older minors were cut for size, but their tags and dates are in the list.<br>
> **Extra lookup:** The v2.2.0 release body was read separately at https://github.com/fluxcd/flux2/releases/tag/v2.2.0 (`gh api repos/fluxcd/flux2/releases/tags/v2.2.0`) to settle the drift-detection claim. It is not part of the raw file.<br>
> **Caveat:** fluxcd/flux2 has no CHANGELOG file. The list gives publish times of GitHub releases, which can differ from tag commit dates.

## Summary

The list shows 218 releases from v0.0.1-alpha.1 (2020-05-06) to v2.10.1 (2026-11-20), none flagged as prereleases. Since v2.2.0 (2023-12-12) a new minor has arrived every 98 to 153 days, about four months on average, with patch releases between them. The minor notes show a steady pattern: each minor adds features to existing APIs, promotes one or two APIs to a stable version, and removes APIs that were deprecated earlier, with the removal announced in the Upgrade procedure section.

## Key claims

- The first release is "v0.0.1-alpha.1	2020-05-06T11:31:50Z	false" and the latest is "v2.10.1	2026-11-20T13:08:41Z	false". The list has 218 rows.
- Minor release dates, with days since the previous minor: v2.2.0 on 2023-12-12; v2.3.0 on 2024-05-13 (153 days); v2.4.0 on 2024-09-30 (140); v2.5.0 on 2025-02-20 (143); v2.6.0 on 2025-05-29 (98); v2.7.0 on 2025-09-30 (124); v2.8.0 on 2026-02-24 (147); v2.9.0 on 2026-06-30 (126); v2.10.0 on 2026-10-26 (118). The day counts are computed from the tag list. Locator: section 1.
- v2.0.0 was published on 2023-07-05 after five release candidates from 2023-04-06 ("v2.0.0-rc.1	2023-04-06T11:58:32Z	false"), and v2.1.0 followed on 2023-08-24. Locator: section 1.
- The notes of every minor from v2.4.0 to v2.10.0 state the support window: "Note that the Flux project offers support only for the latest three minor versions of Kubernetes."
- v2.4.0: "kind was promoted from v1beta2 to v1 (GA)." for `Bucket` and "The v1 API is backwards compatible with v1beta2." The `GitRepository` v1 API gained `.spec.provider` for OIDC authentication, with only `azure` supported. The `OCIRepository` v1beta2 API gained `.spec.proxySecretRef`. Locator: v2.4.0 notes, "API changes".
- v2.5.0: "There are no new API versions in this release, so no changes are required in the YAML manifests containing Flux resources." Features include GitHub App authentication, "Custom Health Checks using CEL (`Kustomization` API)" and "Fine-grained control of garbage collection (`Kustomization` API)".
- v2.6.0: "General availability release for the Flux OCI Artifacts APIs and `flux artifact` commands". The upgrade steps tell users to set `apiVersion: source.toolkit.fluxcd.io/v1` on `OCIRepository` resources and add the annotation `api.fluxcd.io/upgrade: "v2.6.0"`. "It is advised to not delay this procedure as the deprecated versions will be removed after 6 months." The release adds a "`WaitForTermination` deletion policy (Kustomization)" and "Support for sparse checkout (GitRepository)".
- v2.7.0: "General availability release of the Image Automation APIs (`ImagePolicy`, `ImageRepository`, `ImageUpdateAutomation`)". It also adds "Support for 3rd-party source controllers (`ExternalArtifact`)", "Support for source composition and decomposition patterns (`ArtifactGenerator`)" and the "`CancelHealthCheckOnNewRevision` feature gate (kustomize-controller)".
- v2.7.0 removes old APIs: "The Flux APIs `v1beta1` and `v2beta1` (deprecated in 2023) have reached end-of-life and have been removed from the CRDs." and "Unless you are using [Flux Operator](https://github.com/controlplaneio-fluxcd/flux-operator) to deploy the Flux controllers, you must run the `flux migrate` command on clusters before upgrading."
- v2.8.0: "The Flux APIs `v1beta2` and `v2beta2` (deprecated in 2024) have reached end-of-life and have been removed from the CRDs." Features include "Helm v4 support, including server-side apply and kstatus-based health checking (`HelmRelease`)", "Readiness evaluation of Helm-managed objects with CEL expressions (`HelmRelease`)", "Custom SSA apply stages for ordering resource application in kustomize-controller (`Kustomization`)" and "Reduced the mean time to recovery of Flux-managed applications via `CancelHealthCheckOnNewRevision` feature gate (`Kustomization`, `HelmRelease`)".
- v2.9.0: "The Flux APIs `image.toolkit.fluxcd.io/v1beta2` and `notification.toolkit.fluxcd.io/v1beta2` have reached end-of-life and have been removed from the CRDs." Features include "Server-Side Apply field ignore rules for fine-grained drift control (`Kustomization`)", "Helm post-render strategies, including chart hooks support (`HelmRelease`)" and "Secret-less, OIDC-secured webhook Receivers (`Receiver`)".
- v2.10.0: "Notification `Event`, `Alert` and `Provider` APIs promoted to `v1`", "`OCIRepository` as a chart source for `HelmRelease`" and "Object identity is generally available; the `ObjectLevelWorkloadIdentity` feature gate is retired".
- v2.10.0 lists breaking changes: "Object identity is always enabled and the default Flux RBAC no longer grants the `create` verb on the `serviceaccounts/token` resource." and "The Flux artifact storage backend is now the default for the `ImageRepository` tag database. Switching the gate wipes the local tag database, so the first reconciliation after the upgrade rescans every `ImageRepository`."
- v2.10.0 also lists "`--override-manager-before-dry-run` (`Kustomization`)" among its features. The release notes mention sharding only in the shared OpenShift paragraph about Flux Operator, so no minor from v2.4.0 to v2.10.0 announces a sharding change.
- v2.2.0 (read from https://github.com/fluxcd/flux2/releases/tag/v2.2.0, published 2023-12-12; text is outside the raw file, so paraphrased): the Highlights say the helm-controller gains the ability to enable drift detection on a per-object basis, and the "HelmRelease v2beta2" section lists, as new fields, drift detection and correction enabled per release with `.spec.driftDetection.mode` and ignoring specific fields with `.spec.driftDetection.ignore`.
- The same v2.2.0 notes (same URL, paraphrased) promote `HelmRelease` from v2beta1 to v2beta2, call v2beta1 deprecated with removal in a future release, and say deprecated versions will be removed after 6 months. The v2beta1 removal then shipped in v2.7.0 (2025-09-30), which is about 21 months after v2.2.0, so the "6 months" figure was not kept in practice. The v2.2.0 notes do not say that drift detection was previously a controller-wide feature gate.

## Wiki pages built from this source

[[findings/flux-publishes-a-minor-release-every-three-to-five-months-and-removes-deprecated-apis-about-two-years-after-deprecating-them]], [[entities/flux/flux-reconciliation]], [[entities/flux/flux-adoption]], [[sources/research-gap-b1-recheck-flux-k8s]]
