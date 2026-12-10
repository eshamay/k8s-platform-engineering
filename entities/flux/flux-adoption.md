---
title: "Flux: Landscape, security and adoption"
type: entity
status: active
created: 2026-11-25
updated: 2026-12-10
facet_of: "[[entities/flux]]"
sources:
  - id: research-landscape
    hash: d28204a90545
    ingested: 2026-11-25
  - id: research-gap-g1-gitops-drift-incidents
    hash: 0a1a75f3cab5
    ingested: 2026-11-26
  - id: research-gap-g1-named-adopters
    hash: 9f6a50098233
    ingested: 2026-11-26
  - id: research-gap-o1-argocd-flux-gitops
    hash: 3a5f956bbd5a
    ingested: 2026-11-26
  - id: flux-ocirepository-docs
    hash: c82ad7bd43e8
    ingested: 2026-12-10
  - id: flux-release-history
    hash: 1dc65cb45743
    ingested: 2026-12-10
  - id: flux-adopters
    hash: b8607eb07423
    ingested: 2026-12-10
  - id: giantswarm-argocd-to-flux
    hash: ef2855105a31
    ingested: 2026-12-10
---

# Flux: Landscape, security and adoption

## Position in the tooling landscape

Flux is the toolkit-style option in the delivery layer of [[concepts/tooling-landscape]]. Its documentation describes source controllers that fetch from Git, OCI, Helm repositories, and buckets, kustomize and helm controllers that apply, a notification controller, and image automation controllers, each owning a CRD, under the tagline "composable APIs, reusable Go packages for GitOps" (https://fluxcd.io/flux/components/). Akuity says Flux uses native Kubernetes RBAC with a lockdown mode, has a lower and more predictable footprint, suits air-gapped setups, relies on CI or Flagger for promotion, and gets its official UI from the Flux Operator, all from a vendor that sells Argo CD. See [[findings/landscape-comparisons-of-argo-cd-flux-port-and-kratix-come-from-vendors-with-no-independent-benchmarks]] and [[entities/tofu-controller]] for the Flux-family Terraform controller. [[sources/research-landscape]]

## Incident from the GitOps incidents dossier

Flux issue 2514 (2022) reports replicas dropping to 1 on the first reconciliation over an HPA-managed Deployment, see [[examples/flux-issue-2514-the-first-reconciliation-over-an-hpa-managed-deployment-reset-replicas-to-one]]. Source: [[sources/research-gap-g1-gitops-drift-incidents]].

## Adopters page re-read

The Flux website keeps its adopters list as three YAML data files, and on 2026-12-10 `1-flux-v2.yaml` held 127 entries, `2-flagger.yaml` held 36 and `3-flux-v1.yaml` (legacy Flux and Helm Operator, both archived) held 81. The count of 127 is the number of `name:` lines for Flux and the GitOps Toolkit controllers, and it can be reproduced from fluxcd/website at commit 8692e419ef59246141b8b83e7018c104d40eb43b. Each entry has only a name, a URL and a logo, and the page describes the list as "a selection of organisations who self-identified as using any of the Flux projects in production". It shows that an organization listed itself, and says nothing about how, at what scale or for how long it uses Flux. Some entries are vendors and consultancies rather than end users. The list gives no evidence about sharded Flux, and Morgan Stanley lists sharding as future work, see [[examples/morgan-stanley-runs-flux-across-more-than-500-clusters-with-self-service-onboarding]]. [[sources/flux-adopters]] [[sources/research-gap-g1-named-adopters]]


Giant Swarm is a named organization that says it moved from Argo CD to Flux. Its 2021-11-09 blog post says it first used Argo CD for its config management plugin support, then adopted Flux for internal use and as a managed service, and that "our multi tenancy requirements make Flux the better choice." The post gives no dates, scale or detail, it is vendor-authored, and it predates later changes to both tools, so it records one organization's 2021 choice and not a current comparison. Giant Swarm also appears in the adopters data file as a vendor entry. [[examples/giant-swarm-chose-flux-over-argo-cd-in-2021-because-of-its-multi-tenancy-requirements]] [[sources/giantswarm-argocd-to-flux]]

## Secrets, OCI verification, ignore rules, and remote clusters (o1 dossier)

kustomize-controller decrypts only SOPS and needs plaintext `metadata`, `kind` and `apiVersion`, see [[findings/flux-kustomize-controller-decrypts-only-sops-and-requires-metadata-kind-and-apiversion-to-stay-in-plaintext]]. OCIRepository verifies Cosign and Notation signatures, see [[findings/flux-verifies-cosign-and-notation-signatures-on-oci-artifacts-while-the-argo-cd-pages-read-document-no-oci-signature-verification]]. A Kustomization `.spec.ignore` rule without a target selector matches every object it manages, see [[findings/a-flux-ignore-rule-without-a-target-selector-matches-every-object-the-kustomization-manages]]. A Kustomization can target a remote cluster with `.spec.kubeConfig`, where the ConfigMap mode is recommended and secret-less, see [[findings/argo-cd-reaches-into-registered-clusters-from-a-hub-and-the-argocd-agent-pull-model-is-a-labs-project-of-unverified-maturity]]. Release cadence on 2026-11-26: v2.10.1 on 2026-11-20, v2.10.0 on 2026-10-26, v2.9.6 on 2026-10-01. The adopters data file is a list without write-ups, see [[examples/the-flux-adopters-data-file-lists-xenit-sortlist-tietoevry-nexxiot-soulcycle-and-luma-health-among-others-with-no-write-ups]]. [[sources/research-gap-o1-argocd-flux-gitops]]
The full OCIRepository text, read in the source-controller repository, adds the verification details: a Secret of `.pub` keys or keyless matching, a pinnable Sigstore trust root, a `SourceVerified` condition, and a status fingerprint that re-triggers verification when keys or the Notation trust policy change. Rotation of the public Sigstore trust anchors is not detected unless the trust root is pinned, and keyless verification does not work with `.spec.proxySecretRef`. See [[findings/ocirepository-signature-verification-reruns-on-a-key-or-policy-change-but-not-on-a-rotation-of-the-public-sigstore-trust-roots]]. Registry authentication for OCIRepository can use a pull Secret, a ServiceAccount (including a short-lived ServiceAccount token sent as a bearer token or basic-auth password), or the `aws`, `azure` and `gcp` workload identity providers. [[sources/flux-ocirepository-docs]]
The full tag list confirms those three dates, and puts every minor from v2.2.0 to v2.10.0 between 98 and 153 days apart, with API removals announced in v2.7.0, v2.8.0 and v2.9.0; see [[findings/flux-publishes-a-minor-release-every-three-to-five-months-and-removes-deprecated-apis-about-two-years-after-deprecating-them]]. [[sources/flux-release-history]]
