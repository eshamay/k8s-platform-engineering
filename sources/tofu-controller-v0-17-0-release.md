---
title: "tofu-controller v0.17.0 release"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: tofu-controller-v0-17-0-release
    hash: af7080c3e9dd
    ingested: 2026-12-10
aliases: []
tags: [tofu-controller, release, opentofu, terraform, flux, v1alpha2]
---

# tofu-controller v0.17.0 release

> [!NOTE]
> **Raw file:** `raw/tofu-controller-v0-17-0-release` (staged on 2026-12-10 from https://github.com/flux-iac/tofu-controller/releases/tag/v0.17.0)<br>
> **Raw content:** The release body is only a changelog link and three image tags. The release was published 2026-11-16T10:00:12Z and is not a prerelease.<br>
> **Files read at tag v0.17.0 (read-only `gh api` lookups, not part of the raw file):** `CHANGELOG.md`, `go.mod`, `runner.Dockerfile`, `runner-base.Dockerfile`, `Makefile` and `README.md`, all under https://github.com/flux-iac/tofu-controller/blob/v0.17.0/. A tree listing of the tag shows no compatibility table and no `TF_VERSION` setting.<br>
> **Caveat:** The runner Dockerfile gives a default build argument, not a statement of what the project supports. No file at the tag states a supported Flux version.

## Summary

The release body names the changelog and publishes three images: the controller, the runner and a runner base. The changelog at the tag carries the substance. It lists three breaking changes: the `v1alpha1` API is removed so the Terraform CRD defines only `v1alpha2`, the runner and controller must run the same version because the gRPC contract between them changed, and error messages no longer start with `rpc error: code = ... desc =`. It also lists behaviour changes, including that deleting a suspended Terraform no longer runs destroy and that Ready waits for health checks when `writeOutputsToSecret` is set.

For the version pairing, the files at the tag show the following. The runner image adds an OpenTofu binary on top of the base image, with a default of OpenTofu 1.12.1 (`ARG TOFU_VERSION=1.12.1` in `runner.Dockerfile`), and no Terraform 1.5.7 pin appears in the Dockerfiles. The module requires `github.com/fluxcd/source-controller/api` v1.10.1 and `github.com/hashicorp/terraform-exec` v0.26.0, and the Makefile downloads Flux source-controller CRDs from v1.7.4 for tests. None of these files states which Flux release the controller pairs with, and the README has no compatibility table, so that pairing is not stated at the tag.

## Key claims

- Release date and status: `published_at: 2026-11-16T10:00:12Z` and `prerelease: false`. Locator: raw file header.
- The release body links to the changelog: "[v0.17.0 changelog](https://github.com/flux-iac/tofu-controller/blob/v0.17.0/CHANGELOG.md)". Locator: raw file, "Changelog".
- Three images are published: "`ghcr.io/flux-iac/tofu-controller:v0.17.0`", "`ghcr.io/flux-iac/tf-runner:v0.17.0`" and "`ghcr.io/flux-iac/tf-runner:v0.17.0-base`". Locator: raw file, "Container images".
- Architectures: "Supported architectures: `linux/amd64`, `linux/arm64` and `linux/arm/v7`." Locator: raw file, last line.
- The changelog lists the `v1alpha1` removal as a breaking change (PR 1941): the Terraform CRD defines only `v1alpha2`, stale `v1alpha1` managedFields must be reset or server-side apply fails, and `v1alpha1` must be cleared from the CRD's `status.storedVersions` or the CRD update is rejected. Locator: `CHANGELOG.md` at v0.17.0, "Breaking changes", first item.
- The changelog tells users with a floating HelmRelease range such as `>=0.16.6` to pin to `0.16.x` until the removal steps are done. Locator: `CHANGELOG.md` at v0.17.0, "Breaking changes", first item.
- The runner and controller must run the same version because the gRPC contract changed (PR 1917), and custom runner images built on an older `tf-runner` base must be rebuilt from v0.17.0. Locator: `CHANGELOG.md` at v0.17.0, "Breaking changes", second item.
- Behaviour changes in PR 1913: deleting a suspended Terraform no longer runs destroy even with `destroyResourcesOnDeletion: true` (a `DestroySkipped` event is emitted), Ready waits for health checks when `writeOutputsToSecret` is set, and drift no longer counts toward `RetryLimitReached`. Locator: `CHANGELOG.md` at v0.17.0, "Behaviour changes".
- Other changes in the release list: `ExternalArtifact` as a Terraform source (PR 1901) and `topologySpreadConstraints` on runner pods (PR 1936). Locator: `CHANGELOG.md` at v0.17.0, "What's Changed".
- The runner image copies a `tofu` binary into the runner base, with default `ARG TOFU_VERSION=1.12.1`, taken from the `ghcr.io/opentofu/opentofu` minimal image. Locator: `runner.Dockerfile` at v0.17.0.
- The runner base is Alpine 3.23 with the `tf-runner` binary built with Go 1.27.3. Locator: `runner-base.Dockerfile` at v0.17.0.
- Flux and Terraform library requirements in the module: `github.com/fluxcd/source-controller/api v1.10.1`, `github.com/fluxcd/pkg/runtime v0.122.0`, `github.com/hashicorp/terraform-exec v0.26.0`, `sigs.k8s.io/controller-runtime v0.25.2` and `k8s.io/api v0.37.2`. Locator: `go.mod` at v0.17.0, first `require` block.
- The Makefile downloads Flux source-controller CRDs for tests from `SOURCE_VER ?= v1.7.4`, which differs from the Go API module version. Locator: `Makefile` at v0.17.0, `SOURCE_VER` and `download-crd-deps`.
- The README describes the controller as one that reconciles OpenTofu and Terraform resources for Flux and has no version compatibility table. Locator: `README.md` at v0.17.0.
- No supported Flux release is stated in any of the files read. Locator: absence across `CHANGELOG.md`, `go.mod`, `Makefile`, `README.md` and the Dockerfiles at v0.17.0.
