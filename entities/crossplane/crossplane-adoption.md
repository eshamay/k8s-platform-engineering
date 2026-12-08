---
title: "Crossplane: Adoption and integrations"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/crossplane]]"
sources:
  - id: medium-terraform-opentofu-crossplane
    hash: 13ec64862460
    ingested: 2026-11-26
  - id: research-gitops-pull-based-delivery
    hash: 335ba8f50b2b
    ingested: 2026-11-25
  - id: research-crossplane-deep-dive
    hash: 44034359219f
    ingested: 2026-11-25
  - id: research-landscape
    hash: d28204a90545
    ingested: 2026-11-25
  - id: research-gap-g1-named-adopters
    hash: 9f6a50098233
    ingested: 2026-11-26
  - id: research-gap-o3-gitops-provider-managed
    hash: 55252dbb507a
    ingested: 2026-11-26
  - id: research-gap-o4-config-connector-ack
    hash: c0d708f1d445
    ingested: 2026-11-26
---

# Crossplane: Adoption and integrations

## Hosting Crossplane under a GitOps agent

Crossplane's own guide for Argo CD requires annotation-based resource tracking, custom Lua health checks for `crossplane.io` and `upbound.io` resources, exclusion of `ProviderConfigUsage` objects, and a client QPS of 300 because of the many CRDs. A generic GitOps agent does not understand custom-resource health unless told. [sources/research-gitops-pull-based-delivery](../../sources/research-gitops-pull-based-delivery.md) See [examples/crossplane-resources-hosted-by-argo-cd](../../examples/crossplane-resources-hosted-by-argo-cd.md) and [findings/generic-gitops-agents-cannot-judge-custom-resource-health](../../findings/generic-gitops-agents-cannot-judge-custom-resource-health.md).

## Adoption patterns, costs, and alternatives

The best-documented adopter pattern is self-service through Git and a GitOps agent, see [examples/jfrog-delivers-self-service-cloud-environments-through-jenkins-git-argo-cd-and-crossplane](../../examples/jfrog-delivers-self-service-cloud-environments-through-jenkins-git-argo-cd-and-crossplane.md). The costs named by critics and by the project itself are a hosting cluster, Kubernetes skills, and platform-team-owned abstractions, see [findings/crossplane-adoption-needs-a-hosting-cluster-kubernetes-skills-and-platform-team-owned-abstractions](../../findings/crossplane-adoption-needs-a-hosting-cluster-kubernetes-skills-and-platform-team-owned-abstractions.md), [findings/oversized-compositions-and-cloud-shaped-apis-make-platform-apis-hard-to-use](../../findings/oversized-compositions-and-cloud-shaped-apis-make-platform-apis-hard-to-use.md), and the historical [findings/early-crossplane-evaluations-reported-sparse-docs-alpha-apis-and-hard-multi-layer-troubleshooting](../../findings/early-crossplane-evaluations-reported-sparse-docs-alpha-apis-and-hard-multi-layer-troubleshooting.md). Design choices are in [decisions/run-one-crossplane-control-plane-or-several-domain-scoped-ones](../../decisions/run-one-crossplane-control-plane-or-several-domain-scoped-ones.md). The contrast with imperative infrastructure as code is in [comparisons/crossplane-versus-terraform-reconciliation-versus-plan-and-apply](../../comparisons/crossplane-versus-terraform-reconciliation-versus-plan-and-apply.md) and [entities/terraform](../terraform.md). Scale pressure from large provider packages is explained in an Upbound engineering post, see [findings/one-crd-per-external-resource-type-overloads-api-server-discovery-and-openapi-computation](../../findings/one-crd-per-external-resource-type-overloads-api-server-discovery-and-openapi-computation.md). Package dependency resolution, activation policy behavior, and Operations maturity remain open in [open-knowledge-gaps](../../open-knowledge-gaps.md). [sources/research-crossplane-deep-dive](../../sources/research-crossplane-deep-dive.md)

## Position in the tooling landscape

Crossplane is the multi-cloud member of the provisioning layer in [concepts/tooling-landscape](../../concepts/tooling-landscape.md). The overview describes it as a framework to "build control planes to manage your cloud native software," with providers packaging managed resources, Compositions running function pipelines in YAML, Python, Go, or KCL, XRDs defining the new API, and Operations running pipelines to completion for tasks such as certificate checks. It positions Crossplane against Kubebuilder, where you write the controller, and against cloud CLIs, which are not declarative (https://docs.crossplane.io/latest/whats-crossplane/). The self-reported adopters list adds SAP at 100 or more KRM-based control planes as of February 2024, Stone Payments across several clouds and SaaS, and Akamai's provider-ceph at up to 200,000 managed resources, see [examples/rtl-nederland-provisions-whole-kubernetes-clusters-with-crossplane-which-overlaps-with-cluster-api](../../examples/rtl-nederland-provisions-whole-kubernetes-clusters-with-crossplane-which-overlaps-with-cluster-api.md). [sources/research-landscape](../../sources/research-landscape.md)

## Adopters file re-read

The ADOPTERS file held 87 linked rows at the 2026-11-26 read, all self-reported and unaudited, with numbers for about eight entries. See [examples/crossplane-adopters-report-managed-resource-counts-from-thousands-to-two-hundred-thousand](../../examples/crossplane-adopters-report-managed-resource-counts-from-thousands-to-two-hundred-thousand.md). [sources/research-gap-g1-named-adopters](../../sources/research-gap-g1-named-adopters.md)

## Composing ACK or Config Connector objects (o3 dossier)

`function-auto-ready` (v0.7.4) treats a non-built-in composed resource as ready only with `type: Ready`, `status: True`, which ACK defines and Config Connector reports, but no worked example or first-party test of Crossplane composing ACK or Config Connector objects was found. Argo CD now ships a built-in Lua health script for `crossplane.io` and `upbound.io`. [sources/research-gap-o3-gitops-provider-managed](../../sources/research-gap-o3-gitops-provider-managed.md) See [findings/crossplane-function-auto-ready-and-kro-readywhen-gate-on-the-provider-ready-condition-and-no-worked-example-of-crossplane-composing-ack-or-config-connector-was-found](../../findings/crossplane-function-auto-ready-and-kro-readywhen-gate-on-the-provider-ready-condition-and-no-worked-example-of-crossplane-composing-ack-or-config-connector-was-found.md).

## Config Connector comparison and poll defaults (o4 dossier)

A Crossplane maintainer holds that a purpose-built provider is better than Config Connector through the Kubernetes provider, and no neutral comparison exists, see [findings/no-neutral-comparison-of-config-connector-and-crossplane-was-found-so-the-evidence-is-two-vendor-positions](../../findings/no-neutral-comparison-of-config-connector-and-crossplane-was-found-so-the-evidence-is-two-vendor-positions.md) and [decisions/use-config-connector-directly-wrap-it-in-crossplane-through-the-kubernetes-provider-or-use-a-crossplane-gcp-provider](../../decisions/use-config-connector-directly-wrap-it-in-crossplane-through-the-kubernetes-provider-or-use-a-crossplane-gcp-provider.md). The crossplane-runtime default poll interval constant is 1 minute with a per-resource `crossplane.io/poll-interval` annotation, and `managementPolicies` is beta and provider-dependent. The 2021 blog statement that managed resources are cluster scoped is dated for Crossplane v2, whose docs show a namespaced `.m.` API group example. [sources/research-gap-o4-config-connector-ack](../../sources/research-gap-o4-config-connector-ack.md)

## A Terraform user's objections, disaster recovery, and a dated flag (secondary)

A Medium post by Gavin Yap (2025-01-10), written by someone who says he has not used Crossplane extensively, lists objections: Kubernetes and portal overhead, several Kinds for one S3 bucket in the Upbound AWS provider, a pipeline Composition that he finds long, and disaster recovery. He says Crossplane's default disaster recovery relies on Velero and that without Velero the `crossplane.io/external-name` annotation must be patched during recovery. This wiki has not read Crossplane's backup guidance, so the Velero claim is unverified and a gap was drafted, see [open-knowledge-gaps](../../open-knowledge-gaps.md). The post also recommends a `ControllerConfig` resource to pass `--poll=5m`, and correction note: this page's source record says the v2 upgrade guide removes `ControllerConfig`, so that recommendation does not apply to v2. [sources/medium-terraform-opentofu-crossplane](../../sources/medium-terraform-opentofu-crossplane.md)
