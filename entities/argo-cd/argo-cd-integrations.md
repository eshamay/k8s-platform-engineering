---
title: "Argo CD: Integrations"
type: entity
status: active
created: 2026-11-25
updated: 2026-11-26
facet_of: "[[entities/argo-cd]]"
sources:
  - id: resource-composition-with-kro
    hash: 1d5781610376
    ingested: 2026-11-26
  - id: research-managed-resource
    hash: 09ca2f9dcdc6
    ingested: 2026-11-25
  - id: research-composite-resource
    hash: 8640896d06b9
    ingested: 2026-11-25
  - id: research-crossplane-deep-dive
    hash: 44034359219f
    ingested: 2026-11-25
  - id: research-kro-and-abstraction-models
    hash: d43d3775cbbd
    ingested: 2026-11-25
  - id: research-gap-o1-argocd-flux-gitops
    hash: 3a5f956bbd5a
    ingested: 2026-11-26
  - id: research-gap-o3-gitops-provider-managed
    hash: 55252dbb507a
    ingested: 2026-11-26
---

# Argo CD: Integrations

## Hosting Crossplane managed resources

Crossplane's integration guide says Argo CD should use annotation-based resource tracking because label tracking collides with Crossplane's own labels on composed resources, should have custom Lua health checks that read the `Ready` and `Synced` conditions, should hide ProviderConfigUsage objects, and may need `ARGOCD_K8S_CLIENT_QPS` raised to 300 as CRDs multiply. [sources/research-managed-resource](../../sources/research-managed-resource.md) See [examples/crossplane-resources-hosted-by-argo-cd](../../examples/crossplane-resources-hosted-by-argo-cd.md) and [findings/one-crd-per-external-resource-type-overloads-api-server-discovery-and-openapi-computation](../../findings/one-crd-per-external-resource-type-overloads-api-server-discovery-and-openapi-computation.md).

## Hosting composite resources

For composite resources, Argo CD's default foreground deletion makes Crossplane ignore its composite deletion policy and emit a warning event, and the fix is the `PrunePropagationPolicy=background` sync option with a background finalizer. For kro instances, every templated child needs an ownerReference and an `argocd.argoproj.io/tracking-id` annotation so Argo CD tracks it. [sources/research-composite-resource](../../sources/research-composite-resource.md) See [findings/argo-cd-foreground-deletion-makes-crossplane-ignore-the-composite-deletion-policy](../../findings/argo-cd-foreground-deletion-makes-crossplane-ignore-the-composite-deletion-policy.md) and [examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd](../../examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd.md). This partly informs the open question on `PrunePropagationPolicy` in [open-knowledge-gaps](../../open-knowledge-gaps.md).

## Delivery agent in the JFrog self-service pattern

In JFrog's self-service environments, Argo CD sits between Git and Crossplane. Developers' requests become custom resources committed to Git, Argo CD syncs them, and Crossplane creates the cloud resources, so Argo CD sees the platform-level resources and not each cloud resource beneath them. [sources/research-crossplane-deep-dive](../../sources/research-crossplane-deep-dive.md) See [examples/jfrog-delivers-self-service-cloud-environments-through-jenkins-git-argo-cd-and-crossplane](../../examples/jfrog-delivers-self-service-cloud-environments-through-jenkins-git-argo-cd-and-crossplane.md) and [examples/crossplane-resources-hosted-by-argo-cd](../../examples/crossplane-resources-hosted-by-argo-cd.md).

## Tracking kro children and the EKS capability

The kro FAQ gives an Argo CD recipe: add an owner reference and an `argocd.argoproj.io/tracking-id` annotation to each templated resource so Argo CD can track the children that kro creates, and the FAQ documents risks with the approach. The Amazon EKS guide lists Argo CD as a managed EKS capability that can deploy kro custom resources across clusters. Kustomize's site also lists Argo CD as an integrator. See [examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd](../../examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd.md), [findings/default-owner-references-delete-out-of-order-and-cannot-link-namespaced-to-cluster-scoped-objects-so-kro-uses-applysets](../../findings/default-owner-references-delete-out-of-order-and-cannot-link-namespaced-to-cluster-scoped-objects-so-kro-uses-applysets.md), and [entities/kustomize](../kustomize.md). [sources/research-kro-and-abstraction-models](../../sources/research-kro-and-abstraction-models.md)

## Secrets, OCI, multi-cluster, and ignore controls (o1 dossier)

Argo CD's documentation recommends destination-cluster secret operators and warns that generation plugins leave plaintext manifests in the Redis cache, see [findings/argo-cd-recommends-destination-cluster-secret-operators-and-warns-that-generation-plugins-cache-plaintext-manifests-in-redis](../../findings/argo-cd-recommends-destination-cluster-secret-operators-and-warns-that-generation-plugins-cache-plaintext-manifests-in-redis.md). Its OCI source support has no documented signature verification in the pages read, see [findings/flux-verifies-cosign-and-notation-signatures-on-oci-artifacts-while-the-argo-cd-pages-read-document-no-oci-signature-verification](../../findings/flux-verifies-cosign-and-notation-signatures-on-oci-artifacts-while-the-argo-cd-pages-read-document-no-oci-signature-verification.md). `ignoreDifferences` affects only the diff unless `RespectIgnoreDifferences=true`, see [findings/argo-cd-ignoredifferences-only-affects-the-diff-unless-respectignoredifferences-is-set-and-then-only-for-resources-that-already-exist](../../findings/argo-cd-ignoredifferences-only-affects-the-diff-unless-respectignoredifferences-is-set-and-then-only-for-resources-that-already-exist.md). ApplicationSet has documented limits ([findings/applicationset-generators-have-documented-limits-matrix-takes-two-children-nesting-is-once-and-pull-request-polling-defaults-to-30-minutes](../../findings/applicationset-generators-have-documented-limits-matrix-takes-two-children-nesting-is-once-and-pull-request-polling-defaults-to-30-minutes.md)), a Beta RollingSync strategy ([findings/applicationset-rollingsync-is-beta-forces-autosync-off-and-watches-only-application-health](../../findings/applicationset-rollingsync-is-beta-forces-autosync-off-and-watches-only-application-health.md)), and a create-only policy that does not stop owner-reference deletion ([findings/the-applicationset-create-only-policy-does-not-stop-owner-reference-deletion-of-applications](../../findings/the-applicationset-create-only-policy-does-not-stop-owner-reference-deletion-of-applications.md)). A central instance reaches into registered clusters, and the Labs project argocd-agent is the pull alternative, see [findings/argo-cd-reaches-into-registered-clusters-from-a-hub-and-the-argocd-agent-pull-model-is-a-labs-project-of-unverified-maturity](../../findings/argo-cd-reaches-into-registered-clusters-from-a-hub-and-the-argocd-agent-pull-model-is-a-labs-project-of-unverified-maturity.md) and [decisions/reach-spoke-clusters-from-a-central-argo-cd-hub-or-with-argocd-agent-pulling-from-the-spokes](../../decisions/reach-spoke-clusters-from-a-central-argo-cd-hub-or-with-argocd-agent-pulling-from-the-spokes.md). Release cadence on 2026-11-26 showed v3.6.3, v3.5.9 and v3.4.15 published together on 2026-11-24. [sources/research-gap-o1-argocd-flux-gitops](../../sources/research-gap-o1-argocd-flux-gitops.md)

## Provider-managed resources (o3 dossier)

Argo CD now ships built-in Lua health scripts for the `cnrm.cloud.google.com`, `services.k8s.aws`, `crossplane.io`, and `upbound.io` groups, for `kro.run` ResourceGraphDefinition, and for five Cluster API kinds, and an object that never reaches Healthy blocks later sync waves, see [findings/argo-cd-ships-built-in-lua-health-checks-for-config-connector-ack-crossplane-upbound-kro-and-cluster-api-kinds-and-an-unhealthy-provider-object-blocks-later-sync-waves](../../findings/argo-cd-ships-built-in-lua-health-checks-for-config-connector-ack-crossplane-upbound-kro-and-cluster-api-kinds-and-an-unhealthy-provider-object-blocks-later-sync-waves.md) and [examples/argo-cd-issue-30164-config-connector-customize-kinds-stayed-progressing-because-the-health-script-did-not-handle-status-healthy](../../examples/argo-cd-issue-30164-config-connector-customize-kinds-stayed-progressing-because-the-health-script-did-not-handle-status-healthy.md). Per-resource sync options include `Prune=false`, `Prune=confirm`, `Delete=false`, `Delete=confirm`, and `PruneLast=true`, and deleting an ApplicationSet deletes its Applications' resources unless `preserveResourcesOnDeletion` is true. `RespectIgnoreDifferences=true` applies ignore rules at sync time only for resources that already exist. Prune of a provider object triggers the provider's default delete, see [decisions/protect-a-provider-managed-object-from-gitops-prune-with-a-provider-retain-policy-or-an-agent-side-prune-opt-out](../../decisions/protect-a-provider-managed-object-from-gitops-prune-with-a-provider-retain-policy-or-an-agent-side-prune-opt-out.md). [sources/research-gap-o3-gitops-provider-managed](../../sources/research-gap-o3-gitops-provider-managed.md)

## Argo CD as the multi-cluster delivery capability for kro resources on EKS

The EKS overview page for kro lists Argo CD as the managed capability that deploys kro custom resources across multiple clusters, which positions Argo CD as the GitOps delivery layer above kro in AWS's managed stack. The page does not address how Argo CD tracks the children kro creates, and the tracking-id and owner-reference recipe from the kro FAQ above is still the only documented approach in this wiki. [sources/resource-composition-with-kro](../../sources/resource-composition-with-kro.md)
