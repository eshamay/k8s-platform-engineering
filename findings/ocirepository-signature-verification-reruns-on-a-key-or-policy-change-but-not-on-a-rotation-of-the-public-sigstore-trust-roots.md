---
title: "OCIRepository signature verification reruns on a key or policy change but not on a rotation of the public Sigstore trust roots"
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: flux-ocirepository-docs
    hash: c82ad7bd43e8
    ingested: 2026-12-10
aliases: []
tags: [flux, source-controller, ocirepository, cosign, notation, sigstore, supply-chain]
confidence: high
---

# OCIRepository signature verification reruns on a key or policy change but not on a rotation of the public Sigstore trust roots

## Observation

`.spec.verify` selects `cosign` or `notation` as the provider. Cosign takes either a Secret of `.pub` keys or, with no `secretRef`, keyless verification against the Fulcio root CA and the Rekor instance at rekor.sigstore.dev, optionally limited by `matchOIDCIdentity` issuer and subject patterns (ORed together). Notation takes a Secret with CA certificates and a `trustpolicy.json`. The controller tries each key or certificate in the Secret, so an older artifact stays valid while its signing key remains in the Secret. The result is a `SourceVerified` condition, `True` on success and `False` with reason `VerificationError` on failure. A failing object keeps retrying with exponential backoff. [[sources/flux-ocirepository-docs]]

Re-verification is triggered in three ways. A new artifact revision or a spec change triggers it. A change in the verification material triggers it too: the status carries `.status.sourceVerificationFingerprint`, derived from the referenced Secrets and independent of their names, so a key rotation or trust-policy edit makes the controller verify the current revision again. Rotation of the public Sigstore trust anchors (Fulcio, Rekor, CT log and TSA keys) does not trigger it. With no `trustedRootSecretRef`, the page says verification is retried only when the revision or spec changes. Pinning a `trusted_root.json` through `.spec.verify.trustedRootSecretRef` makes the trust root part of what is tracked, and it is also the route for a self-hosted Rekor and Fulcio. [[sources/flux-ocirepository-docs]]

## Limits stated on the page

Keyless verification is not supported together with `.spec.proxySecretRef`. With one set, the controller sends the keyless requests without the object-level proxy, so a proxied cluster must configure the proxy through the controller's `HTTPS_PROXY` and similar environment variables. Verification is also a per-object setting, so an OCIRepository without `.spec.verify` pulls unsigned content without complaint. [[sources/flux-ocirepository-docs]]

## Related

[[findings/flux-verifies-cosign-and-notation-signatures-on-oci-artifacts-while-the-argo-cd-pages-read-document-no-oci-signature-verification]], [[examples/flux-d2-gitless-gitops-fleet-with-signed-oci-artifacts]], [[findings/an-ocirepository-follows-a-mutable-tag-by-resolved-digest-and-only-a-digest-reference-pins-the-artifact]], [[entities/flux/flux-adoption]]
