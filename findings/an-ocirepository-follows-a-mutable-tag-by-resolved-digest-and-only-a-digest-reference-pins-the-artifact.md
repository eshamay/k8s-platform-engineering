---
title: "An OCIRepository follows a mutable tag by resolved digest, and only a digest reference pins the Artifact"
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: flux-ocirepository-docs
    hash: c82ad7bd43e8
    ingested: 2026-12-10
aliases: []
tags: [flux, source-controller, ocirepository, oci, change-detection, pinning]
confidence: high
---

# An OCIRepository follows a mutable tag by resolved digest, and only a digest reference pins the Artifact

## Observation

source-controller checks an OCIRepository on `.spec.interval`, resolves `.spec.ref` to a digest, and archives a new Artifact when that digest differs from the one it holds. The Artifact revision is the tag and digest together, `<tag>@<digest>`. The reference defaults to the `latest` tag when `.spec.ref` is absent. The `ref` subfields stack, with `semver` winning over `tag` and `digest` winning over everything. So a tag such as `latest` is followed: if someone re-pushes the tag, the next poll resolves a new digest and produces a new Artifact, with no change to the cluster object. Only `.spec.ref.digest` fixes the content. [[sources/flux-ocirepository-docs]]

A semver range is a middle position. It follows new tags that fit the range, and `semverFilter` narrows the candidate tags by regular expression. A range without a prerelease comparator skips prerelease versions, and adding a `-0` suffix includes them. A change to the spec is picked up at once, while a change in the registry waits for the next interval unless a reconcile is requested with the `reconcile.fluxcd.io/requestedAt` annotation or `flux reconcile source oci`. [[sources/flux-ocirepository-docs]]

## Why it matters

This is the OCI form of the mutable-reference problem described in [[findings/mutable-remote-references-change-what-a-commit-renders]]. A Git branch moves by commit, and an OCI tag moves by push, and in both cases the declared reference does not say which content the cluster runs. The status field does: `.status.artifact.revision` records the digest that was actually pulled, so it is the place to look for what is deployed. Tag immutability on the registry side is not covered by this source.

## Related

[[decisions/git-versus-oci-as-the-canonical-source]], [[entities/flux/flux-architecture-and-scale]], [[findings/ocirepository-signature-verification-reruns-on-a-key-or-policy-change-but-not-on-a-rotation-of-the-public-sigstore-trust-roots]]
