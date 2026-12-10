---
title: tofu-controller
type: entity
status: active
created: 2026-11-25
updated: 2026-12-10
sources:
  - id: research-self-healing-and-drift-detection
    hash: 98edc2019c6b
    ingested: 2026-11-25
  - id: research-landscape
    hash: d28204a90545
    ingested: 2026-11-25
  - id: research-gap-o6-platform-landscape
    hash: caa824f6fb9e
    ingested: 2026-11-26
  - id: tofu-controller-v0-17-0-release
    hash: af7080c3e9dd
    ingested: 2026-12-10
aliases: [tf-controller, flux-iac tofu-controller]
tags: [tool, terraform, opentofu, gitops]
---

# tofu-controller

tofu-controller is a flux-iac project that runs Terraform or OpenTofu from Flux-style Kubernetes resources, so infrastructure defined as Terraform can be reconciled by the same GitOps machinery as other manifests. [[sources/research-self-healing-and-drift-detection]]

## Drift detection without correction

The project README mentions a model in which you keep a state file and use GitOps only to detect drift, deciding later whether to act. In its words, "you'd like to use GitOps just for drift detection, so you can decide to do things later when a drift occurs." This is the Terraform-world counterpart of Flux's `warn` drift mode and Crossplane's Observe policy. See [[examples/tofu-controller-detects-terraform-drift-without-applying]] and [[decisions/staged-adoption-of-automated-drift-correction]].

## Limits of what is known

The README digest gave no detail on approval modes, intervals, or how drift is reported, and the wiki holds no other source on Terraform-in-cluster drift handling. A candidate read is https://blog.ogenki.io/post/terraform-controller/. See [[open-knowledge-gaps]]. The maintenance question is answered in the section at the end of this page.

## Related

[[entities/flux]], [[concepts/self-healing-and-drift-detection]], [[comparisons/drift-detection-mechanisms-across-tools]]

## Operating model from the project documentation

The project documentation says the controller "detects and fixes drift for your infrastructures, based on the Terraform resources and their TFSTATE." It runs plan and apply in runner pods, stores state as Kubernetes Secrets, and does manual approval by putting the plan ID in `.spec.approvePlan` through Git. Branch Planner was in technology preview (https://flux-iac.github.io/tofu-controller/). The documentation page described a pairing of Terraform 1.5.7 and Flux 2.6.x for the 0.16 line; the v0.17.0 files show a different binary and no stated Flux pairing, as set out in the maintenance section below. See [[findings/terraform-in-cluster-controllers-keep-state-in-secrets-gate-apply-on-git-approval-and-couple-to-specific-versions]] and [[comparisons/tofu-controller-versus-terraform-operator-as-terraform-in-cluster-controllers]]. [[sources/research-landscape]]

## Maintenance status (o6 dossier)

The project lives at `flux-iac/tofu-controller`, is not archived, and was previously known as Weave TF-Controller. The latest release is v0.17.0 (2026-11-16), preceded by v0.16.6 (2026-10-26), v0.16.5 (2026-08-06), and v0.16.4 (2026-06-08), and the last push was 2026-11-25. Five active and three emeritus maintainers are listed. [[sources/research-gap-o6-platform-landscape]]

v0.17.0 removed the v1alpha1 API, so the Terraform CRD defines only `v1alpha2`. It also requires the runner and controller to run the same version, because the gRPC contract between them changed, and custom runner images built on an older `tf-runner` base must be rebuilt. Deleting a suspended Terraform no longer runs destroy. [[sources/tofu-controller-v0-17-0-release]]

The version pairing at the v0.17.0 tag, from the files in the repository:

- **Binary:** the runner image copies in an OpenTofu binary with a default of 1.12.1 (`ARG TOFU_VERSION=1.12.1`). The Dockerfiles carry no Terraform 1.5.7 pin.
- **Flux libraries:** `go.mod` requires `github.com/fluxcd/source-controller/api` v1.10.1, while the Makefile downloads source-controller CRDs from v1.7.4 for tests.
- **Flux release:** no file at the tag states which Flux release the controller pairs with, and the README has no compatibility table.

See [[findings/tofu-controller-is-community-maintained-under-flux-iac-and-v0-17-0-removed-the-v1alpha1-api]] and [[examples/tofu-controller-v0-17-0-removed-the-v1alpha1-api-on-2026-11-16]]. [[sources/tofu-controller-v0-17-0-release]]
