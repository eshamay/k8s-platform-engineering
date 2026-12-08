---
title: "Flux: Landscape, security and adoption"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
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
---

# Flux: Landscape, security and adoption

## Position in the tooling landscape

Flux is the toolkit-style option in the delivery layer of [concepts/tooling-landscape](../../concepts/tooling-landscape.md). Its documentation describes source controllers that fetch from Git, OCI, Helm repositories, and buckets, kustomize and helm controllers that apply, a notification controller, and image automation controllers, each owning a CRD, under the tagline "composable APIs, reusable Go packages for GitOps" (https://fluxcd.io/flux/components/). Akuity says Flux uses native Kubernetes RBAC with a lockdown mode, has a lower and more predictable footprint, suits air-gapped setups, relies on CI or Flagger for promotion, and gets its official UI from the Flux Operator, all from a vendor that sells Argo CD. See [findings/landscape-comparisons-of-argo-cd-flux-port-and-kratix-come-from-vendors-with-no-independent-benchmarks](../../findings/landscape-comparisons-of-argo-cd-flux-port-and-kratix-come-from-vendors-with-no-independent-benchmarks.md) and [entities/tofu-controller](../tofu-controller.md) for the Flux-family Terraform controller. [sources/research-landscape](../../sources/research-landscape.md)

## Incident from the GitOps incidents dossier

Flux issue 2514 (2022) reports replicas dropping to 1 on the first reconciliation over an HPA-managed Deployment, see [examples/flux-issue-2514-the-first-reconciliation-over-an-hpa-managed-deployment-reset-replicas-to-one](../../examples/flux-issue-2514-the-first-reconciliation-over-an-hpa-managed-deployment-reset-replicas-to-one.md). Source: [sources/research-gap-g1-gitops-drift-incidents](../../sources/research-gap-g1-gitops-drift-incidents.md).

## Adopters page re-read

Correction note: the adopters sentence above says the page lists more than 200 organizations. The 2026-11-26 dossier read the data file `1-flux-v2.yaml` and counted 127 `name:` lines, a few of which may not be companies, and the page front matter calls the list "a selection of organisations who self-identified as using any of the Flux projects in production". The earlier figure was not reproduced from that file, so treat it as unverified. The dossier also found that Morgan Stanley lists sharding as future work and that no organization was found running sharded Flux. See [examples/morgan-stanley-runs-flux-across-more-than-500-clusters-with-self-service-onboarding](../../examples/morgan-stanley-runs-flux-across-more-than-500-clusters-with-self-service-onboarding.md). [sources/research-gap-g1-named-adopters](../../sources/research-gap-g1-named-adopters.md)

## Secrets, OCI verification, ignore rules, and remote clusters (o1 dossier)

kustomize-controller decrypts only SOPS and needs plaintext `metadata`, `kind` and `apiVersion`, see [findings/flux-kustomize-controller-decrypts-only-sops-and-requires-metadata-kind-and-apiversion-to-stay-in-plaintext](../../findings/flux-kustomize-controller-decrypts-only-sops-and-requires-metadata-kind-and-apiversion-to-stay-in-plaintext.md). OCIRepository verifies Cosign and Notation signatures, see [findings/flux-verifies-cosign-and-notation-signatures-on-oci-artifacts-while-the-argo-cd-pages-read-document-no-oci-signature-verification](../../findings/flux-verifies-cosign-and-notation-signatures-on-oci-artifacts-while-the-argo-cd-pages-read-document-no-oci-signature-verification.md). A Kustomization `.spec.ignore` rule without a target selector matches every object it manages, see [findings/a-flux-ignore-rule-without-a-target-selector-matches-every-object-the-kustomization-manages](../../findings/a-flux-ignore-rule-without-a-target-selector-matches-every-object-the-kustomization-manages.md). A Kustomization can target a remote cluster with `.spec.kubeConfig`, where the ConfigMap mode is recommended and secret-less, see [findings/argo-cd-reaches-into-registered-clusters-from-a-hub-and-the-argocd-agent-pull-model-is-a-labs-project-of-unverified-maturity](../../findings/argo-cd-reaches-into-registered-clusters-from-a-hub-and-the-argocd-agent-pull-model-is-a-labs-project-of-unverified-maturity.md). Release cadence on 2026-11-26: v2.10.1 on 2026-11-20, v2.10.0 on 2026-10-26, v2.9.6 on 2026-10-01. The adopters data file is a list without write-ups, see [examples/the-flux-adopters-data-file-lists-xenit-sortlist-tietoevry-nexxiot-soulcycle-and-luma-health-among-others-with-no-write-ups](../../examples/the-flux-adopters-data-file-lists-xenit-sortlist-tietoevry-nexxiot-soulcycle-and-luma-health-among-others-with-no-write-ups.md). [sources/research-gap-o1-argocd-flux-gitops](../../sources/research-gap-o1-argocd-flux-gitops.md)
