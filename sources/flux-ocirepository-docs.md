---
title: "Source: Flux source-controller docs, OCIRepository v1 API"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: flux-ocirepository-docs
    hash: c82ad7bd43e8
    ingested: 2026-12-10
aliases: [flux-ocirepository-docs]
tags: [flux, source-controller, ocirepository, oci, cosign, notation, supply-chain]
confidence: high
---

> [!NOTE]
> Raw file: `raw/flux-ocirepository-docs`, the source-controller spec page https://github.com/fluxcd/source-controller/blob/main/docs/spec/v1/ocirepositories.md, read at commit 3d5214d0b48a3f8f17e5c8afb7aa5e541b888317 and fetched 2026-12-10 through `gh api`.<br>
> The older path in the fluxcd/website repository returned 404. The spec now lives in the controller repository, so this is the first full read of the OCIRepository text. Earlier dossiers quoted fragments of it.<br>
> The page describes the `OCIRepository` object and its Artifact. It does not show how a Kustomization or HelmRelease consumes the Artifact; that part of the question is not answered here.

## Citation

"OCI Repositories", Flux source-controller documentation, `docs/spec/v1/ocirepositories.md`. https://github.com/fluxcd/source-controller/blob/main/docs/spec/v1/ocirepositories.md

## Summary

An OCIRepository tells source-controller to watch one OCI repository and turn what it finds into an Artifact, a `.tar.gz` held in the controller's own storage and served in-cluster over HTTP. The controller polls on a required `.spec.interval`, resolves the `.spec.ref` to a digest, and archives a new Artifact only when the resolved digest differs from the one it already holds. The Artifact revision is the tag plus the digest, written `<tag>@<digest>`. Changes to the spec itself are handled at once, outside the interval, and an annotation or `flux reconcile source oci` forces a pull early.

`.spec.ref` takes a `tag`, a `semver` range with an optional `semverFilter` regular expression, or a `digest`, with later fields in that order winning, and it defaults to the `latest` tag. By default the controller extracts the first layer of the artifact. `.spec.layerSelector` picks a layer by media type (a Helm chart layer is the documented example) and can either extract it or copy the tarball unchanged. The selected layer must be gzip-compressed tar.

Authentication has several routes. The `generic` provider covers public repositories, an `imagePullSecrets`-format Secret named by `.spec.secretRef`, and a ServiceAccount, including a short-lived Kubernetes ServiceAccount token sent as a bearer token or as the basic-auth password when the ServiceAccount carries the `credential.auth.fluxcd.io/*` annotations. The `aws`, `azure` and `gcp` providers use the cloud workload identity attached to the source-controller ServiceAccount or node. Mutual TLS comes from `.spec.certSecretRef`, a proxy from `.spec.proxySecretRef`, and `.spec.insecure` permits plain HTTP registries and defaults to `false`.

`.spec.verify` turns on signature verification with `cosign` or `notation`. Cosign can use a Secret of public keys (each file must end in `.pub`, and the controller tries each key in turn) or keyless verification against the Fulcio root CA and the public Rekor instance, narrowed by `matchOIDCIdentity` issuer and subject regular expressions that are ORed together. A `trustedRootSecretRef` pins a Sigstore `trusted_root.json` for self-hosted Sigstore. The page says that rotation of the public Sigstore trust anchors is not detected unless the trust root is pinned this way. Notation uses a Secret holding CA certificates and a `trustpolicy.json`. Success sets `SourceVerified: True`. Failure sets `SourceVerified: False` with reason `VerificationError`, and the controller retries with exponential backoff. The status also carries a fingerprint of the verification material so that a key or policy change re-triggers verification of the current revision.

Findings from this source: [[findings/an-ocirepository-follows-a-mutable-tag-by-resolved-digest-and-only-a-digest-reference-pins-the-artifact]] and [[findings/ocirepository-signature-verification-reruns-on-a-key-or-policy-change-but-not-on-a-rotation-of-the-public-sigstore-trust-roots]].

## Key claims

- "The `OCIRepository` API defines a Source to produce an Artifact for an OCI" — opening paragraph (the sentence ends "repository." on the next line)
- "When the current OCIRepository digest differs from the latest fetched" — Example, bullet list (the sentence continues "digest, a new Artifact is archived.")
- "The `.status.artifact.revision` holds the tag and SHA256 digest of the upstream OCI artifact." — OCIRepository Status, Artifact
- "the spec), this is handled instantly outside the interval window." — Interval (continuing "If the `.metadata.generation` of a resource changes (due to e.g. a change to")
- "This field takes precedence over [`.tag`](#tag-example)." — Reference, SemVer example
- "This field takes precedence over all other fields." — Reference, Digest example
- "If not specified, the controller will extract the first layer found in the artifact." — Layer selector
- "If the layer selector matches more than one layer, the first layer matching the specified media type will be used." — Layer selector
- "If you do not specify `.spec.provider`, it defaults to `generic`." — Provider
- "The credential annotations cannot be combined with `imagePullSecrets`." — Service Account reference, Generic provider ServiceAccount tokens
- "`.spec.proxySecretRef.name` takes precedence over all environment variables." — Proxy secret reference. The warning that follows says Cosign keyless verification is not supported for this API with a `proxySecretRef`; the controller sends the keyless-verification requests without the object-level proxy settings.
- "- `.provider`, to specify the verification provider. The supported options are `cosign` and `notation` at present." — Verification
- "Flux will loop over the public keys and use them to verify an artifact's signature." — Verification, Cosign, Public keys verification
- "This allows for older artifacts to be valid as long as the right key is in the secret." — Verification, Cosign, Public keys verification
- "so verification is retried only when the artifact revision or the spec changes." — Verification, Cosign, Keyless verification (continuing "When no `.spec.verify.trustedRootSecretRef` is set, the `SourceVerified` condition is not re-evaluated on a trust root change,")
- "To track a specific trust root, pin it with `.spec.verify.trustedRootSecretRef`." — Verification, Cosign, Keyless verification
- "The source-controller reports a fingerprint of the verification material it used" — Source Verification Fingerprint (the section goes on to say the fingerprint detects a change such as a key rotation and does not depend on Secret names)
- "`reason: VerificationError`" — Failed OCIRepository, the `SourceVerified: False` condition
- "The default value is `false`," — Insecure, on `.spec.insecure` for HTTP registries (the section is wrapped across lines)
- "Proxying can also be configured in the source-controller Deployment directly by" — Proxy secret reference (environment variables such as `HTTPS_PROXY`)

## Open questions

- The page does not say how a Kustomization or a HelmRelease consumes the Artifact, beyond the layer-selector example for a Helm chart media type and the in-cluster `.status.artifact.url`. See [[entities/flux/flux-architecture-and-scale]] for the source-controller storage and serving model from earlier sources.
- The Artifact is held in source-controller storage, so the page says nothing about registry rate limits, which stays open in [[decisions/git-versus-oci-as-the-canonical-source]].
- The page has two small wording slips (a failure paragraph names GitRepository, and a wait example uses `gitrepository`). They do not change the behavior described.
