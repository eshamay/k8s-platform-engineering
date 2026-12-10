---
title: "Flux: Architecture and scale"
type: entity
status: active
created: 2026-11-25
updated: 2026-12-10
facet_of: "[[entities/flux]]"
sources:
  - id: research-gitops-pull-based-delivery
    hash: 335ba8f50b2b
    ingested: 2026-11-25
  - id: research-operator-pattern
    hash: eab72eca2e1b
    ingested: 2026-11-25
  - id: research-informers-reflectors-and-workqueues
    hash: f9de5ca73ab6
    ingested: 2026-11-25
  - id: research-flux-deep-dive
    hash: e640ec8046bc
    ingested: 2026-11-25
  - id: research-scale-and-sharding
    hash: d082d1d36d7e
    ingested: 2026-11-25
  - id: research-gap-m5-informers-caches
    hash: 1a6a4969c0c2
    ingested: 2026-11-26
  - id: research-gap-o2-flux-internals
    hash: 866650ffd3aa
    ingested: 2026-11-26
  - id: flux-ocirepository-docs
    hash: c82ad7bd43e8
    ingested: 2026-12-10
  - id: flux-adopters
    hash: b8607eb07423
    ingested: 2026-12-10
---

# Flux: Architecture and scale

## Components, sources, and tenancy

Flux is built from GitOps Toolkit controllers: source controllers fetch from Git, OCI, Helm repositories, and buckets and expose artifacts; the Kustomize and Helm controllers apply them; the notification controller handles alerts and webhooks; and image automation controllers update manifests. Kustomizations reconcile on the author-set `spec.interval` and revert manual changes unless suspended (the concepts page's "every five minutes by default" is not a controller default, see the correction note at the end of this page). Bootstrap installs Flux and commits its own manifests so Flux manages itself. The Kustomize controller adds SOPS and KMS decryption, health assessment, `dependsOn` ordering, garbage collection, and service-account impersonation for multi-tenant RBAC isolation. In the ControlPlane D2 design, Flux pulls signed OCI artifacts through a FluxInstance and ResourceSet resources so that clusters never connect to Git. [[sources/research-gitops-pull-based-delivery]] See [[comparisons/flux-versus-argo-cd-architecture]], [[examples/flux-d2-gitless-gitops-fleet-with-signed-oci-artifacts]], and [[decisions/git-versus-oci-as-the-canonical-source]].

## One controller per concern

The Flux components page describes Flux as built from the GitOps Toolkit: specialized controllers for source, kustomize, helm, notification, and image automation, each reconciling its own CRDs, plus composable APIs and reusable Go packages. The operator-pattern dossier cites this as the clearest example of the one-controller-per-concern split. [[sources/research-operator-pattern]] See [[examples/flux-splits-gitops-into-single-purpose-controllers]] and [[concepts/operator-pattern]].

## Concurrency and cache knobs

The vertical scaling page says Flux raises parallel reconciles with `--concurrent` flags, caches Helm indexes in the source controller with `--helm-cache-max-size` and `--helm-cache-ttl`, prefers persistent volumes to EmptyDir for artifacts, and warns that tmpfs counts against pod memory. The page describes tuning and not the informer implementation or sharding. [[sources/research-informers-reflectors-and-workqueues]] See [[examples/flux-controllers-expose-worker-concurrency-and-helm-cache-size-as-tuning-knobs]] and [[comparisons/concurrency-and-cache-memory-controls-across-flux-argo-cd-and-crossplane]].

## Architecture, tenancy, and scale in the Flux deep dive

The Flux deep dive describes the GitOps Toolkit as source, kustomize, helm, notification, and image automation controllers that communicate only through custom resources, with the source controller packaging Git, OCI, Helm, and bucket content as tar.gz artifacts that downstream controllers consume in-cluster. Because the API types are Go packages, the controllers are ordinary controller-runtime programs, and anyone can use them with a controller-runtime client. The operational knobs are `dependsOn`, `healthChecks` and `wait` with CEL expressions, `prune`, `retryInterval`, `timeout`, Helm remediation, tenant ServiceAccount impersonation with the `--default-service-account`, `--no-cross-namespace-refs`, and `--no-remote-bases` flags, and label-based sharding with `sharding.fluxcd.io/key`. Extra replicas are failover standbys because only the elected leader reconciles. [[sources/research-flux-deep-dive]]

Morgan Stanley reports more than 500 clusters, a self-service onboarding platform, S3 buckets as the artifact source, and tuned intervals and concurrency, with sharding and OCI artifacts on the roadmap. The Flux adopters data file lists 127 self-reported entries on 2026-12-10, see [[sources/flux-adopters]]. See [[examples/morgan-stanley-runs-flux-across-more-than-500-clusters-with-self-service-onboarding]], [[examples/flux-multi-tenancy-repository-isolates-tenants-with-service-account-impersonation]], [[examples/flux-image-automation-commits-new-tags-to-git-and-the-reference-repo-limits-it-to-staging]], [[examples/teams-replace-helm-upgrade-in-ci-with-flux-helmrelease-objects]], [[examples/flux-sharding-splits-reconciliation-across-label-selected-controller-instances]], [[examples/flux-notification-receivers-start-reconciliation-without-waiting-for-the-poll-interval]], [[entities/flux-operator]], [[comparisons/flux-scaling-options-intervals-concurrency-sharding-and-source-choice]], [[comparisons/flux-versus-argo-cd-isolation-ordering-and-interface-according-to-a-vendor-blog]], and [[decisions/shard-flux-controllers-or-tune-intervals-and-concurrency-first]].

The pitfalls the dossier names are covered in [[findings/without-lockdown-flags-a-flux-kustomization-applies-with-the-controllers-own-identity]], [[findings/extra-replicas-of-a-flux-controller-add-failover-not-capacity]], [[findings/sharded-flux-dependents-must-carry-the-same-shard-label-as-their-parents]], [[findings/circular-dependson-chains-between-flux-resources-never-reconcile]], [[findings/without-prune-flux-leaves-removed-manifests-running-as-orphans]], [[findings/automatic-image-tag-updates-can-roll-unintended-versions-into-production]], and [[findings/suspended-resources-polling-lag-and-a-missing-with-source-flag-make-flux-failures-silent]]. The dossier found no independent Flux postmortem and no verified relationship with Crossplane, kro, Config Connector, ACK, or Cluster API beyond the inference that Flux deploys their custom resources.

## Sharding and vertical scaling in the scale dossier

The scale dossier describes two ways to add capacity to Flux. Vertical scaling raises `--concurrent` to a suggested 10 to 20, raises CPU and memory limits for the kustomize, helm, and source controllers, puts `/tmp` on a memory-backed `emptyDir` to speed up Kustomize builds, tunes the Helm index cache flags, and uses persistent volumes so artifacts survive restarts. Sharding runs several instances of the source, kustomize, and helm controllers, each started with a `--watch-label-selector`, and assigns objects to a shard through the label `sharding.fluxcd.io/key`. Notification-controller and source-watcher cannot be sharded. Multi-tenant platforms are the typical sharding scenario, and the dossier names no organization running Flux shards. See [[concepts/scale-and-sharding]], [[comparisons/flux-label-sharding-versus-argo-cd-cluster-sharding]], [[decisions/shard-flux-controllers-or-tune-intervals-and-concurrency-first]], and [[sources/research-scale-and-sharding]]. URLs: https://fluxcd.io/flux/installation/configuration/sharding/ and https://fluxcd.io/flux/installation/configuration/vertical-scaling/.


## Caches and sharding in the m5 dossier

The source-, kustomize- and helm-controller each build their own manager and narrow the cache for their own kinds with a watch label selector. Secrets and ConfigMaps are excluded from the client cache unless the `CacheSecretsAndConfigMaps` gate is on. The Flux docs say extra replicas are failover standbys that add no capacity and that sharding is by a unique label selector per controller instance. See [[findings/flux-controllers-keep-separate-caches-narrowed-by-a-watch-label-selector-and-leave-secrets-and-configmaps-uncached-by-default]]. [[sources/research-gap-m5-informers-caches]]

## Internals and edges from the o2 dossier

Source-controller stores artifacts under `/data` and serves them from an in-process HTTP file server on `:9090`. It starts that server only after winning leader election, and standby replicas fail the `leader-election` readiness check, so extra replicas add failover and no capacity. The stock manifest runs one replica with a Recreate strategy and emptyDir volumes, with a one-minute artifact retention TTL. See [[findings/flux-source-controller-starts-its-artifact-server-only-after-winning-leader-election-and-standbys-fail-readiness]] and [[findings/the-stock-flux-source-controller-keeps-artifacts-in-an-emptydir-with-one-minute-retention-so-a-restart-rebuilds-them]].

For sharding, a HelmChart generated from a HelmRelease takes its shard label from `.spec.chart.metadata.labels`, notification-controller and source-watcher do not support sharding, and Cozystack automates helm-controller shards at about 100 HelmReleases each. See [[findings/a-flux-helmchart-generated-from-a-helmrelease-takes-its-shard-label-from-spec-chart-metadata-labels]], [[findings/flux-notification-controller-and-source-watcher-do-not-support-sharding-and-the-documented-recipe-leaves-image-automation-unsharded]], and [[examples/cozystack-s-flux-shard-operator-creates-helm-controller-shards-at-about-100-helmreleases-per-shard]]. The image automation kinds are `image.toolkit.fluxcd.io/v1`, see [[findings/flux-image-automation-kinds-are-image-toolkit-fluxcd-io-v1-with-older-versions-still-in-the-api-directory]] and [[decisions/gate-flux-image-automation-with-semver-ranges-a-separate-push-branch-or-staging-only-automation]]. For composites, health comes from kstatus or CEL `healthCheckExprs`, see [[findings/flux-tracks-composite-resources-through-its-inventory-and-kstatus-or-cel-health-checks-and-documents-no-owner-reference-recipe-or-kro-guidance]] and [[examples/flux2-issue-5855-kstatus-saw-crossplane-resources-without-a-ready-condition-as-ready-and-maintainers-recommended-an-observedgeneration-cel-expression]]. The docs were read on `main` on 2026-11-26. [[sources/research-gap-o2-flux-internals]]
## OCIRepository as a source kind

An OCIRepository is the source-controller kind for an OCI repository. It polls on a required interval, resolves `.spec.ref` (a tag, a semver range with an optional filter, or a digest, defaulting to `latest`) to a digest, and builds a new `.tar.gz` Artifact only when the digest changes. The Artifact revision is `<tag>@<digest>`, and the file is served in-cluster from `.status.artifact.url`, the same storage and HTTP serving described above. A spec change is handled at once and a registry change waits for the interval, or for a reconcile request. By default the controller extracts the first layer of the artifact, and `.spec.layerSelector` picks a layer by media type (for example a Helm chart layer) and either extracts it or copies the tarball unchanged. `.spec.ignore` and `.sourceignore` files use `.gitignore` syntax to drop files when the Artifact is built. The status reports `Reconciling`, `Ready`, `ArtifactInStorage`, `FetchFailed` and `SourceVerified` conditions and is compatible with [[entities/kstatus]]. See [[findings/an-ocirepository-follows-a-mutable-tag-by-resolved-digest-and-only-a-digest-reference-pins-the-artifact]] and [[findings/ocirepository-signature-verification-reruns-on-a-key-or-policy-change-but-not-on-a-rotation-of-the-public-sigstore-trust-roots]]. The page read does not describe how a Kustomization or HelmRelease consumes the Artifact. [[sources/flux-ocirepository-docs]]
