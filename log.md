# Log — k8s-platform-engineering

Append-only journal of every operation. Header format: `## [YYYY-MM-DD] <op> | <subject>`.

Entries before the Batch 2 other-tool coverage pass (114 entries, from the bootstrap on 2026-11-25) are in [log-archive](log-archive.md).

## [2026-11-26] ingest | Research dossier: Argo CD and Flux GitOps gap cluster (o1-argocd-flux-gitops)
- source: [sources/research-gap-o1-argocd-flux-gitops](sources/research-gap-o1-argocd-flux-gitops.md)
- raw: `raw/research-gap-o1-argocd-flux-gitops.md` (sha256: 3a5f956bbd5a)
- pages touched: [entities/argo-cd](entities/argo-cd.md), [entities/flux](entities/flux.md), [comparisons/flux-versus-argo-cd-drift-and-prune-defaults](comparisons/flux-versus-argo-cd-drift-and-prune-defaults.md), [comparisons/exemption-and-ignore-controls-across-tools](comparisons/exemption-and-ignore-controls-across-tools.md), [comparisons/flux-ignore-rules-versus-argo-cd-ignoredifferences-and-force-conflicts-for-drift-fights](comparisons/flux-ignore-rules-versus-argo-cd-ignoredifferences-and-force-conflicts-for-drift-fights.md), [comparisons/flux-versus-argo-cd-architecture](comparisons/flux-versus-argo-cd-architecture.md), [comparisons/push-versus-pull-delivery](comparisons/push-versus-pull-delivery.md), [decisions/git-versus-oci-as-the-canonical-source](decisions/git-versus-oci-as-the-canonical-source.md), [concepts/gitops-pull-based-delivery](concepts/gitops-pull-based-delivery.md), [findings/multiple-writers-on-one-object](findings/multiple-writers-on-one-object.md), [examples/the-argo-cd-users-file-lists-452-self-reported-adopters](examples/the-argo-cd-users-file-lists-452-self-reported-adopters.md), [open-knowledge-gaps](open-knowledge-gaps.md), [index](index.md), [todo](todo.md)
- new pages: [sources/research-gap-o1-argocd-flux-gitops](sources/research-gap-o1-argocd-flux-gitops.md), [findings/argo-cd-ignoredifferences-only-affects-the-diff-unless-respectignoredifferences-is-set-and-then-only-for-resources-that-already-exist](findings/argo-cd-ignoredifferences-only-affects-the-diff-unless-respectignoredifferences-is-set-and-then-only-for-resources-that-already-exist.md), [findings/a-flux-ignore-rule-without-a-target-selector-matches-every-object-the-kustomization-manages](findings/a-flux-ignore-rule-without-a-target-selector-matches-every-object-the-kustomization-manages.md), [findings/argo-cd-recommends-destination-cluster-secret-operators-and-warns-that-generation-plugins-cache-plaintext-manifests-in-redis](findings/argo-cd-recommends-destination-cluster-secret-operators-and-warns-that-generation-plugins-cache-plaintext-manifests-in-redis.md), [findings/flux-kustomize-controller-decrypts-only-sops-and-requires-metadata-kind-and-apiversion-to-stay-in-plaintext](findings/flux-kustomize-controller-decrypts-only-sops-and-requires-metadata-kind-and-apiversion-to-stay-in-plaintext.md), [findings/flux-verifies-cosign-and-notation-signatures-on-oci-artifacts-while-the-argo-cd-pages-read-document-no-oci-signature-verification](findings/flux-verifies-cosign-and-notation-signatures-on-oci-artifacts-while-the-argo-cd-pages-read-document-no-oci-signature-verification.md), [findings/applicationset-generators-have-documented-limits-matrix-takes-two-children-nesting-is-once-and-pull-request-polling-defaults-to-30-minutes](findings/applicationset-generators-have-documented-limits-matrix-takes-two-children-nesting-is-once-and-pull-request-polling-defaults-to-30-minutes.md), [findings/applicationset-rollingsync-is-beta-forces-autosync-off-and-watches-only-application-health](findings/applicationset-rollingsync-is-beta-forces-autosync-off-and-watches-only-application-health.md), [findings/the-applicationset-create-only-policy-does-not-stop-owner-reference-deletion-of-applications](findings/the-applicationset-create-only-policy-does-not-stop-owner-reference-deletion-of-applications.md), [findings/argo-cd-reaches-into-registered-clusters-from-a-hub-and-the-argocd-agent-pull-model-is-a-labs-project-of-unverified-maturity](findings/argo-cd-reaches-into-registered-clusters-from-a-hub-and-the-argocd-agent-pull-model-is-a-labs-project-of-unverified-maturity.md), [findings/no-neutral-benchmark-or-cncf-comparison-of-argo-cd-and-flux-was-found-so-the-comparison-rests-on-each-project-s-own-documentation](findings/no-neutral-benchmark-or-cncf-comparison-of-argo-cd-and-flux-was-found-so-the-comparison-rests-on-each-project-s-own-documentation.md), [examples/the-flux-adopters-data-file-lists-xenit-sortlist-tietoevry-nexxiot-soulcycle-and-luma-health-among-others-with-no-write-ups](examples/the-flux-adopters-data-file-lists-xenit-sortlist-tietoevry-nexxiot-soulcycle-and-luma-health-among-others-with-no-write-ups.md), [decisions/supply-gitops-secrets-from-a-destination-cluster-operator-a-generation-plugin-or-controller-side-sops](decisions/supply-gitops-secrets-from-a-destination-cluster-operator-a-generation-plugin-or-controller-side-sops.md), [decisions/reach-spoke-clusters-from-a-central-argo-cd-hub-or-with-argocd-agent-pulling-from-the-spokes](decisions/reach-spoke-clusters-from-a-central-argo-cd-hub-or-with-argocd-agent-pulling-from-the-spokes.md)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 0
- rationale: A targeted pass over existing Argo CD and Flux pages with a verified dossier read from primary documentation at `main` on 2026-11-26. No existing claim was contradicted, so no page was marked contradicted. Three draft pages backed by primary documentation were promoted to active. Five open gaps (head-to-head behavior, multi-cluster and ApplicationSets, secret management, Git versus OCI, ignore and observe-only controls) received Possible resolution notes and stay open. Two evidence-only decision pages were created with no recommendation. Two todos name tutorial passages in outputs/ that should cite the new findings.

## [2026-11-26] ingest | Research dossier: Flux internals gap cluster (o2-flux-internals)
- source: [sources/research-gap-o2-flux-internals](sources/research-gap-o2-flux-internals.md)
- raw: `raw/research-gap-o2-flux-internals.md` (sha256: 866650ffd3aa)
- pages touched: [entities/flux](entities/flux.md), [entities/cozystack](entities/cozystack.md), [findings/extra-replicas-of-a-flux-controller-add-failover-not-capacity](findings/extra-replicas-of-a-flux-controller-add-failover-not-capacity.md), [findings/sharded-flux-dependents-must-carry-the-same-shard-label-as-their-parents](findings/sharded-flux-dependents-must-carry-the-same-shard-label-as-their-parents.md), [findings/automatic-image-tag-updates-can-roll-unintended-versions-into-production](findings/automatic-image-tag-updates-can-roll-unintended-versions-into-production.md), [findings/premature-readiness-in-kstatus-based-tools](findings/premature-readiness-in-kstatus-based-tools.md), [examples/flux-image-automation-commits-new-tags-to-git-and-the-reference-repo-limits-it-to-staging](examples/flux-image-automation-commits-new-tags-to-git-and-the-reference-repo-limits-it-to-staging.md), [examples/flux-sharding-splits-reconciliation-across-label-selected-controller-instances](examples/flux-sharding-splits-reconciliation-across-label-selected-controller-instances.md), [examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd](examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd.md), [decisions/shard-flux-controllers-or-tune-intervals-and-concurrency-first](decisions/shard-flux-controllers-or-tune-intervals-and-concurrency-first.md), [decisions/single-replica-versus-leader-election](decisions/single-replica-versus-leader-election.md), [comparisons/flux-label-sharding-versus-argo-cd-cluster-sharding](comparisons/flux-label-sharding-versus-argo-cd-cluster-sharding.md), [open-knowledge-gaps](open-knowledge-gaps.md), [index](index.md), [log](log.md), [todo](todo.md)
- new pages: [sources/research-gap-o2-flux-internals](sources/research-gap-o2-flux-internals.md), [findings/flux-source-controller-starts-its-artifact-server-only-after-winning-leader-election-and-standbys-fail-readiness](findings/flux-source-controller-starts-its-artifact-server-only-after-winning-leader-election-and-standbys-fail-readiness.md), [findings/the-stock-flux-source-controller-keeps-artifacts-in-an-emptydir-with-one-minute-retention-so-a-restart-rebuilds-them](findings/the-stock-flux-source-controller-keeps-artifacts-in-an-emptydir-with-one-minute-retention-so-a-restart-rebuilds-them.md), [findings/a-flux-helmchart-generated-from-a-helmrelease-takes-its-shard-label-from-spec-chart-metadata-labels](findings/a-flux-helmchart-generated-from-a-helmrelease-takes-its-shard-label-from-spec-chart-metadata-labels.md), [findings/flux-notification-controller-and-source-watcher-do-not-support-sharding-and-the-documented-recipe-leaves-image-automation-unsharded](findings/flux-notification-controller-and-source-watcher-do-not-support-sharding-and-the-documented-recipe-leaves-image-automation-unsharded.md), [findings/flux-image-automation-kinds-are-image-toolkit-fluxcd-io-v1-with-older-versions-still-in-the-api-directory](findings/flux-image-automation-kinds-are-image-toolkit-fluxcd-io-v1-with-older-versions-still-in-the-api-directory.md), [findings/the-flux-image-update-guide-offers-semver-for-production-a-separate-push-branch-for-review-and-revert-by-narrowing-the-range](findings/the-flux-image-update-guide-offers-semver-for-production-a-separate-push-branch-for-review-and-revert-by-narrowing-the-range.md), [findings/flux-tracks-composite-resources-through-its-inventory-and-kstatus-or-cel-health-checks-and-documents-no-owner-reference-recipe-or-kro-guidance](findings/flux-tracks-composite-resources-through-its-inventory-and-kstatus-or-cel-health-checks-and-documents-no-owner-reference-recipe-or-kro-guidance.md), [examples/cozystack-s-flux-shard-operator-creates-helm-controller-shards-at-about-100-helmreleases-per-shard](examples/cozystack-s-flux-shard-operator-creates-helm-controller-shards-at-about-100-helmreleases-per-shard.md), [examples/flux2-issue-5855-kstatus-saw-crossplane-resources-without-a-ready-condition-as-ready-and-maintainers-recommended-an-observedgeneration-cel-expression](examples/flux2-issue-5855-kstatus-saw-crossplane-resources-without-a-ready-condition-as-ready-and-maintainers-recommended-an-observedgeneration-cel-expression.md), [examples/kro-issue-1290-external-controllers-fight-kro-over-fields-and-kro-resets-their-changes](examples/kro-issue-1290-external-controllers-fight-kro-over-fields-and-kro-resets-their-changes.md), [decisions/gate-flux-image-automation-with-semver-ranges-a-separate-push-branch-or-staging-only-automation](decisions/gate-flux-image-automation-with-semver-ranges-a-separate-push-branch-or-staging-only-automation.md)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 0
- rationale: A targeted pass over existing Flux pages with a verified dossier read from source code and documentation at `main` on 2026-11-26. No existing claim was contradicted, so no page was marked contradicted. Two pages that said a detail was unverified (the HelmChart labeling rule and the image automation API version) received correction notes, and three draft pages backed by primary sources were promoted to active. Four open gaps (source-controller internals, sharding and the HelmChart rule, image automation status, composites and kro instances) and the named-adopters gap received Possible resolution notes and stay open. One evidence-only decision page was created with no recommendation. Three todos name the flux-ramp-up passages that should cite the new findings; outputs/ was not edited.

## [2026-11-26] ingest | Research dossier: GitOps agents and provider-managed resources (o3-gitops-provider-managed)
- source: [sources/research-gap-o3-gitops-provider-managed](sources/research-gap-o3-gitops-provider-managed.md)
- raw: `raw/research-gap-o3-gitops-provider-managed.md` (sha256: 55252dbb507a)
- pages touched: [entities/argo-cd](entities/argo-cd.md), [entities/flux](entities/flux.md), [entities/config-connector](entities/config-connector.md), [entities/ack](entities/ack.md), [entities/kro](entities/kro.md), [entities/crossplane](entities/crossplane.md), [comparisons/deletion-policies-across-gitops-and-provider-tools](comparisons/deletion-policies-across-gitops-and-provider-tools.md), [comparisons/health-and-readiness-models-across-tools](comparisons/health-and-readiness-models-across-tools.md), [findings/generic-gitops-agents-cannot-judge-custom-resource-health](findings/generic-gitops-agents-cannot-judge-custom-resource-health.md), [findings/unintended-deletion-through-prune](findings/unintended-deletion-through-prune.md), [findings/pruning-an-ack-custom-resource-deletes-the-aws-resource-and-the-namespace-retain-annotation-is-ignored-in-single-namespace-installs](findings/pruning-an-ack-custom-resource-deletes-the-aws-resource-and-the-namespace-retain-annotation-is-ignored-in-single-namespace-installs.md), [decisions/delete-or-retain-the-external-resource-when-the-kubernetes-object-is-deleted](decisions/delete-or-retain-the-external-resource-when-the-kubernetes-object-is-deleted.md), [examples/ack-issue-3153-pruning-a-custom-resource-from-git-deletes-the-aws-resource-irreversibly](examples/ack-issue-3153-pruning-a-custom-resource-from-git-deletes-the-aws-resource-irreversibly.md), [examples/argo-cd-issue-30373-the-built-in-ack-health-check-reports-healthy-before-the-controller-observes-a-spec-change](examples/argo-cd-issue-30373-the-built-in-ack-health-check-reports-healthy-before-the-controller-observes-a-spec-change.md), [examples/crossplane-ack-and-config-connector-delete-the-cloud-resource-before-the-kubernetes-object](examples/crossplane-ack-and-config-connector-delete-the-cloud-resource-before-the-kubernetes-object.md), [examples/the-eks-kro-capability-composes-ack-s3-buckets-with-deployments-and-config-maps](examples/the-eks-kro-capability-composes-ack-s3-buckets-with-deployments-and-config-maps.md), [open-knowledge-gaps](open-knowledge-gaps.md), [index](index.md), [log](log.md), [todo](todo.md)
- new pages: [sources/research-gap-o3-gitops-provider-managed](sources/research-gap-o3-gitops-provider-managed.md), [findings/argo-cd-ships-built-in-lua-health-checks-for-config-connector-ack-crossplane-upbound-kro-and-cluster-api-kinds-and-an-unhealthy-provider-object-blocks-later-sync-waves](findings/argo-cd-ships-built-in-lua-health-checks-for-config-connector-ack-crossplane-upbound-kro-and-cluster-api-kinds-and-an-unhealthy-provider-object-blocks-later-sync-waves.md), [findings/flux-judges-provider-managed-resources-through-kstatus-or-cel-health-check-expressions-and-its-cel-cheatsheet-lists-crossplane-but-not-config-connector-or-ack](findings/flux-judges-provider-managed-resources-through-kstatus-or-cel-health-check-expressions-and-its-cel-cheatsheet-lists-crossplane-but-not-config-connector-or-ack.md), [findings/ack-deletion-policy-resolves-from-the-resource-then-the-namespace-then-the-controller-default-and-one-reporter-says-chart-stamped-delete-defeats-a-controller-wide-retain](findings/ack-deletion-policy-resolves-from-the-resource-then-the-namespace-then-the-controller-default-and-one-reporter-says-chart-stamped-delete-defeats-a-controller-wide-retain.md), [findings/config-connector-state-into-spec-merge-populates-unspecified-fields-that-argo-cd-and-config-sync-treat-as-drift-and-absent-is-the-default-from-1-123-1](findings/config-connector-state-into-spec-merge-populates-unspecified-fields-that-argo-cd-and-config-sync-treat-as-drift-and-absent-is-the-default-from-1-123-1.md), [findings/flux-server-side-apply-reverts-ack-reference-fields-that-the-controller-rewrote-according-to-issue-2361](findings/flux-server-side-apply-reverts-ack-reference-fields-that-the-controller-rewrote-according-to-issue-2361.md), [findings/ack-referencing-resources-wait-on-backoff-after-the-referenced-resource-syncs-according-to-issue-3131](findings/ack-referencing-resources-wait-on-backoff-after-the-referenced-resource-syncs-according-to-issue-3131.md), [findings/crossplane-function-auto-ready-and-kro-readywhen-gate-on-the-provider-ready-condition-and-no-worked-example-of-crossplane-composing-ack-or-config-connector-was-found](findings/crossplane-function-auto-ready-and-kro-readywhen-gate-on-the-provider-ready-condition-and-no-worked-example-of-crossplane-composing-ack-or-config-connector-was-found.md), [findings/the-o3-pass-found-no-flux-postmortem-and-no-new-named-gitops-outage-and-the-ack-3152-and-3153-reproductions-ran-on-kind-with-moto](findings/the-o3-pass-found-no-flux-postmortem-and-no-new-named-gitops-outage-and-the-ack-3152-and-3153-reproductions-ran-on-kind-with-moto.md), [examples/argo-cd-issue-30164-config-connector-customize-kinds-stayed-progressing-because-the-health-script-did-not-handle-status-healthy](examples/argo-cd-issue-30164-config-connector-customize-kinds-stayed-progressing-because-the-health-script-did-not-handle-status-healthy.md), [examples/config-connector-issue-837-argo-cd-2-7-6-kept-replacing-dnsrecordset-objects-until-the-default-annotations-were-added-explicitly](examples/config-connector-issue-837-argo-cd-2-7-6-kept-replacing-dnsrecordset-objects-until-the-default-annotations-were-added-explicitly.md), [examples/ack-issue-2361-flux-server-side-apply-reverted-reference-fields-and-triggered-ecs-redeploys-at-the-ten-hour-resync](examples/ack-issue-2361-flux-server-side-apply-reverted-reference-fields-and-triggered-ecs-redeploys-at-the-ten-hour-resync.md), [examples/the-ack-docs-kro-guide-composes-an-s3-bucket-a-dynamodb-table-and-a-deployment-and-deletes-the-deployment-before-the-aws-resources](examples/the-ack-docs-kro-guide-composes-an-s3-bucket-a-dynamodb-table-and-a-deployment-and-deletes-the-deployment-before-the-aws-resources.md), [decisions/protect-a-provider-managed-object-from-gitops-prune-with-a-provider-retain-policy-or-an-agent-side-prune-opt-out](decisions/protect-a-provider-managed-object-from-gitops-prune-with-a-provider-retain-policy-or-an-agent-side-prune-opt-out.md)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 0
- rationale: A targeted pass over existing Argo CD, Flux, Config Connector, ACK, kro, and Crossplane pages with a verified dossier read from documentation and source on 2026-11-26. No existing claim was contradicted as fact, so no page was marked contradicted. One page that described custom Lua checks as the Argo CD answer for provider kinds received a correction note, and the Config Connector `state-into-spec` default was recorded with its verification correction. Four draft pages backed by primary documentation were promoted to active. All four named gaps are open and received Possible resolution notes and stay open. SECONDARY-ONLY ACK and Config Connector issue claims are labeled as reporter claims. One evidence-only decision page was created with no recommendation. Two todos name the part-4 and part-5 tutorial passages that should cite the new findings, and outputs/ was not edited.

## [2026-11-26] ingest | Research dossier: Config Connector and ACK gap cluster (o4-config-connector-ack)
- source: [sources/research-gap-o4-config-connector-ack](sources/research-gap-o4-config-connector-ack.md)
- raw: `raw/research-gap-o4-config-connector-ack.md` (sha256: c0d708f1d445)
- pages touched: [entities/config-connector](entities/config-connector.md), [entities/ack](entities/ack.md), [entities/kro](entities/kro.md), [entities/argo-cd](entities/argo-cd.md), [entities/flux](entities/flux.md), [entities/crossplane](entities/crossplane.md), [entities/cluster-api](entities/cluster-api.md), [comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso](comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso.md), [comparisons/deletion-policies-across-gitops-and-provider-tools](comparisons/deletion-policies-across-gitops-and-provider-tools.md), [decisions/scope-provider-credentials-per-namespace-or-cluster-wide](decisions/scope-provider-credentials-per-namespace-or-cluster-wide.md), [examples/config-connector-namespaced-mode-maps-namespaces-to-projects-and-service-accounts](examples/config-connector-namespaced-mode-maps-namespaces-to-projects-and-service-accounts.md), [findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering](findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering.md), [findings/no-named-organization-postmortem-was-found-for-kro-config-connector-ack-or-cluster-api](findings/no-named-organization-postmortem-was-found-for-kro-config-connector-ack-or-cluster-api.md), [concepts/pitfalls-and-case-studies](concepts/pitfalls-and-case-studies.md), [examples/flux-kustomization-deletion-policy-chooses-between-mirror-prune-delete-wait-and-orphan](examples/flux-kustomization-deletion-policy-chooses-between-mirror-prune-delete-wait-and-orphan.md), [open-knowledge-gaps](open-knowledge-gaps.md), [index](index.md), [log](log.md), [todo](todo.md)
- new pages: [sources/research-gap-o4-config-connector-ack](sources/research-gap-o4-config-connector-ack.md), [findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential](findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential.md), [findings/config-connector-deletion-policy-has-two-source-values-and-only-abandon-changes-the-delete-path-and-the-terraform-based-controller-path-is-unverified](findings/config-connector-deletion-policy-has-two-source-values-and-only-abandon-changes-the-delete-path-and-the-terraform-based-controller-path-is-unverified.md), [findings/a-config-connector-design-document-says-a-child-whose-parent-was-deleted-first-sticks-on-dependencynotfound-and-no-read-documentation-describes-ordered-teardown](findings/a-config-connector-design-document-says-a-child-whose-parent-was-deleted-first-sticks-on-dependencynotfound-and-no-read-documentation-describes-ordered-teardown.md), [findings/the-ack-old-and-new-documentation-sites-disagree-on-adoption-maturity-and-cross-namespace-references-default-to-blocked-from-2026-10-08-releases](findings/the-ack-old-and-new-documentation-sites-disagree-on-adoption-maturity-and-cross-namespace-references-default-to-blocked-from-2026-10-08-releases.md), [findings/config-connector-known-issues-record-a-webhook-tls-race-before-1-134-1-and-direct-reconciler-regressions-in-1-132-0-and-1-134-0](findings/config-connector-known-issues-record-a-webhook-tls-race-before-1-134-1-and-direct-reconciler-regressions-in-1-132-0-and-1-134-0.md), [findings/the-gke-config-connector-add-on-can-lag-the-latest-release-by-12-months-or-more-and-google-discourages-it-for-production](findings/the-gke-config-connector-add-on-can-lag-the-latest-release-by-12-months-or-more-and-google-discourages-it-for-production.md), [findings/no-neutral-comparison-of-config-connector-and-crossplane-was-found-so-the-evidence-is-two-vendor-positions](findings/no-neutral-comparison-of-config-connector-and-crossplane-was-found-so-the-evidence-is-two-vendor-positions.md), [findings/kro-v0-10-0-fixes-partial-apply-cleanup-and-duplicate-rgd-identities-and-pull-request-1445-adds-an-alpha-deletion-policy-behind-an-off-by-default-gate](findings/kro-v0-10-0-fixes-partial-apply-cleanup-and-duplicate-rgd-identities-and-pull-request-1445-adds-an-alpha-deletion-policy-behind-an-off-by-default-gate.md), [findings/a-flux-waitfortermination-deletion-policy-gives-up-at-spec-timeout-and-lets-the-kustomization-be-deleted-while-a-provider-resource-may-still-be-finalizing](findings/a-flux-waitfortermination-deletion-policy-gives-up-at-spec-timeout-and-lets-the-kustomization-be-deleted-while-a-provider-resource-may-still-be-finalizing.md), [examples/config-connector-issue-534-deleting-a-bigquerydataset-before-its-tables-left-both-in-failure-and-the-issue-has-been-open-since-2021](examples/config-connector-issue-534-deleting-a-bigquerydataset-before-its-tables-left-both-in-failure-and-the-issue-has-been-open-since-2021.md), [examples/config-connector-issue-2894-a-reporter-says-kcc-lacks-terraform-s-dependency-graph-and-owner-reference-cleanup-left-ghost-tag-bindings](examples/config-connector-issue-2894-a-reporter-says-kcc-lacks-terraform-s-dependency-graph-and-owner-reference-cleanup-left-ghost-tag-bindings.md), [examples/config-connector-issue-479-a-containernodepool-delete-stuck-after-a-quota-error-on-kcc-1-46-0](examples/config-connector-issue-479-a-containernodepool-delete-stuck-after-a-quota-error-on-kcc-1-46-0.md), [examples/crossplane-provider-gcp-issue-283-a-crossplane-maintainer-says-config-connector-through-the-kubernetes-provider-is-not-a-replacement-for-a-provider](examples/crossplane-provider-gcp-issue-283-a-crossplane-maintainer-says-config-connector-through-the-kubernetes-provider-is-not-a-replacement-for-a-provider.md), [examples/crossplane-provider-gcp-issue-518-asked-why-provider-gcp-is-needed-when-config-connector-exists-and-had-no-comments](examples/crossplane-provider-gcp-issue-518-asked-why-provider-gcp-is-needed-when-config-connector-exists-and-had-no-comments.md), [decisions/use-config-connector-directly-wrap-it-in-crossplane-through-the-kubernetes-provider-or-use-a-crossplane-gcp-provider](decisions/use-config-connector-directly-wrap-it-in-crossplane-through-the-kubernetes-provider-or-use-a-crossplane-gcp-provider.md)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 0
- rationale: A targeted pass over existing Config Connector, ACK, kro, Cluster API, Crossplane, Argo CD, and Flux pages with a verified dossier read from Google documentation, source on master or main, and issue trackers on 2026-11-26. No existing claim was contradicted as fact, so no page was marked contradicted. Two draft pages backed by primary documentation (the namespaced-mode example and the no-postmortem finding) were promoted to active, and the add-on comparison was promoted to active. One finding that mixes a corroborated mechanism with an unverified Argo CD claim stays draft with an update note. Four open gaps (Config Connector modes and deletion, Config Connector versus Crossplane, direct failure-mode reads, first-party pitfalls) received Possible resolution notes and stay open. One evidence-only decision page was created with no recommendation. Two todos name tutorial passages in outputs/ that should cite the new findings, and outputs/ was not edited.

## [2026-11-26] ingest | Research dossier: gap cluster o5-kro-ecosystem
- source: [sources/research-gap-o5-kro-ecosystem](sources/research-gap-o5-kro-ecosystem.md)
- raw: `raw/research-gap-o5-kro-ecosystem.md` (sha256: 7905031da128)
- pages touched: [entities/kro](entities/kro.md), [entities/function-kro](entities/function-kro.md), [entities/kcp](entities/kcp.md), [entities/cozystack](entities/cozystack.md), [examples/function-kro-runs-a-kro-resource-graph-as-a-crossplane-pipeline-step](examples/function-kro-runs-a-kro-resource-graph-as-a-crossplane-pipeline-step.md), [examples/non-container-appliances-on-the-kubernetes-api](examples/non-container-appliances-on-the-kubernetes-api.md), [comparisons/crossplane-composition-functions-versus-kro-resource-graph-execution-models](comparisons/crossplane-composition-functions-versus-kro-resource-graph-execution-models.md), [decisions/choose-kro-crossplane-or-both-for-a-platform-abstraction-layer](decisions/choose-kro-crossplane-or-both-for-a-platform-abstraction-layer.md), [findings/kro-s-single-shared-queue-can-starve-resources-and-a-maintainer-proposed-weighted-queues](findings/kro-s-single-shared-queue-can-starve-resources-and-a-maintainer-proposed-weighted-queues.md), [findings/the-kro-in-repo-roadmap-predates-the-v0-10-0-release-and-gives-no-graph-promotion-timeline](findings/the-kro-in-repo-roadmap-predates-the-v0-10-0-release-and-gives-no-graph-promotion-timeline.md), open-knowledge-gaps.md (four Possible resolution notes), todo.md (two open todos), index.md
- new pages: [sources/research-gap-o5-kro-ecosystem](sources/research-gap-o5-kro-ecosystem.md), [findings/function-kro-lists-documented-behavioral-differences-from-upstream-kro-so-its-full-parity-claim-reads-as-same-engine-with-gaps](findings/function-kro-lists-documented-behavioral-differences-from-upstream-kro-so-its-full-parity-claim-reads-as-same-engine-with-gaps.md), [findings/the-kro-docs-faq-says-a-dedicated-controller-per-rgd-while-the-tuning-page-and-source-describe-one-shared-queue](findings/the-kro-docs-faq-says-a-dedicated-controller-per-rgd-while-the-tuning-page-and-source-describe-one-shared-queue.md), [findings/kro-scale-evidence-is-two-open-issues-and-a-closed-unmerged-pull-request-with-no-benchmark-and-no-named-production-adopter](findings/kro-scale-evidence-is-two-open-issues-and-a-closed-unmerged-pull-request-with-no-benchmark-and-no-named-production-adopter.md), [findings/no-sig-charter-or-kep-adopts-a-kubernetes-distribution-model-and-the-only-direct-source-is-aenix-s-own-post](findings/no-sig-charter-or-kep-adopts-a-kubernetes-distribution-model-and-the-only-direct-source-is-aenix-s-own-post.md), [examples/function-kro-v0-4-0-moved-onto-the-kro-v0-10-0-graph-engine-on-2026-11-26-with-one-listed-maintainer](examples/function-kro-v0-4-0-moved-onto-the-kro-v0-10-0-graph-engine-on-2026-11-26-with-one-listed-maintainer.md), [examples/aenix-describes-kuberoot-as-a-small-lab-tested-distribution-positioned-against-k3s-and-k0s](examples/aenix-describes-kuberoot-as-a-small-lab-tested-distribution-positioned-against-k3s-and-k0s.md), [examples/the-cozystack-cncf-sandbox-application-issue-87-was-closed-on-2024-08-20-over-governance-and-adopter-concerns](examples/the-cozystack-cncf-sandbox-application-issue-87-was-closed-on-2024-08-20-over-governance-and-adopter-concerns.md), [examples/kcp-generic-controlplane-aims-at-an-api-server-without-kubernetes-and-says-it-is-not-ready-for-production](examples/kcp-generic-controlplane-aims-at-an-api-server-without-kubernetes-and-says-it-is-not-ready-for-production.md), [decisions/build-platform-apis-on-resourcegraphdefinitions-or-track-the-alpha-graph-api](decisions/build-platform-apis-on-resourcegraphdefinitions-or-track-the-alpha-graph-api.md)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 0
- rationale: A targeted pass over existing kro, function-kro, kcp, and Cozystack pages with a verified dossier read from repositories, releases, and scraped pages on 2026-11-26. No existing claim was contradicted as fact, so no page was marked contradicted. The function-kro parity claim was already carried as the project's own and unverified, and the dossier refines it with a documented difference list. The docs FAQ wording about a dedicated controller per RGD was recorded as a conflict inside kro's own documentation and not as a wiki contradiction. Function-kro and kcp were promoted to active. All four gaps are still open and received Possible resolution notes. Two open todos name the part-4 and crossplane-ramp-up function-kro passages for a later outputs revision.

## [2026-11-26] ingest | Research dossier: gap cluster o6-platform-landscape
- source: [sources/research-gap-o6-platform-landscape](sources/research-gap-o6-platform-landscape.md)
- raw: `raw/research-gap-o6-platform-landscape.md` (sha256: caa824f6fb9e)
- pages touched: [entities/radius](entities/radius.md), [entities/score](entities/score.md), [entities/kratix](entities/kratix.md), [entities/backstage](entities/backstage.md), [entities/tofu-controller](entities/tofu-controller.md), [entities/terraform-operator](entities/terraform-operator.md), [findings/radius-maturity-and-governance-claims-rest-on-a-single-third-party-blog](findings/radius-maturity-and-governance-claims-rest-on-a-single-third-party-blog.md), [findings/the-backstage-kubernetes-plugin-matches-entities-to-cluster-objects-by-label-and-no-backstage-document-describes-an-operator-pattern](findings/the-backstage-kubernetes-plugin-matches-entities-to-cluster-objects-by-label-and-no-backstage-document-describes-an-operator-pattern.md), [comparisons/score-versus-radius-as-developer-facing-workload-abstractions](comparisons/score-versus-radius-as-developer-facing-workload-abstractions.md), [comparisons/tofu-controller-versus-terraform-operator-as-terraform-in-cluster-controllers](comparisons/tofu-controller-versus-terraform-operator-as-terraform-in-cluster-controllers.md), [comparisons/crossplane-versus-terraform-reconciliation-versus-plan-and-apply](comparisons/crossplane-versus-terraform-reconciliation-versus-plan-and-apply.md), [comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso](comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso.md), [comparisons/backstage-versus-port-versus-kratix-as-portal-and-orchestration-layers](comparisons/backstage-versus-port-versus-kratix-as-portal-and-orchestration-layers.md), [examples/kratix-promises-scatter-workloads-across-standard-pci-and-terraform-destinations](examples/kratix-promises-scatter-workloads-across-standard-pci-and-terraform-destinations.md), [examples/teams-with-large-terraform-estates-run-terraform-inside-the-cluster-with-tofu-controller-or-terraform-operator](examples/teams-with-large-terraform-estates-run-terraform-inside-the-cluster-with-tofu-controller-or-terraform-operator.md), `open-knowledge-gaps.md`, `todo.md`, `index.md`
- new pages: [sources/research-gap-o6-platform-landscape](sources/research-gap-o6-platform-landscape.md), 10 findings, 4 examples, and 1 decision (listed in `index.md`)
- contradictions raised: 1 (the Radius single-blog finding, now contradicted)
- fact conflicts: 0
- gaps drafted: 0
- rationale: A targeted pass over existing Radius, Score, Kratix, Backstage, tofu-controller, Terraform Operator, and Crossplane comparison pages with a verified dossier read from the CNCF landscape file, repositories, and the Kratix and Backstage documentation on 2026-11-26. Five open gaps received "Possible resolution" notes and none was closed. Five entities and two comparisons were promoted to active. Four open todos name tutorial passages in outputs/ for a later revision, and outputs/ was not edited.

## [2026-11-26] ingest | Research dossier: gap cluster o7-krm-functions
- source: [sources/research-gap-o7-krm-functions](sources/research-gap-o7-krm-functions.md)
- raw: `raw/research-gap-o7-krm-functions.md` (sha256: 35b3cd859ba9)
- pages touched: [entities/kpt](entities/kpt.md), [entities/kustomize](entities/kustomize.md), [entities/crossplane](entities/crossplane.md), [concepts/composition](concepts/composition.md), [findings/moving-kustomize-helm-inflation-to-krm-functions-needs-a-container-runtime-that-laptops-ci-and-argo-cd-often-lack](findings/moving-kustomize-helm-inflation-to-krm-functions-needs-a-container-runtime-that-laptops-ci-and-argo-cd-often-lack.md), [findings/composition-functions-add-moving-parts-that-must-be-healthy](findings/composition-functions-add-moving-parts-that-must-be-healthy.md), [comparisons/render-time-versus-controller-driven-abstraction-helm-kustomize-kpt-score-crossplane-kro-and-radius](comparisons/render-time-versus-controller-driven-abstraction-helm-kustomize-kpt-score-crossplane-kro-and-radius.md), [decisions/choose-automatic-or-manual-composition-update-policy](decisions/choose-automatic-or-manual-composition-update-policy.md), [sources/research-composition](sources/research-composition.md), open-knowledge-gaps, todo
- new pages: [sources/research-gap-o7-krm-functions](sources/research-gap-o7-krm-functions.md), 7 findings, 2 examples, and 1 decision (listed in `index.md`)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 0
- rationale: A targeted pass over the kpt, Kustomize, and Crossplane function pages with a verified dossier read from the KRM spec, kpt and Kustomize docs, Crossplane design documents, release notes, and docs on 2026-11-26. No existing claim was contradicted as fact, so no page was marked contradicted. The kpt page's idempotence definition and the Manual-pin rollout claim received correction notes, kpt was promoted to active, two open gaps received possible-resolution notes without closing, and one todo was appended for the crossplane-ramp-up function-pinning passage.

## [2026-11-26] ingest | Research dossier: gap cluster o8-crossplane-residuals
- source: [sources/research-gap-o8-crossplane-residuals](sources/research-gap-o8-crossplane-residuals.md)
- raw: `raw/research-gap-o8-crossplane-residuals.md` (sha256: 35c6f2fb6101)
- pages touched: [entities/upjet](entities/upjet.md), [entities/crossplane](entities/crossplane.md), [findings/provider-upgrades-leave-old-revisions-and-block-automatic-downgrades](findings/provider-upgrades-leave-old-revisions-and-block-automatic-downgrades.md), [examples/function-kro-runs-a-kro-resource-graph-as-a-crossplane-pipeline-step](examples/function-kro-runs-a-kro-resource-graph-as-a-crossplane-pipeline-step.md), [decisions/split-a-large-provider-into-families-or-filter-or-lazy-load-its-crds](decisions/split-a-large-provider-into-families-or-filter-or-lazy-load-its-crds.md), [findings/crossplane-core-strips-crd-schemas-from-its-cache-and-no-crossplane-performance-or-sharding-guide-was-found](findings/crossplane-core-strips-crd-schemas-from-its-cache-and-no-crossplane-performance-or-sharding-guide-was-found.md), open-knowledge-gaps, todo
- new pages: [sources/research-gap-o8-crossplane-residuals](sources/research-gap-o8-crossplane-residuals.md), 8 findings, 3 examples, and 1 decision (listed in `index.md`)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 0
- rationale: A targeted pass over the Upjet, Crossplane, provider-upgrade, function-kro, and scaling pages with a verified dossier read from the Crossplane docs, release notes, resolver source, the Upjet repository, and the function-kro source on 2026-11-26. No existing claim was contradicted as fact, so no page was marked contradicted. The Upjet entity's "not confirmed" runtime statement was replaced with the settled model, and the provider-upgrade finding was promoted to active. Four open gaps received "Possible resolution" notes and none was closed. Two open todos name passages in outputs/products/crossplane-ramp-up.md for a later revision, and outputs/ was not edited.

## [2026-11-26] ingest | Research dossier: gap cluster o9-cadence-and-staleness
- source: [sources/research-gap-o9-cadence-and-staleness](sources/research-gap-o9-cadence-and-staleness.md)
- raw: `raw/research-gap-o9-cadence-and-staleness.md` (sha256: eb353fed45cd)
- pages touched: [entities/config-connector](entities/config-connector.md), [findings/setting-a-config-connector-reconcile-interval-to-zero-switches-off-drift-correction-and-the-docs-call-it-irreversible](findings/setting-a-config-connector-reconcile-interval-to-zero-switches-off-drift-correction-and-the-docs-call-it-irreversible.md), [comparisons/drift-detection-mechanisms-across-tools](comparisons/drift-detection-mechanisms-across-tools.md), [comparisons/reconcile-cadence-and-off-switches-across-tools](comparisons/reconcile-cadence-and-off-switches-across-tools.md), [decisions/choosing-a-drift-check-interval-for-external-resources](decisions/choosing-a-drift-check-interval-for-external-resources.md), [findings/drift-detection-latency-is-the-interval](findings/drift-detection-latency-is-the-interval.md), [findings/kep-5647-lists-a-different-gate-shape-from-the-shipped-code-and-monitorinformerstaleness-is-not-found-in-kubernetes-source](findings/kep-5647-lists-a-different-gate-shape-from-the-shipped-code-and-monitorinformerstaleness-is-not-found-in-kubernetes-source.md), [findings/the-kubernetes-v1-36-staleness-blog-names-metrics-differently-from-the-changelog-and-source](findings/the-kubernetes-v1-36-staleness-blog-names-metrics-differently-from-the-changelog-and-source.md), [findings/stale-cache-and-double-action](findings/stale-cache-and-double-action.md), [concepts/informers-reflectors-and-workqueues](concepts/informers-reflectors-and-workqueues.md), [examples/kubernetes-v1-36-daemonset-statefulset-replicaset-and-job-controllers-skip-a-sync-until-the-cache-catches-up-with-their-own-write](examples/kubernetes-v1-36-daemonset-statefulset-replicaset-and-job-controllers-skip-a-sync-until-the-cache-catches-up-with-their-own-write.md), open-knowledge-gaps, todo
- new pages: [sources/research-gap-o9-cadence-and-staleness](sources/research-gap-o9-cadence-and-staleness.md), 8 findings, 4 examples, and 1 decision (listed in `index.md`)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 0
- rationale: A targeted pass over the Config Connector and Kubernetes staleness pages with a verified dossier read from the Config Connector repository at master commit 5cce7c7e, three Google Cloud documentation pages, Kubernetes source at v1.36.0, v1.37.0 and master, and KEP 5647 on 2026-11-26. No existing claim was contradicted as fact, so no page was marked contradicted. Three statements that the per-kind values were unread, or that MonitorInformerStaleness and BookmarkFunc were unconfirmed, received one-line correction notes, and two draft pages (the drift-interval decision and the drift-latency finding) were promoted to active. Three open gaps received "Possible resolution" notes and none was closed. Three open todos name passages in outputs/ for a later revision, and outputs/ was not edited.

## [2026-11-26] outputs | other-tool coverage pass
- dossiers ingested: 9 ([sources/research-gap-o1-argocd-flux-gitops](sources/research-gap-o1-argocd-flux-gitops.md), [sources/research-gap-o2-flux-internals](sources/research-gap-o2-flux-internals.md), [sources/research-gap-o3-gitops-provider-managed](sources/research-gap-o3-gitops-provider-managed.md), [sources/research-gap-o4-config-connector-ack](sources/research-gap-o4-config-connector-ack.md), [sources/research-gap-o5-kro-ecosystem](sources/research-gap-o5-kro-ecosystem.md), [sources/research-gap-o6-platform-landscape](sources/research-gap-o6-platform-landscape.md), [sources/research-gap-o7-krm-functions](sources/research-gap-o7-krm-functions.md), [sources/research-gap-o8-crossplane-residuals](sources/research-gap-o8-crossplane-residuals.md), [sources/research-gap-o9-cadence-and-staleness](sources/research-gap-o9-cadence-and-staleness.md)), seq 67 to 75
- pages created: 120 by the ingests (14, 12, 14, 16, 10, 16, 11, 13, 14), plus [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md) (the triage page); 1 page marked contradicted ([findings/radius-maturity-and-governance-claims-rest-on-a-single-third-party-blog](findings/radius-maturity-and-governance-claims-rest-on-a-single-third-party-blog.md))
- outputs revised: all 7 ([outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md), [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md), [outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics](outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md), [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md), [outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale](outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale.md), [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md), [outputs/products/crossplane-ramp-up](outputs/products/crossplane-ramp-up.md)); 36 open output todos were marked done after checking that every page cited in each Acceptance line appears in the output named; 1 output todo stays open (the flux-ramp-up WaitForTermination timeout passage was not revised)
- consistency fixes: in-place corrections were made inside the ingests (Radius and Score status, Flux HelmChart shard labeling, Flux image automation API version, Argo CD health-check mitigation, kro FAQ conflict recorded, kpt idempotence, Manual pinning and functionRef, Upjet runtime model, `--max-reconcile-rate` meaning, three Config Connector and KEP 5647 notes, Backstage Software Templates answer); at finalize only index.md gained the missing dispositions page
- gap dispositions ([findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md)): 35 gaps, 11 resolved-candidate, 19 partial, 5 still-open, 0 needs-different-source; no gap was closed
- todos: Batch 2 (P3) and Batch 2 (P3b) marked done; 4 follow-ups added (close the 11 resolved-candidate gaps, decide on the 19 partial and 5 still-open gaps, fetch the unreadable sources, review the contradicted Radius page); the open index was rebuilt to list the 21 open entries

## [2026-11-26] lint | k8s-platform-engineering
Structural lint over 927 content pages (concepts 27, entities 37, sources 67, examples 291, comparisons 56, decisions 54, findings 388, outputs 7). No transitions were applied automatically. Frontmatter drift, dangling links, orphans, supersede violations, thin concepts, and index drift are all zero (the dispositions page was added to index.md before the run); no page is a staleness candidate because every page was created on 2026-11-25 or 2026-11-26. Left for the user: 7 contradicted pages with Contradictions blocks (the new one is the Radius single-blog finding), and the known source-page integrity mismatch for sources/spotify-kubecon-2019-keynote-slides-with-notes, whose raw file is stored under a long title name. Facts and purpose headers are intact and neither file was touched; no gap was closed; the gaps file shows 40 closed and 87 open entries, none to escalate; stuck-gap and derived-artifact checks have nothing to report (no derived.json, no output pointer pages, first gaps cross 60 days around 2027-01-24).

## [2026-11-26] todo | split the other-tool manual-fetch todo
- dropped the umbrella todo and added 12 per-source todos for the unreadable sources listed in [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md)

## [2026-11-26] gaps | close | Adoption, observe-only, and ignore-differences controls
- closed by Eric Shamay
- resolution: Largely settled for Argo CD and Flux, with no observe-only mode found. `ignoreDifferences` (JSON pointer, JQ, `managedFieldsManagers`) is diff-only unless `RespectIgnoreDifferences=true` and then only for existing resources, Argo CD server-side apply uses `--force-conflicts`, and Flux `.spec.ignore` rules match every object when no target selector is given, with per-object `force` and `prune: disabled` annotations. Neither tool's pages read describe an observe-only mode like Crossplane Observe, and the closest equivalents are manual sync and the ApplicationSet create-only policy, which does not stop owner-reference deletion. See [findings/argo-cd-ignoredifferences-only-affects-the-diff-unless-respectignoredifferences-is-set-and-then-only-for-resources-that-already-exist](findings/argo-cd-ignoredifferences-only-affects-the-diff-unless-respectignoredifferences-is-set-and-then-only-for-resources-that-already-exist.md), [findings/a-flux-ignore-rule-without-a-target-selector-matches-every-object-the-kustomization-manages](findings/a-flux-ignore-rule-without-a-target-selector-matches-every-object-the-kustomization-manages.md), and [comparisons/exemption-and-ignore-controls-across-tools](comparisons/exemption-and-ignore-controls-across-tools.md).

## [2026-11-26] gaps | close | Config Connector namespaced versus cluster mode and deletion policies
- closed by Eric Shamay
- resolution: Mostly settled from Google documentation and source. Namespaced mode is the CRD default and the documented recommendation, it needs one `ConfigConnectorContext` per namespace, and cluster mode takes exactly one of `googleServiceAccount` or `credentialSecretName`. The deletion policy has two source values, `delete` and `abandon`, and only `abandon` changes the path in the direct and DCL controllers. A Google design document describes a child stuck on `DependencyNotFound` after its parent is deleted first. Not settled: whether the Terraform-based controller honors `abandon` (no branch found), whether the graceful-orphan-deletion proposal shipped, whether any documentation describes ordered teardown (none read), whether Argo CD cascade deletion honors sync waves, and whether the namespace project annotations or controller pods differ by mode (the manual-install page was not read). See [findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential](findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential.md), [findings/config-connector-deletion-policy-has-two-source-values-and-only-abandon-changes-the-delete-path-and-the-terraform-based-controller-path-is-unverified](findings/config-connector-deletion-policy-has-two-source-values-and-only-abandon-changes-the-delete-path-and-the-terraform-based-controller-path-is-unverified.md), and [findings/a-config-connector-design-document-says-a-child-whose-parent-was-deleted-first-sticks-on-dependencynotfound-and-no-read-documentation-describes-ordered-teardown](findings/a-config-connector-design-document-says-a-child-whose-parent-was-deleted-first-sticks-on-dependencynotfound-and-no-read-documentation-describes-ordered-teardown.md).

## [2026-11-26] gaps | close | Direct reads of Argo CD, Flux, ACK, and Config Connector failure modes
- closed by Eric Shamay
- resolution: Largely settled for the documented defaults. Argo CD automated sync (no prune and no self-heal by default, no retry for the same commit, 5 second self-heal delay, `manualDefaults` turns manual prune on, foreground propagation), Flux kustomize-controller (four `deletionPolicy` values, `WaitForTermination` gives up at the timeout, `ssa` and `force` limits), ACK (deletion-policy order, 10 hour drift default, two documentation sites that disagree on adoption maturity, cross-namespace default false from 2026-10-08 releases), and Config Connector known issues (1.132.0, 1.134.0, webhook TLS race before 1.134.1) were read from primary pages. Not settled: whether Argo CD cascade deletion honors waves and whether ACK feature-gate defaults match the new site in runtime source. See [findings/a-flux-waitfortermination-deletion-policy-gives-up-at-spec-timeout-and-lets-the-kustomization-be-deleted-while-a-provider-resource-may-still-be-finalizing](findings/a-flux-waitfortermination-deletion-policy-gives-up-at-spec-timeout-and-lets-the-kustomization-be-deleted-while-a-provider-resource-may-still-be-finalizing.md), [findings/the-ack-old-and-new-documentation-sites-disagree-on-adoption-maturity-and-cross-namespace-references-default-to-blocked-from-2026-10-08-releases](findings/the-ack-old-and-new-documentation-sites-disagree-on-adoption-maturity-and-cross-namespace-references-default-to-blocked-from-2026-10-08-releases.md), and [findings/config-connector-known-issues-record-a-webhook-tls-race-before-1-134-1-and-direct-reconciler-regressions-in-1-132-0-and-1-134-0](findings/config-connector-known-issues-record-a-webhook-tls-race-before-1-134-1-and-direct-reconciler-regressions-in-1-132-0-and-1-134-0.md).

## [2026-11-26] gaps | close | Primary-source status of Radius and Score
- closed by Eric Shamay
- resolution: Largely settled for status and governance. Both are CNCF Sandbox per the CNCF landscape file (Radius accepted 2024-04-16, Score 2024-07-08) and both sandbox issues passed their votes. All four Radius maintainers are Microsoft employees, its main-repository GOVERNANCE.md holds only a code-of-conduct pointer, and only channel 0.62 (v0.62.0, 2026-10-27) is supported. Score's maintainers span Oracle, an independent, Docker, and Checkly, and its sandbox application names Humanitec as the "sponsoring company". Not settled: no primary text says Humanitec created Score, and the radapp.io and score.dev documentation sites were not read, so what each tool does rests on READMEs. See [findings/radius-and-score-are-both-cncf-sandbox-projects-per-the-landscape-file-and-both-passed-sandbox-votes](findings/radius-and-score-are-both-cncf-sandbox-projects-per-the-landscape-file-and-both-passed-sandbox-votes.md), [findings/all-four-radius-maintainers-are-microsoft-employees-and-only-the-newest-minor-channel-is-supported](findings/all-four-radius-maintainers-are-microsoft-employees-and-only-the-newest-minor-channel-is-supported.md), and [findings/score-maintainers-span-four-employers-and-the-sandbox-application-names-humanitec-as-sponsoring-company](findings/score-maintainers-span-four-employers-and-the-sandbox-application-names-humanitec-as-sponsoring-company.md).

## [2026-11-26] gaps | close | Kratix Destination and GitStateStore mechanics
- closed by Eric Shamay
- resolution: Mostly settled from the Kratix reference documentation and the GitStateStore Go type. A Destination is a cluster-scoped record of a system Kratix writes documents to, with `dependencies` and `resources` directories and an immutable `filepath.mode`. A GitStateStore holds the repository, branch, auth method (`basicAuth`, `ssh`, `githubApp`), and an `insecure` field that defaults to true when unset. Scheduling is two-stage label matching with random selection among several matches and a documented precedence order. Not settled: the scheduler and work-creator source code was not read, and the vendor PCI example was not checked against it. See [findings/a-kratix-destination-writes-dependencies-and-resources-directories-and-its-filepath-mode-is-immutable](findings/a-kratix-destination-writes-dependencies-and-resources-directories-and-its-filepath-mode-is-immutable.md), [findings/kratix-schedules-in-two-stages-by-label-matching-and-picks-a-destination-at-random-when-several-match](findings/kratix-schedules-in-two-stages-by-label-matching-and-picks-a-destination-at-random-when-several-match.md), and [findings/the-kratix-gitstatestore-insecure-field-defaults-to-true-when-unset-in-the-go-type](findings/the-kratix-gitstatestore-insecure-field-defaults-to-true-when-unset-in-the-go-type.md).

## [2026-11-26] gaps | close | Maintenance status of tofu-controller and Terraform Operator
- closed by Eric Shamay
- resolution: Settled as of 2026-11-26. tofu-controller is community maintained at flux-iac with five active maintainers, releases through v0.17.0 (2026-11-16), and a last push on 2026-11-25. The Terraform Operator (now GalleyBytes) has had no release since v0.17.1 (2024-05-17) and no commit since 2025-12-09, with one author behind 196 of about 206 commits, and no deprecation notice was found. See [findings/tofu-controller-is-community-maintained-under-flux-iac-and-v0-17-0-removed-the-v1alpha1-api](findings/tofu-controller-is-community-maintained-under-flux-iac-and-v0-17-0-removed-the-v1alpha1-api.md) and [findings/terraform-operator-has-had-no-release-since-may-2024-and-is-effectively-single-maintainer](findings/terraform-operator-has-had-no-release-since-may-2024-and-is-effectively-single-maintainer.md).

## [2026-11-26] gaps | close | KRM function specification and runtime requirements
- closed by Eric Shamay
- resolution: Largely settled for the specification. The spec says a function MUST be a container exchanging a `ResourceList` over stdin and stdout, is decoupled from in-cluster components, and requires non-root capability and a non-zero exit on failure, see [findings/the-krm-functions-spec-requires-a-container-with-a-resourcelist-on-stdin-and-stdout-and-a-non-zero-exit-on-failure](findings/the-krm-functions-spec-requires-a-container-with-a-resourcelist-on-stdin-and-stdout-and-a-non-zero-exit-on-failure.md). kpt and Kustomize run functions without containers only through opt-in exec extensions, see [findings/kpt-and-kustomize-run-functions-without-containers-only-through-opt-in-exec-extensions-that-both-docs-discourage](findings/kpt-and-kustomize-run-functions-without-containers-only-through-opt-in-exec-extensions-that-both-docs-discourage.md). Not settled: Argo CD, Flux, and Helm-inflation constraints were not read, and no WASM or in-process runtime was searched for beyond the kpt and Kustomize pages.

## [2026-11-26] gaps | close | Crossplane function runner architecture history
- closed by Eric Shamay
- resolution: Largely settled for history. The alpha `xfn` sidecar (v1.11.0, 2023-01-31) was replaced in v1.14.0 (2023-11-01) by package-manager Deployments behind headless Services, xfn moved out of tree, and a "feat: remove xfn" commit is on main, see [findings/crossplane-moved-composition-functions-from-an-xfn-sidecar-in-v1-11-to-package-manager-deployments-in-v1-14](findings/crossplane-moved-composition-functions-from-an-xfn-sidecar-in-v1-11-to-package-manager-deployments-in-v1-14.md). The 2023 VSHN sidecar description and the design document describe different eras. Not settled: whether an xfn-like container wrapper is maintained, the exact function pod construction in source, and the controlled-rollout one-pager.

## [2026-11-26] gaps | close | Config Connector controller kind per resource
- closed by Eric Shamay
- resolution: Largely settled for the mapping. The mapping is the Go table `ControllerConfigStatic` in `pkg/controller/resourceconfig/static_config.go`, with 814 entries at master commit 5cce7c7e. By default controller it has Direct 539, Terraform 206, DCL 65 and 4 IAM-specific kinds (the dossier author's own count), 510 kinds support only Direct, 140 only Terraform and 50 only DCL, and 110 kinds support more than one controller. The controller-types page says "New resources use the direct controller by default. Existing resources are migrated regularly.", a namespace override beats the build-time default, and live CRD labels identify Terraform and DCL, with neither label meaning direct. Not settled: the table is published only in source, so there is no per-resource doc, and the release in which any kind migrated to direct was not found because release notes were not read. See [findings/config-connector-s-static-config-table-lists-814-kinds-and-sets-direct-as-the-default-for-539-of-them](findings/config-connector-s-static-config-table-lists-814-kinds-and-sets-direct-as-the-default-for-539-of-them.md), [findings/config-connector-routes-a-kind-to-its-controller-by-namespace-override-then-static-default-and-a-live-crd-label-shows-which-one-runs](findings/config-connector-routes-a-kind-to-its-controller-by-namespace-override-then-static-default-and-a-live-crd-label-shows-which-one-runs.md), [examples/config-connector-alloydbcluster-and-billingbudgetsbudget-show-kinds-that-support-more-than-one-controller](examples/config-connector-alloydbcluster-and-billingbudgetsbudget-show-kinds-that-support-more-than-one-controller.md), and [decisions/accept-the-build-time-controller-for-a-config-connector-kind-or-override-it-per-namespace-or-per-resource](decisions/accept-the-build-time-controller-for-a-config-connector-kind-or-override-it-per-namespace-or-per-resource.md).

## [2026-11-26] gaps | close | Config Connector reconcile interval and drift cadence
- closed by Eric Shamay
- resolution: Largely settled. The direct, Terraform-based and DCL-based reconcilers all requeue after success through one `JitteredReenqueue` function, so the controller kind alone does not change the default cadence, which is a 10-minute mean jittered between 5 and 15 minutes. The interval resolves from the Terraform service mapping, DCL metadata, IAM constants and then the default, and the annotation overrides all of them. Per-kind overrides exist only as five Terraform service-mapping entries (ComputeSSLCertificate 0, ServiceIdentity 0, ServiceUsage `Service` 3600, BigtableInstance 3600, BigtableTable 3600), no DCL entry sets a value, and 262 of 267 generated reference pages show 600. Drift detection is the reconcile itself, not a separate poll, and the failure backoff ceiling annotation works only for direct controllers from 1.160.0. Not settled: a measured drift latency on a live cluster, and whether a direct-controller kind that also has a Terraform mapping takes the mapping interval. See [findings/config-connector-direct-terraform-and-dcl-reconcilers-share-one-jittered-requeue-so-the-controller-kind-alone-does-not-change-the-cadence](findings/config-connector-direct-terraform-and-dcl-reconcilers-share-one-jittered-requeue-so-the-controller-kind-alone-does-not-change-the-cadence.md), [findings/config-connector-per-kind-reconcile-intervals-exist-only-as-five-terraform-service-mapping-overrides-and-262-of-267-reference-pages-show-600-seconds](findings/config-connector-per-kind-reconcile-intervals-exist-only-as-five-terraform-service-mapping-overrides-and-262-of-267-reference-pages-show-600-seconds.md), [findings/config-connector-has-no-separate-drift-poll-and-the-failure-backoff-annotation-works-only-for-direct-controllers-from-1-160-0](findings/config-connector-has-no-separate-drift-poll-and-the-failure-backoff-annotation-works-only-for-direct-controllers-from-1-160-0.md), [examples/config-connector-computesslcertificate-and-serviceidentity-set-a-reconcile-interval-of-zero-in-their-terraform-service-mappings](examples/config-connector-computesslcertificate-and-serviceidentity-set-a-reconcile-interval-of-zero-in-their-terraform-service-mappings.md), and [examples/config-connector-serviceusage-service-and-bigtable-instance-and-table-reconcile-hourly-by-service-mapping](examples/config-connector-serviceusage-service-and-bigtable-instance-and-table-reconcile-hourly-by-service-mapping.md).

## [2026-11-26] gaps | close | Kubernetes v1.36 staleness mitigation mechanisms and metrics
- closed by Eric Shamay
- resolution: Largely settled for names, gates and status. The counter `stale_sync_skips_total` (ALPHA, labels `group` and `resource`) is defined under `replicaset_controller`, `statefulset_controller`, `daemonset_controller` and `job_controller`, with the StatefulSet counter registered at v1.37.0 and not shown registered at v1.36.0, and the gauge is `informer_store_resource_version` (ALPHA, labels `name`, `group`, `version`, `resource`). The per-controller gates are Beta, default true from 1.36, and depend on client-go `AtomicFIFO`, and `StaleControllerConsistencyHPA` is already in v1.37.0, not only master. KEP 5647 is `implementable` with a beta v1.37 target, and its tracking issue is open with `lifecycle/stale` and no milestone. `MonitorInformerStaleness` and a handler-level `BookmarkFunc` are absent from v1.36.0, v1.37.0 and master source, and the KEP names no metrics. Not settled: whether either absent item lands in a later release, and the blog text, which was not re-read in this pass. See [findings/kubernetes-v1-37-0-already-carries-the-horizontal-pod-autoscaler-staleness-gate-and-every-per-controller-gate-depends-on-atomicfifo](findings/kubernetes-v1-37-0-already-carries-the-horizontal-pod-autoscaler-staleness-gate-and-every-per-controller-gate-depends-on-atomicfifo.md), [findings/monitorinformerstaleness-and-the-handler-bookmarkfunc-are-absent-from-kubernetes-v1-36-0-v1-37-0-and-master-source](findings/monitorinformerstaleness-and-the-handler-bookmarkfunc-are-absent-from-kubernetes-v1-36-0-v1-37-0-and-master-source.md), [findings/kep-5647-is-implementable-with-a-beta-v1-37-target-and-an-open-tracking-issue-labelled-lifecycle-stale](findings/kep-5647-is-implementable-with-a-beta-v1-37-target-and-an-open-tracking-issue-labelled-lifecycle-stale.md), and [examples/kubernetes-pull-request-143314-fixed-the-informer-store-resource-version-gauge-reporting-zero-before-a-store-recorded-a-version](examples/kubernetes-pull-request-143314-fixed-the-informer-store-resource-version-gauge-reporting-zero-before-a-store-recorded-a-version.md).

## [2026-11-26] todo | closed-gap todos done
- marked done the todos to close the resolved-candidate gaps of the mechanics and accuracy pass (14) and the other-tool coverage pass (11)

## [2026-11-26] todo | dropped the study guide todo
- dropped at the user's request; the study guide is no longer part of the plan

## [2026-11-26] ingest | Amazon EKS documentation: Resource composition with kro
- source: [sources/resource-composition-with-kro](sources/resource-composition-with-kro.md)
- raw: `raw/resource-composition-with-kro` (sha256: 1d5781610376)
- pages touched: [entities/kro](entities/kro.md), [entities/ack](entities/ack.md), [entities/argo-cd](entities/argo-cd.md), [examples/the-eks-kro-capability-composes-ack-s3-buckets-with-deployments-and-config-maps](examples/the-eks-kro-capability-composes-ack-s3-buckets-with-deployments-and-config-maps.md), [decisions/build-platform-apis-on-resourcegraphdefinitions-or-track-the-alpha-graph-api](decisions/build-platform-apis-on-resourcegraphdefinitions-or-track-the-alpha-graph-api.md), open-knowledge-gaps
- new pages: [sources/resource-composition-with-kro](sources/resource-composition-with-kro.md), [findings/the-amazon-eks-kro-overview-lists-resourcegraphdefinition-as-the-only-primary-resource-type-and-names-no-kro-version](findings/the-amazon-eks-kro-overview-lists-resourcegraphdefinition-as-the-only-primary-resource-type-and-names-no-kro-version.md)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 1
- rationale: A targeted pass using the markdown handler on an extensionless file holding the AWS vendor overview of managed kro. It confirms AWS's managed offering, the ACK and Argo CD integrations, and the enable path, and it settles nothing about scale, adopters, or version. Two open gaps received not-settled notes, one gap about the managed capability's kro version was drafted, and nothing was closed.

## [2026-11-26] ingest | bex.co blog post: kro Just Landed in CNCF's 'Adopt' Tier Next to Helm While Still Being Alpha Software
- source: [sources/bex-co-kro-radar-post](sources/bex-co-kro-radar-post.md)
- raw: `raw/bex-co-kro-radar-post` (sha256: 748c0bc7495e)
- pages touched: [entities/kro](entities/kro.md), [entities/backstage](entities/backstage.md), [entities/cluster-api](entities/cluster-api.md), [comparisons/hand-written-operator-versus-crossplane-composition-versus-kro](comparisons/hand-written-operator-versus-crossplane-composition-versus-kro.md), [decisions/choose-kro-crossplane-or-both-for-a-platform-abstraction-layer](decisions/choose-kro-crossplane-or-both-for-a-platform-abstraction-layer.md), [findings/kro-scale-evidence-is-two-open-issues-and-a-closed-unmerged-pull-request-with-no-benchmark-and-no-named-production-adopter](findings/kro-scale-evidence-is-two-open-issues-and-a-closed-unmerged-pull-request-with-no-benchmark-and-no-named-production-adopter.md), open-knowledge-gaps
- new pages: [sources/bex-co-kro-radar-post](sources/bex-co-kro-radar-post.md), [findings/one-blog-reports-that-the-cncf-and-slashdata-q1-2026-radar-rated-kro-adopt-from-a-survey-of-more-than-400-developers](findings/one-blog-reports-that-the-cncf-and-slashdata-q1-2026-radar-rated-kro-adopt-from-a-survey-of-more-than-400-developers.md), [examples/bex-co-weighs-a-kro-resourcegraphdefinition-against-a-hand-rolled-operator-for-a-cluster-api-paas-on-hetzner](examples/bex-co-weighs-a-kro-resourcegraphdefinition-against-a-hand-rolled-operator-for-a-cluster-api-paas-on-hetzner.md)
- contradictions raised: 0 (two discrepancy notes: the kro introduction date, and Backstage's CNCF level)
- fact conflicts: 0
- gaps drafted: 0
- rationale: A secondary blog post that reports a CNCF and SlashData radar the wiki had cited only second-hand. The post is now read in full and stays attributed to its author, the radar remains unread, and no named production adopter appears, so four open gaps received not-settled notes. Two minor discrepancies with existing pages were recorded as correction notes because the post is a weaker source than the pages it differs from.

## [2026-11-26] ingest | KubeCon talk on kcp by Yan Vegas of Accenture (auto-generated transcript)
- source: [sources/kcp-kubecon-talk](sources/kcp-kubecon-talk.md)
- raw: `raw/kcp-kubecon-talk` (sha256: d7a7a3fee0ab)
- pages touched: [entities/kcp](entities/kcp.md), [comparisons/tenancy-models-namespaces-vcluster-kcp](comparisons/tenancy-models-namespaces-vcluster-kcp.md), [concepts/crd-versioning-and-storage-migration](concepts/crd-versioning-and-storage-migration.md), [concepts/universal-control-plane](concepts/universal-control-plane.md), [examples/multi-tenant-api-hosting-with-kcp](examples/multi-tenant-api-hosting-with-kcp.md), [findings/no-sig-charter-or-kep-adopts-a-kubernetes-distribution-model-and-the-only-direct-source-is-aenix-s-own-post](findings/no-sig-charter-or-kep-adopts-a-kubernetes-distribution-model-and-the-only-direct-source-is-aenix-s-own-post.md), open-knowledge-gaps, todo
- new pages: [sources/kcp-kubecon-talk](sources/kcp-kubecon-talk.md), [examples/a-kcp-speaker-says-a-workspace-takes-about-a-second-to-create-where-a-managed-cluster-takes-half-an-hour-to-an-hour](examples/a-kcp-speaker-says-a-workspace-takes-about-a-second-to-create-where-a-managed-cluster-takes-half-an-hour-to-an-hour.md)
- contradictions raised: 0
- fact conflicts: 0
- gaps drafted: 1
- rationale: A short auto-generated transcript treated as the speaker's account, with recognition errors recorded under Limits. It agrees with the wiki's description of kcp and adds unmeasured timing claims and a note on per-version controllers for CRDs. It does not address the distribution model the earlier todo expected, so three open gaps received not-settled notes, one gap about the CVE the speaker mentioned was drafted, and one optional output todo was appended.

## [2026-11-26] ingest | Kubernetes blog: Using Finalizers to Control Deletion (Aaron Alpar, Kasten, 2021)
- source: [sources/kubernetes-finalizers-blog](sources/kubernetes-finalizers-blog.md)
- raw: `raw/kubernetes-finalizers-blog` (sha256: 31da0061e2fb)
- pages touched: [concepts/finalizers](concepts/finalizers.md), [concepts/owner-references-and-garbage-collection](concepts/owner-references-and-garbage-collection.md), [comparisons/background-foreground-and-orphan-propagation-modes](comparisons/background-foreground-and-orphan-propagation-modes.md), [decisions/remove-a-stuck-finalizer-by-force-or-repair-the-owning-controller](decisions/remove-a-stuck-finalizer-by-force-or-repair-the-owning-controller.md), [examples/stuck-terminating-namespace-fixed-through-the-finalize-subresource](examples/stuck-terminating-namespace-fixed-through-the-finalize-subresource.md), [findings/forcing-a-finalizer-off-skips-cleanup-and-can-leak-billing-resources-or-corrupt-data](findings/forcing-a-finalizer-off-skips-cleanup-and-can-leak-billing-resources-or-corrupt-data.md), [sources/research-finalizers](sources/research-finalizers.md), [sources/research-owner-references-and-garbage-collection](sources/research-owner-references-and-garbage-collection.md), open-knowledge-gaps
- new pages: [sources/kubernetes-finalizers-blog](sources/kubernetes-finalizers-blog.md), [examples/a-configmap-with-a-finalizer-no-controller-handles-stays-in-deletion-until-kubectl-patch-removes-the-finalizer-list](examples/a-configmap-with-a-finalizer-no-controller-handles-stays-in-deletion-until-kubectl-patch-removes-the-finalizer-list.md), [findings/the-2021-kubernetes-finalizers-blog-says-kubectl-cannot-set-the-propagation-policy-while-its-own-example-uses-cascade-orphan](findings/the-2021-kubernetes-finalizers-blog-says-kubectl-cannot-set-the-propagation-policy-while-its-own-example-uses-cascade-orphan.md), [findings/forcing-namespace-finalization-can-leave-orphan-objects-in-a-namespace-that-no-longer-exists-and-recreating-the-namespace-may-bring-them-back](findings/forcing-namespace-finalization-can-leave-orphan-objects-in-a-namespace-that-no-longer-exists-and-recreating-the-namespace-may-bring-them-back.md)
- contradictions raised: 0 (correction notes on two dossier source pages whose summaries of the blog the full text does not support, and one finding on the blog's own dated claim)
- fact conflicts: 0
- gaps drafted: 0
- rationale: The official blog post is now read in full after earlier summary-only citations. Its content agrees with the wiki's finalizer and propagation pages and adds a worked dead-finalizer example and a warning about orphans after forced namespace finalization. Two dossier summaries of it were wrong in detail and received correction notes, and the post's own statement that kubectl cannot set the propagation policy is recorded as dated. Three open gaps received notes and none was closed. No output passage was affected.

## [2026-11-26] ingest | Medium post: Navigating Config Connector Challenges (Michał Marszałek, 2023)
- source: [sources/medium-config-connector-pitfalls](sources/medium-config-connector-pitfalls.md)
- raw: `raw/medium-config-connector-pitfalls` (sha256: c5b9825d753a)
- pages touched: [findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering](findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering.md), [entities/config-connector](entities/config-connector.md), [entities/argo-cd](entities/argo-cd.md), [entities/terraform](entities/terraform.md), [comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso](comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso.md), [examples/argo-cd-sync-waves-order-crds-operators-and-workloads](examples/argo-cd-sync-waves-order-crds-operators-and-workloads.md), [decisions/remove-a-stuck-finalizer-by-force-or-repair-the-owning-controller](decisions/remove-a-stuck-finalizer-by-force-or-repair-the-owning-controller.md), open-knowledge-gaps
- new pages: [sources/medium-config-connector-pitfalls](sources/medium-config-connector-pitfalls.md), [examples/a-practitioner-ran-a-cronjob-that-removed-finalizers-from-config-connector-bigquery-tables-whose-dataset-was-deleted-first](examples/a-practitioner-ran-a-cronjob-that-removed-finalizers-from-config-connector-bigquery-tables-whose-dataset-was-deleted-first.md)
- contradictions raised: 0 (one discrepancy note on Argo CD deletion ordering against the wave-reversal record)
- fact conflicts: 0
- gaps drafted: 0
- rationale: A secondary practitioner post that the wiki had cited only through a brief extraction. The full text confirms the earlier summary, adds the sync-wave values, the two cited upstream issues, and the CronJob workaround, and stays attributed to its author. The post's statement that Argo CD has no deletion ordering differs from the wiki's wave-reversal record for pruning, so a discrepancy note was added and the stronger page was kept. Five open gaps received not-settled or partly-informative notes and none was closed.

## [2026-11-26] ingest | Medium post: Choosing between Terraform (OpenTofu) and Crossplane (Gavin Yap, 2025)
- source: [sources/medium-terraform-opentofu-crossplane](sources/medium-terraform-opentofu-crossplane.md)
- raw: `raw/medium-terraform-opentofu-crossplane` (sha256: 13ec64862460)
- pages touched: [comparisons/crossplane-versus-terraform-reconciliation-versus-plan-and-apply](comparisons/crossplane-versus-terraform-reconciliation-versus-plan-and-apply.md), [findings/no-neutral-comparison-of-crossplane-with-terraform-or-single-cloud-operators-was-found-and-the-independent-material-is-dated](findings/no-neutral-comparison-of-crossplane-with-terraform-or-single-cloud-operators-was-found-and-the-independent-material-is-dated.md), [findings/crossplane-adoption-needs-a-hosting-cluster-kubernetes-skills-and-platform-team-owned-abstractions](findings/crossplane-adoption-needs-a-hosting-cluster-kubernetes-skills-and-platform-team-owned-abstractions.md), [entities/crossplane](entities/crossplane.md), [entities/terraform](entities/terraform.md), [examples/superorbital-s-2022-evaluation-reported-no-terraform-plan-equivalent-for-crossplane](examples/superorbital-s-2022-evaluation-reported-no-terraform-plan-equivalent-for-crossplane.md), open-knowledge-gaps
- new pages: [sources/medium-terraform-opentofu-crossplane](sources/medium-terraform-opentofu-crossplane.md), [examples/a-practitioner-prefers-a-yaml-abstracted-opentofu-framework-with-gitlab-merge-requests-over-crossplane-and-a-portal](examples/a-practitioner-prefers-a-yaml-abstracted-opentofu-framework-with-gitlab-merge-requests-over-crossplane-and-a-portal.md), [findings/one-practitioner-reports-a-terraform-plan-that-showed-an-update-while-the-apply-recreated-the-resource-and-lost-data](findings/one-practitioner-reports-a-terraform-plan-that-showed-an-update-while-the-apply-recreated-the-resource-and-lost-data.md)
- contradictions raised: 0 (one correction note: the post's ControllerConfig recommendation does not apply to Crossplane v2)
- fact conflicts: 0
- gaps drafted: 1
- rationale: An opinion post by a Terraform and OpenTofu user who says he has not used Crossplane extensively, labeled secondary throughout. It adds practitioner objections, an anonymous plan-versus-apply anecdote, and an unverified Velero disaster recovery claim that became a drafted gap. It does not settle the neutral-comparison gap, so that gap and one other received not-settled notes, and nothing was closed. No output passage was affected.

## [2026-11-26] todo | fetched-source todos done
- marked done the five fetch todos for the KubeCon kcp transcript, the AWS EKS kro page, the bex.co kro radar post, the Medium Terraform, OpenTofu and Crossplane post, and the Medium Config Connector pitfalls post, each with an Outcome line naming its source page and seq (77 to 79, 81, 82)
- added an Outcome line to the open todo for the sources the mechanics and accuracy pass could not read, noting that the Kubernetes finalizers blog was fetched and ingested as seq 80; that todo stays open

## [2026-11-26] housekeeping | archived finished material
- moved 51 closed gaps to [open-knowledge-gaps-archive](open-knowledge-gaps-archive.md), 118 done and 2 dropped todos to [todo-archive](todo-archive.md), and 114 older log entries (bootstrap through Batch 1) to [log-archive](log-archive.md), all verbatim
- active files now: open-knowledge-gaps.md (79 open), todo.md (open todos only), log.md (Batch 2 onward)
- bare anchors that pointed across the split were rewritten to the archive file; CLAUDE.md documents the archive files

## [2026-11-26] outputs | review against the wiki
- page: [findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)
- outputs reviewed: all 7; 1,610 claims checked; 688 issues reported; 724 edits applied; 11 skipped; each document had four reviewers, one of them the single citation-fidelity reviewer
- verdicts: Part 5 passed verification; the other six needed a second fix round
- cross-document checks: 12 consistency issues and 24 link and wording issues found and fixed; 0 dangling wikilinks
- decisions needed: 1 (Flux five-minute origin speculation in Part 2)
- wiki problems recorded: 52 distinct pages or page pairs, each with an open todo; no wiki page other than the anchor files and the findings page was edited
- rationale: The outputs were checked against the wiki and revised in place so that each statement matches its supporting page and the prose follows the timeless-voice contract. No gap was closed.

## [2026-11-26] housekeeping | wikilinks converted to markdown links
- converted 15,249 wikilinks in 943 files to relative markdown links so GitHub renders them as clickable links; outputs/ and raw/ keep their wikilinks
- added bin/gh_links.py (--dry-run, --write, --check, --refresh-anchors), a Link convention section in CLAUDE.md, a README section, and a converter step in the workflow scripts

## [2026-11-26] todo | lint and markdown links
- added a todo: sticki-lint orphan and dangling-link checks only recognize wikilinks; use bin/gh_links.py --check until fixed

## [2026-11-27] housekeeping | sidebar sections
- each published document now expands in the sidebar into its sections: nav_sections in .sticki-publish.json, a sections list emitted by bin/build_site.py, and theme overrides in site_overlay/

## [2026-11-27] outputs | trimmed to principles and design
- Scope: the seven outputs were trimmed so they teach principles, design and architecture and no longer carry configuration values, version numbers, release dates, commit, issue and pull request references, resolved bugs, or tables that compare tools across configuration values. This log is the only place that records what was trimmed.
- part-1-core-architectural-principles: 37 passages removed, 45 rewritten, 1 table removed (the cadence table, replaced by a prose paragraph on what each tool compares).
- part-2-krm-and-api-machinery: 43 passages removed, 81 rewritten, no tables removed.
- part-3-controller-and-operator-mechanics: 36 passages removed, 86 rewritten, no tables removed.
- part-4-platform-abstractions: 56 passages removed, 52 rewritten, no tables removed (the design comparison table was kept).
- part-5-platform-architecture-principles-and-operating-at-scale: 41 passages removed, 117 rewritten, no tables removed.
- flux-ramp-up: 36 passages removed, 65 rewritten, no tables removed (the mechanism and feature table was kept).
- crossplane-ramp-up: 18 passages removed, 73 rewritten, no tables removed.
- Judgment call: incident stories (Skyscanner, Spotify, Reddit, Zalando, OpenAI, Jetstack) were kept at year level because each teaches an architectural lesson, and their clock times, durations, versions and counts were dropped. Single-product bug stories that rest on one reporter or a later fix were removed.
- Judgment call: order-of-magnitude scale figures (hundreds of clusters, thousands of CRDs) were kept as structural evidence, while per-CRD memory, request counts, defaults, flags and intervals were removed. Example manifests keep placeholders in place of concrete intervals.
- Judgment call: design contrasts were kept, such as Argo CD prune and self-heal being opt-in, fail-closed versus fail-open webhooks, and the Crossplane v1 versus v2 composite scope, stated without values or versions.
- Judgment call: wikilink slugs that contain version, issue or stage words were left unchanged because slugs are link targets. A strict build reported no link warnings.
- Limitation: Part 1 was read in full, and the other six documents were checked with pattern sweeps and context reads, so a subtle leftover could remain in prose that was not read line by line.

## [2026-11-27] outputs | Resource Graphs and Ordering: Dependencies, Readiness and Convergence
- Wrote outputs/topics/resource-graphs-and-ordering.md using the ramp-up methodology. It is about 12,600 words in 13 top-level sections, and its status is draft, so the published site omits it until it is promoted.

## [2026-11-27] housekeeping | outputs grouped into section folders
- outputs moved into outputs/k8s-platform-rampup/, outputs/products/ and outputs/topics/; each group is a top-level sidebar section (K8S Platform Rampup, Products, Topics) and document URLs are unchanged
- links to the documents, the lint, the writing workflow and the maintenance workflows were updated for the new paths

## [2026-11-27] outputs | Figure 1 in Part 1
- added an Excalidraw diagram of the four GitOps delivery topologies (Argo CD hub, argocd-agent, Flux per-cluster controllers, Flux remote Kustomization) as outputs/figures/gitops-delivery-topologies.excalidraw and .svg, embedded as Figure 1 in Part 1
- the site build now copies embedded images into the published site

## [2026-11-27] outputs | diagrams for Parts 1 to 5
- drew 38 diagrams from the reviewed opportunity list and inserted them into Parts 1 to 5 as Figures 1.1 to 5.7 (Part 1 includes the earlier GitOps delivery topologies figure); each is an Excalidraw file, a matching SVG and a JSON spec in outputs/figures/
- added bin/figure_gen.py (spec to Excalidraw and SVG, with layout checks) and the draw-figures workflow

## [2026-11-28] outputs | Topics page diagrams and Home explainer
- added seven diagrams to Resource Graphs and Ordering (Figures 1 to 7) with the same generator and review process as Parts 1 to 5
- added a "How these guides are made" explainer on the Home page linking to the wiki repository
- added methodologies/drawing-diagrams-with-excalidraw.md and generalized the figure workflows to stand-alone documents

## [2026-12-07] repair | hub pass: five hubs split into facets, review findings frozen, sources tidied, cross-page references linked
One-time hub pass (sticki-wiki 1.13.0, owner decision OD-17a), reviewed by the owner on a clone first. Pre-pass tag: `pre-hub-pass-2026-12-07` (c54b3a4).

- Split into an overview plus facets, one op each: `entities/kro` (4 facets), `entities/crossplane` (6), `entities/argo-cd` (6), `entities/flux` (5), `entities/config-connector` (5). Sections moved byte for byte; the strict prose check showed 0 lost units, 04_dangling 0 new findings, and `verify --full` the same findings as before the pass.
- Froze the three review findings: `findings/outputs-review-2026-11-26`, `findings/other-tool-coverage-pass-gap-dispositions`, `findings/mechanics-and-accuracy-pass-gap-dispositions`.
- Moved sources over the cap of 20 into the generated Sources tail: `entities/ack` (8), `entities/cluster-api` (13).
- This op: seven passages pointed "above" or "below" at a section the split moved to another page; each now links the facet section. Replaces, word for word: "see the o9 section below" (entities/config-connector); "are covered in the sections below from the composite resources dossier" and "are covered in the released-version section below" (entities/kro); "see the v2.5 verification section below" (entities/crossplane/crossplane-reconciliation); "section above says" (entities/config-connector/config-connector-reconciliation); "see the released-version section below" (entities/kro/kro-controller); "what the correction section above already recorded" (entities/kro/kro-releases-and-adoption).

## [2026-12-09] migrate | events-2: event journal converted to schema 2
- migration: events-2 (schema-2 journal)
- lines converted: 83 (dialect 0 0, 1 without the 1.11.0 fields 83, 1 with them 0)
- seq_dup lines: 48 (seq 47)
- seq gaps kept: none
- old sha256: 1e133f4e24f559773bd3ed893287b2da499cb13f3578a79a0678aa02cb9458d3
- new sha256: eab03fa07d076157689c0a16476f3a4941bb04289dc48e585b81588896d63b10
- (seq, ts, source_id, op) multiset sha256: 1887b53b49108a86b64c970d50c301300745e55c1477945ee3f5544fd5137d52
- tag: pre-2.0.0-2026-12-09

## [2026-12-09] migrate | links-1: 14822 link(s) converted in 977 file(s)
- converted by case: to-wikilink 12926, to-path 0, to-relative 1896
- forms: to-relative path 1895, to-relative root-file 1, to-wikilink page 12781, to-wikilink root-file 145
- moved edges: 0
- left: 209 (non-md 46, same-page 163)
- left by the plan (leave): 0
- frozen: pages written: findings/mechanics-and-accuracy-pass-gap-dispositions.md, findings/other-tool-coverage-pass-gap-dispositions.md, findings/outputs-review-2026-11-26.md
- delivered outputs written: outputs/k8s-platform-rampup/part-1-core-architectural-principles.md, outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md, outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md, outputs/k8s-platform-rampup/part-4-platform-abstractions.md, outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale.md, outputs/products/crossplane-ramp-up.md, outputs/products/flux-ramp-up.md
- tag: pre-2.0.0-2026-12-09
- plan: sha256 2b70b73f280e25079fccafc9c1e34801b699ae4f2e21d7c25b7bef1e0aa4045f

## [2026-12-09] repair | 2.0.0 repair: link rule text, gh_links.py removed, outputs toolchain for relative links
2.0.0 hand-edit repair for the k8s wiki (spec: Migration of the live wikis, step 8, and the k8s CLAUDE.md link rule; owner rulings of 2026-12-09: README one-sentence replacement, every gh_links.py reference removed). Outputs keep relative links, so the outputs toolchain stops treating wikilinks as the stored form and the gh_links.py conversion step goes.

Files changed:
- CLAUDE.md: link paragraph replaced by the 2.0.0 rule text; last sentence of the Archive files paragraph.
- README.md: the gh_links.py lines (the Links in the wiki section body) replaced by one sentence pointing at CLAUDE.md.
- bin/gh_links.py: deleted.
- bin/lint_outputs.py: clean() removes a relative link whose text equals its slug; new ERROR relative-link; ERROR wikilink-in-outputs replaces ERROR wikilink.
- methodologies/writing-ramp-up-outputs.md: evidence handling, Further reading, checklist and Companions line now state relative links.
- methodologies/drawing-diagrams-with-excalidraw.md: check step 4 drops gh_links.py.
- workflows/write-ramp-up-output.js: PROSE_RULES slug allowance, link-citation wording, PREFIX constant, section prompt, assembly prompt, lens A, lens D, finalize step 2.
- workflows/build-wiki.js, mechanics-and-accuracy-pass.js, other-tool-coverage-pass.js, close-evidence-gaps.js, review-outputs-against-wiki.js: gh_links.py steps removed.

todo.md t-20261126-a2e4 (open), which says to run bin/gh_links.py --check, is dropped in its own todo op after this one, with the reason as its outcome.

- replaces: "GitHub does not render Obsidian-style wikilinks, so the stored form of every link in the wiki is a relative Markdown link whose text is the path as it was written, for example `[examples/foo](../examples/foo.md)`, with `[page#heading](page.md#heading-id)` for headings (heading ids include the ` — status: ...` suffix that gap and todo headings carry, so closing a gap changes its id). The sticki skills and page-writer agents still write `[[wikilinks]]`; after any operation that writes pages, run `python3 -I bin/gh_links.py --write` to convert them, then `python3 -I bin/gh_links.py --check` (it must exit 0). `python3 -I bin/gh_links.py --refresh-anchors` repairs anchors whose heading status changed. `raw/` (immutable) and `outputs/` keep their wikilinks, because `bin/build_site.py` resolves the output links for the Pages site. Frontmatter, fenced code and inline code are never converted." with "Outside `outputs/`, every link is stored as a path-form wikilink: `[[folder/slug]]`, `[[folder/slug|text]]` when the text differs from the path, and `[[folder/slug#Heading text|text]]` for a heading. github.com does not render wikilinks, so on github.com these links show as plain text; read the published Pages site (https://eshamay.github.io/k8s-platform-engineering/) for clickable links. The site publishes `outputs/`, and its links to other pages open their source on github.com; to follow links between pages outside `outputs/`, open the wiki in Obsidian. `outputs/` is the exception: its pages store relative Markdown links, `[text](../folder/slug.md)` with `#heading-id` for a heading, so they are clickable on github.com and on the site, whose build resolves them. The sticki skills write these forms, so no conversion step runs after an operation. Frontmatter keeps wikilinks in every folder, and `raw/` is never edited."  [CLAUDE.md (Link convention paragraph)]
- replaces: "Anchor links to an archived entry use the form `[[open-knowledge-gaps-archive#slug]]` or `[[todo-archive#slug]]`." with "Anchor links to an archived entry name the heading: `[[open-knowledge-gaps-archive#<heading text>]]` or `[[todo-archive#<heading text>]]`."  [CLAUDE.md (Archive files, last sentence)]
- replaces: "GitHub does not render wikilinks, so links in the wiki are stored as relative Markdown links. The sticki skills still write `[[wikilinks]]`; after any operation that writes pages run: \n  \n ``` \n python3 -I bin/gh_links.py --write    # convert wikilinks \n python3 -I bin/gh_links.py --check    # verify every link and anchor (exit 0 means clean) \n ``` \n  \n `outputs/` and `raw/` are not converted (the Pages build resolves the wikilinks in `outputs/`). After closing a gap or todo, `python3 -I bin/gh_links.py --refresh-anchors` repairs anchors whose heading status suffix changed." with "Links are stored as the Link convention section of `CLAUDE.md` describes. No conversion step runs after an operation."  [README.md (Links in the wiki section body, gh_links.py lines)]
- replaces: "Cite with wikilinks to the pages that support the paragraph, as `[[findings/some-page]]`; outputs keep wikilinks because the Pages build resolves them." with "Cite with relative Markdown links to the pages that support the paragraph, as `[findings/some-page](../findings/some-page.md)` from `outputs/<slug>.md` and `../../` from a group folder; outputs keep relative links because they are clickable on github.com and on the Pages site."  [methodologies/writing-ramp-up-outputs.md (5. Evidence handling)]
- replaces: "**Further reading.** Wikilinks to the pages relied on, grouped by kind" with "**Further reading.** Relative links to the pages relied on, grouped by kind"  [methodologies/writing-ramp-up-outputs.md (6. Document skeleton, item 8)]
- replaces: "Every wikilink resolves; every cited page says what the sentence says." with "Every relative link resolves; every cited page says what the sentence says."  [methodologies/writing-ramp-up-outputs.md (checklist)]
- replaces: "- Before the commit, run python3 -I bin/gh_links.py --write from the wiki root so every [[wikilink]] you wrote becomes a relative markdown link that GitHub renders (it never touches raw/ or outputs/), then run python3 -I bin/gh_links.py --check and fix anything it reports; stage the files it changed that belong to this ingest. Complete" with "- Write links in the stored form that the Link convention in CLAUDE.md gives (path-form wikilinks outside outputs/); no conversion step runs. Complete"  [workflows/build-wiki.js]
- replaces: "- Before the commit, run python3 -I bin/gh_links.py --write from the wiki root so every [[wikilink]] you wrote becomes a relative markdown link that GitHub renders (it never touches raw/ or outputs/), then run python3 -I bin/gh_links.py --check and fix anything it reports; stage the files it changed that belong to this ingest. Complete" with "- Write links in the stored form that the Link convention in CLAUDE.md gives (path-form wikilinks outside outputs/); no conversion step runs. Complete"  [workflows/mechanics-and-accuracy-pass.js]
- replaces: "- Before the commit, run python3 -I bin/gh_links.py --write from the wiki root so every [[wikilink]] you wrote becomes a relative markdown link that GitHub renders (it never touches raw/ or outputs/), then run python3 -I bin/gh_links.py --check and fix anything it reports; stage the files it changed that belong to this ingest. Complete" with "- Write links in the stored form that the Link convention in CLAUDE.md gives (path-form wikilinks outside outputs/); no conversion step runs. Complete"  [workflows/other-tool-coverage-pass.js]
- replaces: "- Before the commit, run python3 -I bin/gh_links.py --write from the wiki root so every [[wikilink]] you wrote becomes a relative markdown link that GitHub renders (it never touches raw/ or outputs/), then run python3 -I bin/gh_links.py --check and fix anything it reports; stage the files it changed that belong to this ingest. Complete" with "- Write links in the stored form that the Link convention in CLAUDE.md gives (path-form wikilinks outside outputs/); no conversion step runs. Complete"  [workflows/close-evidence-gaps.js]
- replaces: "6. First run python3 -I bin/gh_links.py --write from the wiki root so every [[wikilink]] you wrote becomes a relative markdown link that GitHub renders (it never touches raw/ or outputs/), then run python3 -I bin/gh_links.py --check and fix anything it reports; then stage explicit paths only" with "6. Stage explicit paths only"  [workflows/mechanics-and-accuracy-pass.js]
- replaces: "6. First run python3 -I bin/gh_links.py --write from the wiki root so every [[wikilink]] you wrote becomes a relative markdown link that GitHub renders (it never touches raw/ or outputs/), then run python3 -I bin/gh_links.py --check and fix anything it reports; then stage explicit paths only" with "6. Stage explicit paths only"  [workflows/other-tool-coverage-pass.js]
- replaces: "6. First run python3 -I bin/gh_links.py --write from the wiki root so every [[wikilink]] you wrote becomes a relative markdown link that GitHub renders (it never touches raw/ or outputs/), then run python3 -I bin/gh_links.py --check and fix anything it reports; then stage explicit paths only" with "6. Stage explicit paths only"  [workflows/close-evidence-gaps.js]
- replaces: "4. Before committing, run python3 -I bin/gh_links.py --write from the wiki root so every [[wikilink]] you wrote becomes a relative markdown link that GitHub renders (it never touches raw/ or outputs/), then run python3 -I bin/gh_links.py --check and fix anything it reports; then commit serially" with "4. Commit serially"  [workflows/review-outputs-against-wiki.js]
- replaces: "2. Run python3 -I ' + WIKI + '/bin/gh_links.py --check and python3 ' + WIKI + '/bin/build_site.py --strict from ' + WIKI + ' and report both (" with "2. Run python3 ' + WIKI + '/bin/build_site.py --strict from ' + WIKI + ' and report the result ("  [workflows/write-ramp-up-output.js]
- replaces: "`bin/lint_outputs.py` checks the mechanical rules; `bin/gh_links.py` keeps wiki links clickable." with "`bin/lint_outputs.py` checks the mechanical rules; outputs store relative Markdown links to other pages, which are clickable on github.com and on the Pages site."  [methodologies/writing-ramp-up-outputs.md]
- replaces: "`python3 -I bin/lint_outputs.py <document>`, `python3 -I bin/gh_links.py --check`, `python3 bin/build_site.py --strict`" with "`python3 -I bin/lint_outputs.py <document>` (it reports a relative link that does not resolve), `python3 bin/build_site.py --strict`"  [methodologies/drawing-diagrams-with-excalidraw.md]

## [2026-12-03] schema-change | bounded read order
- CLAUDE.md read order: replaced whole-file reads of index.md and open-knowledge-gaps.md with sticki-wiki 1.7.0 bounded lookups.

## [2026-12-03] schema-change | correct three source hashes
- The recorded sha256 prefixes of three research dossiers did not match their raw files: research-gap-m3-status-conditions 07099fedb0c8 -> 07099fedb0c0, research-declarative-vs-imperative 570767ba4094 -> 570767ba4095, research-gap-g3-reconcile-defaults b7be72012393 -> b7be7201239c.
- Replaced in the source pages and in every page that copied them. Earlier log entries and events keep the old values.

## [2026-12-10] ingest | Crossplane docs: Crossplane Pods guide
- source: https://docs.crossplane.io/latest/guides/crossplane-pods/ (crossplane/docs master, `content/master/guides/pods.md` at f980fe4ab435, read through gh api). Closes the Pods guide entry of t-20261126-e191 (status unchanged).
- raw: raw/crossplane-pods-guide (sha256: acc73d5ef3c1)
- pages touched: entities/crossplane/crossplane-reconciliation, entities/crossplane/crossplane-packages-and-scale, comparisons/reconcile-cadence-and-off-switches-across-tools, findings/crossplane-poll-interval-defaults-differ-by-layer-with-one-minute-in-core-and-runtime-and-ten-minutes-in-upjet-providers, findings/the-crossplane-v2-5-docs-describe-max-reconcile-rate-as-a-rate-but-source-treats-it-as-a-worker-pool-size-alias, decisions/single-replica-versus-leader-election, findings/duplicate-work-from-replicas-without-leader-election, concepts/managed-resource
- new pages: sources/crossplane-pods-guide, findings/crossplane-watches-managed-resources-for-spec-changes-and-deletion-but-polls-them-to-see-external-drift, findings/crossplane-real-time-compositions-watch-every-composed-resource-and-switch-off-poll-interval-for-composites, findings/the-crossplane-admin-and-edit-clusterroles-grant-full-access-to-every-secret-in-the-cluster
- contradictions raised: 0 (the guide's default of 10 per second versus the source default of 100 workers was added to the existing docs-versus-source finding, which stays active)
- fact conflicts: none
- gaps drafted: 1 (Crossplane real-time compositions default and stage); evidence noted on g-20261125-3c0f, g-20261125-014e, g-20261125-a18b
- rationale: the page was unreadable by scrape; the master copy confirms poll and sync defaults and adds the watch-versus-poll split, real-time compositions, the RBAC manager and ClusterRoles, and opt-in leader election.

## [2026-12-10] ingest | kro KREP-004: RGD ownership and deletion protection (closed unmerged proposal)
- source: https://github.com/kubernetes-sigs/kro/pull/763 (KREP-004 proposal file, closed unmerged)
- raw: raw/kro-krep-004 (sha256: 52120e2d21a0)
- pages touched: findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory, entities/kro/kro-deletion, comparisons/how-tools-garbage-collect-owner-references-inventory-and-finalizers, findings/mechanics-and-accuracy-pass-gap-dispositions
- new pages: sources/kro-krep-004, findings/kro-krep-004-proposed-garbage-collection-of-the-generated-crd-and-an-admission-policy-guarding-rgd-deletion-but-the-pull-request-was-closed-unmerged
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: 1 (release that added the RGD owner reference on the CRD, released allowCRDDeletion semantics)
- rationale: unmerged proposal recorded as a design statement; pull request metadata and the v0.10.0 Helm chart checked read-only to state what is and is not in a release

## [2026-12-10] ingest | kro KREP-014: resource lifecycles (closed unmerged proposal)
- source: https://github.com/kubernetes-sigs/kro/pull/1091 (KREP-014 proposal file at PR head f7b5bda; PR closed unmerged 2026-11-16)
- raw: raw/kro-krep-014 (sha256: d4dc964e9c09)
- pages touched: entities/kro/kro-deletion, comparisons/how-tools-garbage-collect-owner-references-inventory-and-finalizers, findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory, findings/mechanics-and-accuracy-pass-gap-dispositions
- new pages: sources/kro-krep-014, findings/kro-krep-014-proposed-a-cel-lifecycle-field-for-retain-and-migration-but-the-pull-request-was-closed-unmerged-and-released-kro-uses-a-deletion-policy
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: none
- rationale: Read the closed KREP-014 proposal (todo t-20261126-e191) and replaced every "KREP-014 not read" line. Marked as an unmerged proposal throughout and compared with the released alpha deletionPolicy from PR 1445.
- replaces: "KREP-014 was not read" / "not read" wording on four pages

## [2026-12-10] ingest | Config Connector docs: Choosing an installation type
- source: Config Connector docs, Choosing an installation type, https://docs.cloud.google.com/config-connector/docs/concepts/installation-types
- raw: raw/config-connector-installation-types (sha256: a5e3cf36b072)
- pages touched: entities/config-connector/config-connector-deletion, comparisons/crossplane-versus-cloud-vendor-add-ons-ack-config-connector-and-aso, decisions/scope-provider-credentials-per-namespace-or-cluster-wide, findings/the-gke-config-connector-add-on-can-lag-the-latest-release-by-12-months-or-more-and-google-discourages-it-for-production, findings/config-connector-namespaced-mode-is-the-crd-default-and-needs-one-configconnectorcontext-per-namespace-while-cluster-mode-takes-exactly-one-credential, findings/mechanics-and-accuracy-pass-gap-dispositions
- new pages: sources/config-connector-installation-types, two findings on installation types and identity
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: 0 (note added to g-20261125-3042: the page does not cover field managers or server-side apply)
- rationale: the guessed ways-to-install URL is 404; the real page was read in full. It covers install types and identity, not the m4 server-side apply question.

## [2026-12-10] ingest | Config Connector docs: Managing and deleting resources
- source: https://docs.cloud.google.com/config-connector/docs/how-to/managing-deleting-resources
- raw: raw/config-connector-managing-deleting-resources (sha256: 6f882062213d)
- pages touched: examples/config-connector-acquires-an-existing-google-cloud-resource-by-name, entities/config-connector/config-connector-deletion, findings/mechanics-and-accuracy-pass-gap-dispositions
- new pages: sources/config-connector-managing-deleting-resources, findings/config-connector-acquires-by-name-or-id-only-service-generated-id-kinds-need-resourceid-and-three-kinds-cannot-be-acquired
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: none
- rationale: first full read of the page earlier dossiers cited through a summarizing fetch; the todo's guessed URL returns 404

## [2026-12-10] ingest | crossplane-runtime issue 1150: Connect() before the WasDeleted check (full thread)
- source: crossplane-runtime issue 1150, full thread (https://github.com/crossplane/crossplane-runtime/issues/1150)
- raw: raw/crossplane-runtime-issue-1150 (sha256: 7b3ad0642913)
- pages touched: examples/crossplane-runtime-issue-1150-reports-a-rejected-providerconfigusage-create-in-a-terminating-namespace-blocking-managed-resource-deletion-for-hours, findings/crossplane-protects-providerconfigs-while-managed-resources-terminate-but-the-credentials-secret-behind-them-is-still-unprotected, findings/a-credentials-secret-without-a-finalizer-can-vanish-before-managed-resources-finish-cleanup, entities/crossplane/crossplane-deletion, findings/mechanics-and-accuracy-pass-gap-dispositions
- new pages: sources/crossplane-runtime-issue-1150
- contradictions raised: none
- fact conflicts: none
- gaps drafted: none (note added to g-20261125-c996)
- rationale: todo t-20261126-e191 asked for the full thread behind a source the mechanics pass read only in part. The example page was rewritten from the full thread and the 1113 interaction was added.

## [2026-12-10] ingest | OneUptime blog: How to Use Finalizers in Custom Controllers for Cleanup Logic
- source: https://oneuptime.com/blog/post/2026-02-09-finalizers-custom-controllers-cleanup/view (OneUptime vendor blog, Nawaz Dhandala, 2026-02-09)
- raw: raw/oneuptime-finalizers-custom-controllers (sha256: 63595790863c)
- pages touched: concepts/finalizers, findings/cleanup-that-always-errors-or-assumes-the-external-resource-exists-strands-the-object, findings/a-finalizer-added-after-the-delete-request-is-too-late-and-new-ones-are-refused, examples/kubebuilder-reconcile-adds-a-finalizer-before-external-work-and-removes-it-after-cleanup, findings/mechanics-and-accuracy-pass-gap-dispositions
- new pages: sources/oneuptime-finalizers-custom-controllers
- contradictions raised: none
- fact conflicts: none
- gaps drafted: finalizer-based deletion of in-cluster dependents versus owner references
- rationale: secondary vendor blog that corroborates the primary-source controller pattern; no new concept, finding or comparison page because the primary sources already cover its claims. Todo t-20261126-e191 row for the OneUptime post resolved in the dispositions table.

## [2026-12-10] ingest | Flux source-controller docs: OCIRepository v1 API
- source: Flux source-controller OCIRepository v1 spec, https://github.com/fluxcd/source-controller/blob/main/docs/spec/v1/ocirepositories.md at 3d5214d0b48a
- raw: raw/flux-ocirepository-docs (sha256: c82ad7bd43e8)
- pages touched: entities/flux, entities/flux/flux-adoption, entities/flux/flux-architecture-and-scale, findings/flux-verifies-cosign-and-notation-signatures-on-oci-artifacts-while-the-argo-cd-pages-read-document-no-oci-signature-verification, decisions/git-versus-oci-as-the-canonical-source, examples/flux-d2-gitless-gitops-fleet-with-signed-oci-artifacts, findings/mutable-remote-references-change-what-a-commit-renders, findings/other-tool-coverage-pass-gap-dispositions
- new pages: sources/flux-ocirepository-docs, findings/an-ocirepository-follows-a-mutable-tag-by-resolved-digest-and-only-a-digest-reference-pins-the-artifact, findings/ocirepository-signature-verification-reruns-on-a-key-or-policy-change-but-not-on-a-rotation-of-the-public-sigstore-trust-roots
- contradictions raised: none
- fact conflicts: none
- gaps drafted: none (evidence noted on g-20261125-e797)
- rationale: todo t-20261126-51e6, the spec moved from fluxcd/website to the source-controller repository; the full text replaces earlier fragment quotes. The page does not say how Kustomization or HelmRelease consume the Artifact.

## [2026-12-10] ingest | Flux fluxcd/flux2 release history and minor-release notes
- source: Flux fluxcd/flux2 release history, https://github.com/fluxcd/flux2/releases (plus v2.2.0 release body read through gh api)
- raw: raw/flux-release-history (sha256: 1dc65cb45743)
- pages touched: entities/flux/flux-reconciliation, entities/flux/flux-adoption, sources/research-gap-b1-recheck-flux-k8s
- new pages: sources/flux-release-history, findings/flux-publishes-a-minor-release-every-three-to-five-months-and-removes-deprecated-apis-about-two-years-after-deprecating-them
- contradictions raised: none
- fact conflicts: none
- gaps drafted: none (note added to g-20261125-e6fe)
- rationale: settled the v2.2.0 drift-detection claim (t-20261126-cbec) from the v2.2.0 release notes; existing release dates in the wiki matched the tag list; the "no longer a controller-wide feature gate" wording was dropped because the notes do not support it

## [2026-12-10] ingest | Flux adopters list (fluxcd/website data files)
- source: Flux adopters list, https://fluxcd.io/adopters/ (fluxcd/website data/adopters at commit 8692e419ef59)
- raw: raw/flux-adopters (sha256: b8607eb07423)
- pages touched: entities/flux/flux-adoption, entities/flux/flux-architecture-and-scale, examples/the-flux-adopters-data-file-lists-xenit-sortlist-tietoevry-nexxiot-soulcycle-and-luma-health-among-others-with-no-write-ups
- new pages: sources/flux-adopters
- contradictions raised: none
- fact conflicts: none
- gaps drafted: none (note added to g-20261125-feca)
- rationale: closes t-20261126-8e1e evidence need; counts 127 Flux, 36 Flagger, 81 legacy entries (244) and states what a self-reported logo list does not show; replaces the unreproducible "more than 200 organizations" figure on the Flux pages with the 127-entry count and removes the correction note from the adopters section; todo added for the part-1 output paragraph
- replaces: "Correction note" paragraph in flux-adoption; "more than 200 organizations" sentence in flux-architecture-and-scale

## [2026-12-10] ingest | Argo CD user guide: Sync Phases and Waves (resource hooks)
- source: https://github.com/argoproj/argo-cd/blob/master/docs/user-guide/sync-waves.md (with the stub docs/user-guide/resource_hooks.md), argoproj/argo-cd commit 7dd93473823a50d2b5bb4f6c133d355a441e246b
- raw: raw/argo-cd-sync-phases-waves-and-hooks (sha256: 543bc858d66b)
- pages touched: entities/argo-cd, entities/argo-cd/argo-cd-apply-and-health, entities/argo-cd/argo-cd-deletion, examples/argo-cd-sync-waves-order-crds-operators-and-workloads, comparisons/ordering-models-flux-argo-cd-kro-crossplane, findings/argo-cd-self-heal-runs-a-partial-sync-that-skips-hooks-according-to-one-author-so-a-migration-hook-can-be-missed, findings/other-tool-coverage-pass-gap-dispositions
- new pages: sources/argo-cd-sync-phases-waves-and-hooks, comparisons/argo-cd-phases-and-waves-versus-flux-dependson-health-checks-and-wait, 3 findings (PreSync hook drawbacks, ttlSecondsAfterFinished, PreDelete and PostDelete failure), 2 examples (db-migrate hook, ingress-nginx Skip)
- contradictions raised: none
- fact conflicts: none
- gaps drafted: argo-cd-self-heal-versus-selective-sync-for-hooks-and-the-predelete-hook-release
- rationale: todo t-20261126-d04c, hooks half. resource_hooks.md is now a stub and the hooks text lives in sync-waves.md. The ApplicationSet half is still to fetch.

## [2026-12-10] ingest | Argo CD user guide: Sync Phases and Waves (resource hooks), replaced text
- source: https://github.com/argoproj/argo-cd/blob/master/docs/user-guide/sync-waves.md
- raw: raw/argo-cd-sync-phases-waves-and-hooks (sha256: 543bc858d66b)
- pages touched: entities/argo-cd
- new pages: none
- contradictions raised: none
- fact conflicts: none
- gaps drafted: none
- rationale: addendum to the entry above for the rewrite check
- replaces: entities/argo-cd.md "## Ordering model" (the old text named only PreSync, Sync and PostSync and said a failure in any wave stops the sync; the new text adds the other phases, the wave default and delay, and limits the failure rule to hooks, as the full guide states) and "## To research" (the old text said the sync-waves page was read only through a summarizing fetch; it has now been read in full)

## [2026-12-10] ingest | Argo CD ApplicationSet overview and Generators overview
- source: Argo CD operator-manual ApplicationSet index.md and Generators.md at argoproj/argo-cd@7dd93473823a, https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/
- raw: raw/argo-cd-applicationset-generators (sha256: 57d011ce3892)
- pages touched: entities/argo-cd/argo-cd-integrations, findings/applicationset-generators-have-documented-limits-matrix-takes-two-children-nesting-is-once-and-pull-request-polling-defaults-to-30-minutes, findings/other-tool-coverage-pass-gap-dispositions
- new pages: sources/argo-cd-applicationset-generators, findings/an-applicationset-turns-fleet-membership-into-generator-data-and-the-generated-applications-are-ordinary-applications, examples/an-applicationset-list-generator-fans-one-guestbook-template-out-to-three-clusters, comparisons/argo-cd-applicationset-generators-versus-flux-multi-cluster-patterns
- contradictions raised: none
- fact conflicts: none
- gaps drafted: none (note added to g-20261125-a344)
- rationale: closes the ApplicationSet half of todo t-20261126-d04c and adds the Argo CD half of the hub-and-spoke comparison with Flux

## [2026-12-10] ingest | function-kro README, fn.go, engine.go, graph engine executors
- source: https://github.com/crossplane-contrib/function-kro at e31601535601dafbb06e9ce530012b4e78ab2176 (README, fn.go, engine.go, executor.go, crossplane.go; simple.go omitted)
- raw: raw/function-kro-engine.md (sha256: 29c9755883e9)
- pages touched: entities/function-kro (repair for t-20261126-38ff), findings/function-kro-lists-documented-behavioral-differences-from-upstream-kro-so-its-full-parity-claim-reads-as-same-engine-with-gaps
- new pages: sources/function-kro-engine, findings/function-kro-replaces-kro-s-apply-step-with-an-executor-that-emits-crossplane-desired-state
- contradictions raised: none
- fact conflicts: none
- gaps drafted: none (note added to g-20261125-767b)
- rationale: the code shows which kro features run inside the function and where the executor differs; the entity page now states them directly
- replaces: entity section "Update from the o5 dossier" reworded as "Parity with kro"

## [2026-12-10] ingest | Crossplane package API types: revision_types.go and package_types.go
- source: https://github.com/crossplane/crossplane/blob/main/apis/pkg/v1/revision_types.go and package_types.go (commit 179431d8eb1c), plus function_types.go read via gh api
- raw: raw/crossplane-package-revision-types (sha256: 7badf81a84d8)
- pages touched: findings/crossplane-activation-policy-and-history-defaults-are-documented-for-providers-and-configurations-and-were-not-found-for-functions, findings/provider-upgrades-leave-old-revisions-and-block-automatic-downgrades, entities/crossplane/crossplane-packages-and-scale, findings/other-tool-coverage-pass-gap-dispositions
- new pages: sources/crossplane-package-revision-types, findings/crossplane-package-types-put-activation-and-history-policy-on-the-package-and-desired-state-and-revision-number-on-the-revision
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: 0 (evidence noted on g-20261125-b74e)
- rationale: todo t-20261126-22b9 asked for the renamed package revision type files; the types settle that Functions share the revisionActivationPolicy and revisionHistoryLimit fields, and the dispositions rows for both halves of the todo were updated.

## [2026-12-10] ingest | kro-crossplane-eks-idp-lab (suzuki0430): README and kro/Crossplane manifests
- source: https://github.com/suzuki0430/kro-crossplane-eks-idp-lab at commit d607397747f2172bf05fec30cddcaccd0320e1f9 (personal lab, README in Japanese)
- raw: raw/kro-crossplane-eks-idp-lab (sha256: f0aca2c3a492)
- pages touched: findings/no-documentation-was-found-of-a-standalone-kro-controller-feeding-a-crossplane-composite-and-function-kro-s-readiness-link-is-unlocated, entities/kro/kro-releases-and-adoption
- new pages: sources/kro-crossplane-eks-idp-lab, examples/kro-resource-graph-composes-crossplane-managed-resources-and-reads-their-status-in-a-third-party-lab
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: 0 (note added to g-20261125-a9a9)
- rationale: the manifests wire kro and Crossplane managed resources together (not a composite), so an example page was created; status flows from managed resources into the kro instance.

## [2026-12-10] ingest | Giant Swarm blog: GitOps with Flux (2021 account of choosing Flux over Argo CD)
- source: https://www.giantswarm.io/blog/gitops-with-flux-giant-swarm (Ross Fairbanks, Giant Swarm, 2021-11-09)
- raw: raw/giantswarm-argocd-to-flux (sha256: ef2855105a31)
- pages touched: entities/flux/flux-adoption, entities/argo-cd/argo-cd-adoption, comparisons/flux-versus-argo-cd-isolation-ordering-and-interface-according-to-a-vendor-blog, findings/other-tool-coverage-pass-gap-dispositions
- new pages: sources/giantswarm-argocd-to-flux, examples/giant-swarm-chose-flux-over-argo-cd-in-2021-because-of-its-multi-tenancy-requirements
- contradictions raised: none (the post's conclusion and its adoption choice differ on multi-tenancy, noted in prose and dated)
- fact conflicts: none
- gaps drafted: none; evidence noted on g-20261125-acc1
- rationale: first named Argo CD-to-Flux account, from todo t-20261126-5312; claims dated 2021 because both tools have changed

## [2026-12-10] ingest | Cluster API v1.15.0 release notes (final, 2026-12-08)
- source: Cluster API v1.15.0 release notes, https://github.com/kubernetes-sigs/cluster-api/releases/tag/v1.15.0 (published 2026-12-08, not a prerelease)
- raw: raw/cluster-api-v1-15-0-release (sha256: 864fd109904e)
- pages touched: findings/cluster-api-v1-15-0-final-was-not-released-on-2026-11-26-so-every-v1-15-statement-is-a-release-candidate-claim (superseded), findings/the-cluster-api-machine-health-check-short-circuit-is-off-by-default-so-remediation-is-unbounded-until-a-threshold-is-set, findings/cluster-api-clusterclass-maturity-labels-disagree-across-doc-versions-and-the-original-proposal-still-says-provisional, findings/cluster-api-v1-14-0-lists-four-breaking-changes-and-schedules-v1beta1-and-docker-removals, findings/a-non-working-kubelet-on-the-etcd-leader-blocks-cluster-api-control-plane-remediation, examples/cluster-api-v1-15-0-rc-0-promotes-clustertopology-to-beta-and-adds-cel-health-check-rules, examples/cluster-api-v1beta2-machine-health-check-short-circuits-remediation-and-hands-off-to-external-controllers, examples/cluster-api-clusterclass-expands-a-small-topology-into-many-machine-and-infrastructure-objects, examples/cluster-api-machine-health-check-replaces-failed-nodes, examples/cluster-api-kubeadm-control-plane-remediation-must-preserve-etcd-quorum-and-has-its-own-retry-controls, entities/cluster-api
- new pages: sources/cluster-api-v1-15-0-release, findings/cluster-api-v1-15-0-shipped-on-2026-12-08-with-clustertopology-at-beta-and-the-mhc-short-circuit-still-off-by-default
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: none
- rationale: v1.15.0 final shipped, so the release-candidate finding is marked superseded by a new finding instead of rewritten. The MachineHealthCheck short-circuit default (100 percent, off by default) and the Beta ClusterTopology gate were rechecked at the v1.15.0 tag with read-only gh api on the types file, the user guide and pkg/features/features.go, and both hold. A search of outputs/ found no release-candidate or feature-gate wording, so one confirmation todo was added.

## [2026-12-10] ingest | Cluster API v1.15.0 release notes (final, 2026-12-08), replaced text
- source: Cluster API v1.15.0 release notes, https://github.com/kubernetes-sigs/cluster-api/releases/tag/v1.15.0
- raw: raw/cluster-api-v1-15-0-release (sha256: 864fd109904e)
- pages touched: entities/cluster-api
- new pages: none
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: none
- rationale: continuation of the entry above, recording the reworded unit.
- replaces: entities/cluster-api.md section "Release status and recheck on 2026-11-26" said v1.15.0 final does not exist and named v1.14.4 as the newest stable release. The new text says v1.15.0 was published on 2026-12-08 and keeps the rc.0, `main` and tag agreement on the MachineHealthCheck fields and the Beta `ClusterTopology` gate. Reason: v1.15.0 shipped.

## [2026-12-10] ingest | tofu-controller v0.17.0 release
- source: tofu-controller v0.17.0 release (https://github.com/flux-iac/tofu-controller/releases/tag/v0.17.0), plus read-only lookups of CHANGELOG.md, go.mod, runner.Dockerfile, runner-base.Dockerfile, Makefile and README.md at the tag
- raw: raw/tofu-controller-v0-17-0-release (sha256: af7080c3e9dd5cd1769008f1c4f043941afab73e72d81c1134077fb50baea2b8)
- pages touched: entities/tofu-controller, findings/tofu-controller-is-community-maintained-under-flux-iac-and-v0-17-0-removed-the-v1alpha1-api, examples/tofu-controller-v0-17-0-removed-the-v1alpha1-api-on-2026-11-16
- new pages: sources/tofu-controller-v0-17-0-release
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: none
- rationale: repair for t-20261126-c701. The runner bundles OpenTofu 1.12.1 by default and no file at the tag states a Flux pairing. A follow-up todo covers three other pages that still name the 0.16 pairing.
- replaces: the 0.16 pairing statement and the correction note in entities/tofu-controller; the earlier-note sentence in the finding

## [2026-12-10] ingest | Crossplane issue 3037: external-create-pending block
- source: https://github.com/crossplane/crossplane/issues/3037 (body, comments and timeline via the GitHub API)
- raw: raw/crossplane-issue-3037 (sha256: a729fea92bc4)
- pages touched: examples/provider-restart-blocks-a-crossplane-resource-on-external-create-pending, findings/an-ambiguous-create-result-halts-reconciliation-until-a-human-intervenes
- new pages: sources/crossplane-issue-3037
- contradictions raised: 0
- fact conflicts: none
- gaps drafted: 0
- rationale: Repairs todo t-20261126-19d1. The issue is crossplane/crossplane 3037, not an Upjet issue. It is closed as not planned by github-actions[bot] after going stale, so the status is confirmed and read as an inactivity close.
- replaces: the example's note that the not-planned status was unconfirmed

## [2026-12-10] ingest | Crossplane blog: Composition Functions in Production (VSHN, December 2023)
- source: Crossplane blog, "Composition Functions in Production", Tobias Brunner (VSHN), 13 Dec 2023, https://blog.crossplane.io/composition-functions-in-production/ (VSHN republished it on vshn.ch on 2024-01-09; not ingested separately)
- raw: raw/vshn-composition-functions-in-production (sha256: fbd451e1c084)
- pages touched: examples/vshn-appcat-sells-self-service-databases-queues-and-object-storage-through-composition-functions, findings/a-composition-function-that-omits-a-resource-from-its-desired-state-deletes-it, findings/crossplane-moved-composition-functions-from-an-xfn-sidecar-in-v1-11-to-package-manager-deployments-in-v1-14
- new pages: sources/vshn-composition-functions-in-production
- contradictions raised: none
- fact conflicts: none
- gaps drafted: none
- rationale: Repair for t-20261126-2af5. The tenure figure is dated to December 2023, the Swiss description is attributed to the author bio, and the primary post is cited with the dossier. Added function design, runner and migration detail.
- replaces: the example's undated "roughly three years" and unattributed Swiss statements

## [2026-12-10] todo | done | t-20261126-e191
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-51e6
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-8e1e
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-d04c
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-9d1b
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-22b9
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-69fe
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-5312
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-e45d
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-9ae0
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-c701
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-19d1
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-2af5
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-cbec
- marked done; outcome recorded

## [2026-12-10] todo | done | t-20261126-38ff
- marked done; outcome recorded

## [2026-12-10] repair | Commit the Giant Swarm source page left out of seq 100
- page: sources/giantswarm-argocd-to-flux
- rationale: the seq 100 ingest commit (6b32c87) carried the raw file, example, index entry and event, but left the source page itself untracked. This commits the page unchanged.

## [2026-12-10] repair | Remove the speculative folklore attribution from the Flux jitter finding
- todo: t-20261126-5c41
- pages: findings/flux-controllers-jitter-reconcile-intervals-by-plus-or-minus-5-percent-by-default
- rationale: Removed earlier-page narration and the unverified folklore attribution; jitter facts and the code-comment example stay.
- replaces: "The earlier wiki pages said ... was not read" narration, restated as plain facts without the history.
- replaces: "That example may feed the five-minute folklore ... unverified" speculation, replaced by a pointer to the finding on the origin of the five-minute wording.

## [2026-12-10] repair | Remove correction narration and the unreproducible adopter count from the Flux entity
- todo: t-20261126-0434
- pages: entities/flux/flux-reconciliation
- rationale: Removed correction narration and the stale "jitter value was not read" statements; facts restated directly.
- replaces: "Correction 2026-11-26:" prefix and "2026-11-26 verification settles" opener, fact kept as plain statements.
- replaces: "jitter whose value was not read", now states the 5 percent symmetric default with a link to the jitter finding.
- replaces: "Correction note ... replaced in place above ... is now answered ... confirmed ... was not rechecked and stays unverified", rewritten as present-tense statements; the v2.2.0 sentence now follows the verified release notes already cited in the Helm drift section.

## [2026-12-10] repair | Remove update narration from the Flux concepts five-minute finding
- todo: t-20261126-7995
- pages: findings/the-flux-concepts-page-says-five-minutes-by-default-but-the-kustomization-and-helmrelease-references-require-the-interval-and-set-no-default
- rationale: Folded the update's facts into the sections where the open points had been and deleted the update-narration section.
- replaces: "origin of the five-minute wording ... was not traced", replaced by the 2022-08-10 docs-commit origin with a link to the finding.
- replaces: "(the jitter value was not read)", replaced by the 5 percent default jitter with a link.
- replaces: "Update from the Flux and Kubernetes recheck" section; its facts now live in the two sections above, and the remaining re-read note is research process, not a fact about Flux.

## [2026-12-10] repair | Update the persistent-volume statements around the Flux source-controller artifacts
- todo: t-20261126-e355
- pages: findings/the-stock-flux-source-controller-keeps-artifacts-in-an-emptydir-with-one-minute-retention-so-a-restart-rebuilds-them, examples/flux-controllers-expose-worker-concurrency-and-helm-cache-size-as-tuning-knobs
- rationale: The finding now states the vertical scaling page's persistent-volume recommendation with its two digest sources; the example links to the finding.
- replaces: "no document was read on persistent alternatives such as a PVC" and "Treat the restart behavior as likely and not confirmed", replaced by the persistent-volume recommendation; the /data-to-emptyDir mapping stays labeled as inference.

## [2026-12-10] repair | Remove history wording from the Flux Kustomization finalizer finding
- todo: t-20261126-d614
- pages: findings/flux-kustomization-uses-finalizers-fluxcd-io-and-removes-it-even-when-waitfortermination-times-out
- rationale: Removed history wording about earlier pages and research-process phrasing; behavior and evidence scope kept.
- replaces: "This corrects a reading in earlier pages that ..." rewritten as a direct statement of the bounded wait.
- replaces: "were read, on 2026-11-26" and "was not read" research-process phrasing in Evidence limits, rewritten as scope statements.

## [2026-12-10] repair | Remove verification wording from the helm-controller override-manager finding
- todo: t-20261126-c60e
- pages: findings/helm-controller-has-had-a-repeatable-override-manager-flag-since-v1-5-0-and-it-is-unrelated-to-helm-v4-server-side-apply
- rationale: Folded both Update sections into the body and removed verification wording; the flag, version, Helm v4 relation and ordering facts are stated directly.
- replaces: "The wiki should therefore not describe the flag as a consequence of Helm 4", replaced by the fact plus the v1.5.0 release context.
- replaces: "is now confirmed ... no longer community-only claims" verification wording and the "What this settles" heading, now "Version and relation to the kustomize-controller flags".
- replaces: "did not test ... not read in this pass" text and the "What it does not settle" heading, answered by the m4 dossier; now "Ordering relative to the dry-run". The line that the dossier read only the changelog and main.go is dropped as research-process wording.
- replaces: "Update from the Flux and Kubernetes recheck" section; its facts are in Observation and the ordering section.
- replaces: "Update from the m4 dossier" section; its facts are in the ordering section.

## [2026-12-10] repair | Remove verification wording from the HelmChart shard label finding
- todo: t-20261126-5f8e
- pages: findings/a-flux-helmchart-generated-from-a-helmrelease-takes-its-shard-label-from-spec-chart-metadata-labels
- rationale: The page had no literal "now verified" phrase; the one piece of verification wording ("is not verified") now states what the docs leave undocumented.
- replaces: "so the exact error a user would see is not verified", replaced by a plain statement that the docs do not describe the symptom.

## [2026-12-10] repair | Remove pass wording from the Flux image automation kinds finding
- todo: t-20261126-53d7
- pages: findings/flux-image-automation-kinds-are-image-toolkit-fluxcd-io-v1-with-older-versions-still-in-the-api-directory
- rationale: The page had no "later pass" or "settled" wording; its research-process phrasing in the evidence-limits section now states what the sources show.
- replaces: "The dossier did not read ... It read the ... spec page but not ... verified only for ImagePolicy", rewritten as statements about the sources; the gaps are unchanged.

## [2026-12-10] repair | Remove accumulation wording from the Flux composite tracking finding
- todo: t-20261126-99c5
- pages: findings/flux-tracks-composite-resources-through-its-inventory-and-kstatus-or-cel-health-checks-and-documents-no-owner-reference-recipe-or-kro-guidance
- rationale: The page had no "now holds enough reports" phrase; research-process wording now states the evidence, the inference and the absence of guidance directly.
- replaces: "The dossier infers ... so the inference is UNVERIFIED", restated as an inference from the inventory design that no Flux page states.
- replaces: "was found ... absent from what was read", restated as a statement about the documentation and sources.

## [2026-12-10] repair | Describe evidence and not research passes in the o3 pass Flux postmortem finding
- todo: t-20261126-20fb
- pages: findings/the-o3-pass-found-no-flux-postmortem-and-no-new-named-gitops-outage-and-the-ack-3152-and-3153-reproductions-ran-on-kind-with-moto
- rationale: Body now states what the sources show and the reproduction conditions without describing research passes; title and slug left unchanged on the drafter's instruction.
- replaces: "The 2026-11-26 provider-managed pass searched ... found no new first-party account" and "were not re-verified here", restated as statements about the sources and as not independently checked.
- replaces: "remains Skyscanner", now "is Skyscanner"; the claim is unchanged.

## [2026-12-10] repair | Fix the self-contradiction in the Upjet async-operation finding
- todo: t-20261126-4ea1
- pages: findings/upjet-and-crossplane-runtime-source-still-reports-reconcilesuccess-while-an-async-operation-runs
- rationale: Fold the pull request 8080 correction into "Related v2 changes" and remove the self-contradicting correction section.
- replaces: "Related v2 changes" sentence saying only the title of pull request 8080 was read, replaced by what the pull request covers.
- replaces: The "Pull request 8080 does not change this" correction section, folded into "Related v2 changes"; its b1 recheck citation moved to the end of that paragraph.

## [2026-12-10] repair | Consolidate the Crossplane v1 claims versus v2 composites comparison
- todo: t-20261126-9c1b
- pages: comparisons/crossplane-v1-claims-versus-v2-namespaced-composite-resources
- rationale: Give one claims statement, cite the 404 finding for the claims page path, and drop correction and verification-pass wording.
- replaces: Summary sentence saying claims are removed for new-style XRDs, replaced by one statement that also covers legacy composites.
- replaces: "closes the earlier doubt about claim support in v2" in Reading the table, removed as process wording.
- replaces: Correction narrative and "Further verified points" in the dated update section, restated in timeless voice under the heading "Claims and the v1 XRD API"; no claim or citation dropped.

## [2026-12-10] repair | Tighten the Crossplane v2.4 and v2.5 memory example
- todo: t-20261126-7be6
- pages: examples/crossplane-v2-4-and-v2-5-cut-memory-on-clusters-with-hundreds-to-two-thousand-crds
- rationale: Fold the dated confirmation section into the measurement bullets and remove "dossier" process wording.
- replaces: The "Release-note and docs confirmation (2026-11-26)" section, folded into the Reported measurements bullets (safe-start zero-replica note and the 3 MiB per CRD figure with the 300 MiB large-provider estimate).
- replaces: Two Reported measurements bullets reworded to carry their release-note or docs source and the b1 recheck citation.
- replaces: "The dossier found no" in What is still missing, restated as a fact about the sources.

## [2026-12-10] repair | Remove the corrects-earlier-statements section wording from the Crossplane entity
- todo: t-20261126-3456
- pages: entities/crossplane/crossplane-compositions, entities/crossplane/crossplane-deletion
- rationale: Remove corrects-earlier-statements and dossier wording from the v2.5 section of the Crossplane compositions facet and fix stale statements on management policies, Operations and scaling guidance.
- replaces: "verified dossier ... and corrects earlier statements on this page" lead sentence, replaced by a plain statement of what the section records.
- replaces: "Correction on management policies and deletion" label and the history of the earlier statement, restated as a direct fact.
- replaces: "Earlier text here relied on a CNCF community blog" sentence on Operations, removed.
- replaces: "scale dossier's statement ... is superseded" history, restated as the current fact.
- replaces: "only a CNCF community blog describes" Operations in the four-layers section, stale since the v2.5 docs mark Operations alpha.
- replaces: crossplane-deletion statement that managementPolicies override deletionPolicy, scoped to the v1.20 page and pointed at the v2.5 resolver behavior.
- replaces: "correction recorded 2026-11-26, see below" parenthetical in crossplane-deletion, replaced by a link to the v2.5 section.

## [2026-12-10] todo | done | t-20261126-aae4
- todo: t-20261126-aae4
- outcome: closed with no page edits; the wording was on entities/crossplane/crossplane-compositions, repaired by t-20261126-3456.

## [2026-12-10] repair | Reconcile the LegacyCluster XRD scope finding with the 404 finding
- todo: t-20261126-b2e8
- pages: findings/the-crossplane-xrd-docs-list-legacycluster-beside-v2-scopes-although-it-exists-only-on-the-v1-xrd-api
- rationale: Point the Mitigations section at the 404 finding, since the v1 claims page lives only at a versioned path.
- replaces: Mitigations paragraph reworded to add one sentence citing the 404 finding; nothing dropped.

## [2026-12-10] repair | Repair the concurrency and cache memory controls comparison
- todo: t-20261126-d5dd
- pages: comparisons/concurrency-and-cache-memory-controls-across-flux-argo-cd-and-crossplane
- rationale: Rewrite the Crossplane worker-concurrency and external-load cells from v2.5.0 source, replace the page-history warning blocks with the real docs-versus-source note, and return the page to active.
- replaces: Worker concurrency cell saying --max-reconcile-rate bounds MaxConcurrentReconciles; v2.5.0 source makes it an alias of --max-concurrent-reconciles, a worker pool of 100.
- replaces: External load control cell calling --max-reconcile-rate a per-second cap, replaced by the XR circuit breaker and the worker pool explanation.
- replaces: Reading the table claim that Crossplane's reconcile rate is its cloud call rate, the correction-note pointer and "the dossier" wording.
- replaces: Two "This page said" warning blocks recording the page's own history, resolved by the cell rewrites; the Flux cache and sharding evidence paragraph is kept as plain prose.

## [2026-12-10] repair | Separate the ACK and kro ten-hour figures on the cost-of-constant-reconciliation page
- todo: t-20261126-83e6
- pages: findings/cost-of-constant-reconciliation
- rationale: Separate ACK's ten-hour requeue (a real AWS re-read) from kro's ten-hour informer resync (a cache replay) and drop "now confirmed" history wording.
- replaces: "kro uses the same figure with a shared rate-limited queue", which equated two different mechanisms; replaced by the per-mechanism explanation, with kro's mechanism marked as the reading of its source.
- replaces: "now confirmed at" in the Caveat, restated as a plain fact.

## [2026-12-10] repair | Update the Terraform 1.5.7 pairing in the finding, decision and comparison pages
- todo: t-20261210-a03b
- pages: findings/terraform-in-cluster-controllers-keep-state-in-secrets-gate-apply-on-git-approval-and-couple-to-specific-versions, decisions/run-existing-terraform-in-the-cluster-with-tofu-controller-or-terraform-operator-or-model-resources-natively-in-crossplane, comparisons/tofu-controller-versus-terraform-operator-as-terraform-in-cluster-controllers
- rationale: Attribute the 0.16 Terraform 1.5.7 pairing to the documentation page and add the v0.17.0 pairing (OpenTofu 1.12.1, no stated Flux release) from the release source page.
- replaces: Observation sentence stating the 0.16 pairing alone, now attributed to the project documentation page and followed by the v0.17.0 pairing.
- replaces: "The documented pairing for 0.16" sentence in Option 1, scoped to the documentation page with the v0.17.0 pairing added.
- replaces: Version coupling table cell stating only the 0.16 pairing, extended with the v0.17.0 pairing.

## [2026-12-10] repair | Reconcile the kro drift-issue framing between the kro entity and the immature-abstractions finding
- todo: t-20261126-aef5
- pages: findings/immature-abstractions-in-the-control-plane-ecosystem
- rationale: State the same closure reason (duplicate of issue 323, with fixing commits) as the kro entity subpage and source page.

## [2026-12-10] repair | Move the Argo CD integration claim into the EKS kro overview finding
- todo: t-20261126-0cf7
- pages: findings/the-amazon-eks-kro-overview-lists-resourcegraphdefinition-as-the-only-primary-resource-type-and-names-no-kro-version
- rationale: Put the ACK and Argo CD integration claim, with its single vendor source, on the finding.

## [2026-12-10] repair | Add the Argo CD integration detail to the EKS kro capability example
- todo: t-20261126-0c37
- pages: examples/the-eks-kro-capability-composes-ack-s3-buckets-with-deployments-and-config-maps
- rationale: Say what the AWS overview page states about the ACK and Argo CD integrations and that it gives no further detail.
- replaces: the sentence naming the two integrations without saying what the Argo CD one does; the original sentence is kept and extended

## [2026-12-10] repair | Promote or corroborate the kro radar-rating finding and add the EKS and bex.co details
- todo: t-20261126-8130 (left open, partly done)
- pages: findings/one-blog-reports-that-the-cncf-and-slashdata-q1-2026-radar-rated-kro-adopt-from-a-survey-of-more-than-400-developers
- rationale: Add the EKS managed-kro and bex.co details beside the radar claim; corroborating the radar rating still needs an independent source.

## [2026-12-10] todo | done | t-20261126-de40
- todo: t-20261126-de40
- rationale: The finding already describes the FAQ versus tuning-page conflict without revision wording; closed with no page edit.

## [2026-12-10] repair | Remove process wording from the kro scale evidence finding
- todo: t-20261126-8c55
- pages: findings/kro-scale-evidence-is-two-open-issues-and-a-closed-unmerged-pull-request-with-no-benchmark-and-no-named-production-adopter
- rationale: Remove dossier, "this pass" and "now read" process wording; keep the evidence and its dates.
- replaces: "The dossier read ... and found" in Observation, as process narration; now "As of 2026-11-26, ... contain no ..."
- replaces: "were not read in this pass" in Secondary evidence, as process narration and out of date since both pages have source pages
- replaces: "is now read in full" and "stands" in the bex.co section, as process wording

## [2026-12-10] repair | Cite the source of the FAQ advice for Argo CD users on the kro owner-reference finding
- todo: t-20261126-417d
- pages: findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory
- rationale: Cite the kro FAQ advice for Argo CD users through its source page and link the worked example.

## [2026-12-10] repair | Consolidate the stale-cache finding
- todo: t-20261126-f6ab
- pages: findings/stale-cache-and-double-action
- rationale: Fold the stacked correction and update sections into the body so the finding reads as one consistent account.
- replaces: Caveat's "Correction note, 2026-11-26" wording, replaced by a plain statement of where the guide lives.
- replaces: the v1.36 section's generic-summary correction note and its "no release is confirmed to ship it" sentence; the release claim now lives in the cache-backed client section, which follows the v0.25.0 release notes.
- replaces: "Correction 2026-11-26:" lead-in in the cache-backed client section, with a note that the v0.25.0 and PR 3473 dates are unreconciled.
- replaces: the "Update from the Flux and Kubernetes recheck" section, its StatefulSet counter and MonitorInformerStaleness facts now sit in the v1.36 section.
- replaces: the "Update from the o9 dossier" section, its HPA gate and absent monitor facts now sit in the v1.36 section.

## [2026-12-10] repair | Reconcile the KEP 5647 flag-layout finding with its correction note
- todo: t-20261126-58d1
- pages: findings/kep-5647-lists-a-different-gate-shape-from-the-shipped-code-and-monitorinformerstaleness-is-not-found-in-kubernetes-source
- rationale: Open with the confirmed absence of MonitorInformerStaleness and BookmarkFunc and fold the trailing update into the body; alias corrected to match.
- replaces: the Observation lead, which dropped the "(read 2026-11-26)" process wording and now opens with the confirmed result.
- replaces: the "unverified" sentence, the limited-search note and the "Correction note 2026-11-26" wording in "What is not found in code", replaced by the confirmed absence.
- replaces: the "Update from the o9 dossier" section, folded into "What is not found in code".
- replaces: frontmatter alias "MonitorInformerStaleness unverified", now "MonitorInformerStaleness absent from released source".

## [2026-12-10] repair | Consolidate the forced-finalizer-removal finding
- todo: t-20261126-bf15
- pages: findings/forcing-a-finalizer-off-skips-cleanup-and-can-leak-billing-resources-or-corrupt-data
- rationale: Fold the four addendum sections into Observation, Evidence quality and Related so the finding reads as one account, and add the Crossplane runtime issue 1150 route.
- replaces: "Addition from the pitfalls dossier" section, folded into Observation (Red Hat and Crossplane stance) and Evidence quality (no rate).
- replaces: "Addition from the GitOps incidents dossier" section, folded into Evidence quality; the "re-read on 2026-11-26" wording is dropped.
- replaces: "Namespace-deletion evidence from Crossplane v2" section, folded into Observation.
- replaces: "A second failure class from the Kubernetes finalizers blog" section, folded into Observation and Related; its no-frequency sentence is covered once in Evidence quality.

## [2026-12-10] repair | Consolidate the propagation-modes comparison and settle the kubectl cascade version
- todo: t-20261126-81c8
- pages: comparisons/background-foreground-and-orphan-propagation-modes
- rationale: State that the finalizers blog labels agree with the documentation, remove the correction-note wording, and leave the kubectl --cascade string-value version marked as not established.
- replaces: the "Reading the table" sentence saying two summaries (the finalizers blog and the design proposal) label the modes differently; the blog half is disproved and nothing on the wiki shows a design-proposal mismatch.
- replaces: the "Correction note" lead-in and the "now read in full", "earlier summary" and "in this pass" wording in "Check against the finalizers blog".

## [2026-12-10] repair | Strengthen or narrow the forced namespace finalization finding
- todo: t-20261126-02e8
- pages: findings/forcing-namespace-finalization-can-leave-orphan-objects-in-a-namespace-that-no-longer-exists-and-recreating-the-namespace-may-bring-them-back
- rationale: No second source exists on the wiki, so the finding is narrowed with an explicit single-source Evidence limits section; the page stays draft.

## [2026-12-10] repair | Define finalizer before first use on the finalizers concept page
- todo: t-20261126-7e9e
- pages: concepts/finalizers
- rationale: Make the first sentence of Definition a full sentence that defines a finalizer before the page uses the term.
- replaces: the opening fragment "String tokens in `metadata.finalizers` that stop Kubernetes...", now a full definitional sentence with the same meaning.

## [2026-12-10] repair | Finish the retry and backoff comparison
- todo: t-20261126-c1f3
- pages: comparisons/retry-and-backoff-controls-across-tools
- rationale: Separate Argo CD automated-sync retry from self-heal in the table and reading, remove correction-note wording, draft a gap on the entity-page disagreement, and promote the page, which cites five sources.
- replaces: lead sentence narrating that the kro values first came from unreleased documentation and a "(correction note)" aside, now says where the values are read from.
- replaces: the Argo CD cells in the Failure retry, Retry cap and Same-input failure rows, rewritten so that retry and self-heal are separate paths.
- replaces: the first "Reading the table" sentence now names Argo CD's stopping condition as "without configured retry", and a paragraph on the two paths is added.
- replaces: the heading date and "Correction note:" lead-in in the kro source-code section.
- replaces: the Retry safety sentence, now naming the automated-sync retry fields.

## [2026-12-10] repair | Remove history wording from the force-conflicts, strip or adopt decision
- todo: t-20261126-402c
- pages: decisions/force-conflicts-or-strip-or-adopt-when-two-controllers-co-own-a-field
- rationale: Replace the two research-process phrases with statements of what the evidence is.
- replaces: Status phrase "and no experiment was run", dropped as research-process wording.
- replaces: Options sentence "SECONDARY-ONLY, because the body of the sync-options section was not read", now states that the claim rests on the secondary blog alone and what the cited page covers.

## [2026-12-10] repair | Fix the missing pull request number and process wording on the Argo CD polling finding
- todo: t-20261126-a7b9
- pages: findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes
- rationale: Fold the correction into the Observation table and What was not found, and remove revision wording.
- replaces: Observation sentence that said v2.0.0 to v2.4.0 were not sampled; the v2.1.0 to v2.4.0 readings now sit in the table.
- replaces: The Correction section's revision narration; its facts now sit in Observation and What was not found, and the section is a short Further reading pointer.

## [2026-12-10] repair | Settle the UpdateFailure versus UpdateFailed naming in the Config Connector Ready example
- todo: t-20261126-abe6
- pages: examples/config-connector-ready-condition-moves-through-updating-uptodate-and-updatefailure
- rationale: Title and H1 now use the shipped reason UpdateFailed (old title kept as alias, slug kept); the resolved Contradictions block is removed and the status is active.
- replaces: The Contradictions block (design said UpdateFailure, shipped code says UpdateFailed); the body already states the shipped reason and the finding page records the design-versus-shipped difference.

## [2026-12-10] repair | Consolidate and promote the Config Connector dependency-graph finding
- todo: t-20261126-4af1
- pages: findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering
- rationale: Consolidated the stacked update sections into topical ones, attributed the Argo CD deletion claim to the practitioner, retitled (old title kept as alias), and promoted draft to active (three sources cited).
- replaces: Observation sentence stating Argo CD deletion has no ordering as fact; now attributed to the author.
- replaces: Evidence strength paragraph "single-author account ... not confirmed"; now graded per half with the documented reverse-wave prune order.
- replaces: "Update from the o4 dossier" and "Update from the full read of the Medium post" narration ("now read in full", "page stays draft"); now topical sections with the same facts.

## [2026-12-10] repair | Remove evolution wording from the Radius and Score sandbox finding
- todo: t-20261126-048a
- pages: findings/radius-and-score-are-both-cncf-sandbox-projects-per-the-landscape-file-and-both-passed-sandbox-votes
- rationale: Remove the reading date and the "confirms" and "still" process wording; the facts are unchanged.
- replaces: "read 2026-11-26" reading date in the Observation URL parenthetical (process narration).
- replaces: "the finding confirms" and "still lists" in the second section, now direct statements.

## [2026-12-10] todo | dropped | t-20261126-3bdd
2026-12-10: dropped. [[findings/cluster-api-v1-15-0-final-was-not-released-on-2026-11-26-so-every-v1-15-statement-is-a-release-candidate-claim]] is superseded by [[findings/cluster-api-v1-15-0-shipped-on-2026-12-08-with-clustertopology-at-beta-and-the-mhc-short-circuit-still-off-by-default]] and is frozen, so its revision wording is left as the record.

## [2026-12-10] repair | Remove research-process wording from the universal-control-plane concept and the evidence dispositions finding
- todo: t-20261126-f258
- pages: concepts/universal-control-plane, findings/evidence-and-fact-check-pass-gap-dispositions
- rationale: Remove dossier, pass, refresh and sequence-number narration; keep every fact, and correct the unreadable-primaries sentence that the table contradicts.
- replaces: Concept page "The research dossier makes the separation explicit", "The dossier describes the stack in four layers" and "The dossier found no source naming end-user organizations", now plain statements.
- replaces: Dispositions lead sentence "ingested at seq 31 to 44" and "No gap was closed and open-knowledge-gaps.md was not edited", now a plain statement that dispositions do not close gaps.
- replaces: Table cells with "now", "since 2026-11-26", "earlier" and "on 2026-11-26" wording, now direct statements.
- replaces: Table and closing-section "recheck at v1.15.0 final" wording, now a pointer to the v1.15.0 finding that exists.
- replaces: "What the pass changed" section, renamed "What the dispositions settle", with the group 1 paragraph updated to name the Skyscanner, Reddit and Spotify primaries the table already records.
- replaces: "The Skyscanner, Reddit and Spotify primaries were unreadable" sentence, dropped because the table records them as read.
- replaces: "Refresh on 2026-11-26" section, renamed "Primary incident reports", as a statement of the current dispositions without seq numbers.

## [2026-12-10] repair | Remove process wording from the research landscape page
- todo: t-20261126-343d
- pages: sources/research-landscape
- rationale: Remove the remaining wiki self-references and the "drafted as gaps" process phrase; no new claims.
- replaces: "The wiki generalizes that advice in" now names the linked concept page as the subject.
- replaces: "The wiki's own Flux pages cover it from other dossiers" now "Other sources cover it".
- replaces: "They are drafted as gaps in" now "They are tracked in".
- replaces: "Other dossiers in this wiki cover kro and API machinery" now "Other source pages cover kro and API machinery".

## [2026-12-10] repair | Update or supersede the scale dossier finding that tells readers to recheck digest figures
- todo: t-20261126-4fc9
- pages: findings/the-scale-dossier-relies-on-model-digests-for-most-numbers-so-limits-need-rechecking
- rationale: Update in place to the recheck result; slug kept, old title kept as an alias.
- replaces: Title and H1 "The scale dossier relies on model digests ... so limits need rechecking", now describing the recheck result.
- replaces: "Which numbers are affected" instruction to recheck figures before quoting, now a list of the digest-derived figures with the recheck result.
- replaces: "How the wiki treats them" pointer to a follow-up read in the gaps file, dropped because the follow-up is done; section renamed "Status of pages built on the dossier".
- replaces: "Recheck result (2026-11-26)" statements "The caveat above is therefore historical" and "only ... were read closely", which the KEP-1040 section settles; heading date removed.
- replaces: "KEP-1040 residual (2026-11-26)" "Update 2026-11-26", "now read" and "in this pass" wording; section renamed "KEP-1040 README read in full".

## [2026-12-10] repair | Update the pitfalls dossier finding that predates the primary incident pages
- todo: t-20261126-5767
- pages: findings/the-pitfalls-dossier-rests-on-index-summaries-an-older-crossplane-version-and-few-primary-incident-reports
- rationale: Bring the page in line with the primary incident pages already ingested; update sections became topical sections; retitled with the old title kept as an alias and the slug kept.
- replaces: Title and H1 saying primary incident reports are few, now saying primary-source pages cover most named incidents.
- replaces: Observation claims that Skyscanner, Reddit, Spotify and Jetstack appear only as index summaries and that the Flux blog is the only 2026 primary source; the Correction paragraph is folded into the main text.
- replaces: Why it matters "the unread cases", now only the Monzo and Airbnb cases.
- replaces: GitOps update text saying the Skyscanner outage remains known only from the k8s.af index, which the Skyscanner section contradicts.
- replaces: Named-incident update account of the targeted pass reading only Jetstack, the Reddit secondary retelling and the kro/Config Connector/ACK/Cluster API "superseded" correction; keeps the finding that those trackers were read and no named postmortems exist.
- replaces: Skyscanner, Reddit and Spotify update text ("no longer known only from", read dates, "superseded" sentences), now statements that each is documented by a primary source.

## [2026-12-10] repair | Repair the GitOps revert-loop postmortem absence finding
- todo: t-20261126-e86f
- pages: findings/no-named-organization-postmortem-was-found-for-a-gitops-revert-loop-a-gitops-outage-or-controller-retry-amplification
- rationale: Narrow the absence claim to the autoscaler revert loop and retry amplification, state Skyscanner's first-party post as the GitOps outage exception, delete the resolved Contradictions block, and set active (three sources cited). Slug kept; old title kept as an alias.
- replaces: Title, H1 and Observation claim of no named postmortem for a GitOps-caused outage, narrowed with Skyscanner stated as the named exception.
- replaces: The Contradictions block, resolved by the narrowed title and Observation.
- replaces: Leads section statement that the Skyscanner primary page returned empty and is SECONDARY-ONLY; section renamed "Unread leads" and the Airbnb, archive-age and johal.in statements are unchanged.
- replaces: "The 2026-11-26 operator dossier" and "it is recorded in" narration, and the heading "Update from the operator loop dossier" (now "Operator loop evidence"); "the earlier control-plane postmortems" is now "the control-plane postmortems".

## [2026-12-10] repair | Remove self-referential phrasing from the Skyscanner outage example
- todo: t-20261126-e4c6
- pages: examples/skyscanner-s-2021-global-outage-an-incorrect-template-change-was-reconciled-by-argo-cd-into-deleting-478-services
- rationale: Remove the wiki self-reference in the last section and cite the source summary; wording only, no new claims.
- replaces: "The wiki therefore records the deletion as the documented behavior and does not claim a specific Argo CD misconfiguration", now stated directly with the source citation.

## [2026-12-10] repair | Describe the Reddit outage example without reference to a superseded index page
- todo: t-20261126-79b4
- pages: examples/reddit-s-march-2023-pi-day-outage-a-kubernetes-1-24-upgrade-removed-the-master-node-label-that-calico-route-reflectors-selected
- rationale: Replace the sourcing-history section with a plain statement of the primary and secondary sources, dropping the link to the superseded index page; no new claims. The section is named "Source accounts" because a heading named "Sources" is the generated tail's name.
- replaces: "What the earlier secondary account got right and what it did not establish" section, including its "This page supersedes" link to the superseded index page; now a Source accounts section naming Reddit's post, the k8s.af listing and the Kubezilla retelling, with the same not-carried figures.

## [2026-12-10] summarize | outputs: part-1-core-architectural-principles: kcp workspace account, adopter count, caveat rewording
- file: outputs/k8s-platform-rampup/part-1-core-architectural-principles.md
- todos: t-20261126-88b9, t-20261210-9d8d, t-20261126-efed (Part 1 edits 10-21)
- changes: added the attributed qualitative kcp workspace account; replaced the unreproducible Flux adopter count with a sourced qualitative statement; removed research narration from caveats; updated the kro orphan sentence to name the per-resource opt-out
- replaces: the kcp passage's closing sentence gained an attributed account of workspaces, with the spoken one-second figure left out
- replaces: "lists more than 200 organizations" became "a long run of self-reported organizations", since the count is not reproducible
- replaces: sentences that said "the wiki" flags, records, holds, cites, found or notes were reworded to state the evidence caveat directly
- replaces: the kro sentence that said only that kro deletes by default now also names the explicit per-resource opt-out

## [2026-12-10] summarize | outputs: part-2-krm-and-api-machinery: attribute Flux restart caveat
- file: outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md
- todos: t-20261126-efed (Edit 22)
- changes: attributed the Flux restart-window caveat to Flux's documentation
- replaces: "the sources do not describe" became "Flux's documentation does not describe", a statement about a named source in place of research narration

## [2026-12-10] summarize | outputs: part-3-controller-and-operator-mechanics: remove wiki narration from caveats
- file: outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md
- todos: t-20261126-efed (Edits 23-25)
- changes: removed "the wiki's finding" and "the wiki's inference" narration and attributed the restart caveat to Flux's documentation
- replaces: "as the wiki's finding puts it" was dropped; the claim and its citation stay
- replaces: "The sources do not state" became "Flux's documentation does not state", a statement about a named source
- replaces: "is the wiki's inference" became "is an inference that no Flux document states", with the same citation

## [2026-12-10] summarize | outputs: part-5-platform-architecture-principles-and-operating-at-scale: settle apply caveat, reword evidence caveats
- file: outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale.md
- todos: t-20261126-efed (Edits 1-9), t-20261210-909f (no edits)
- changes: replaced the stale Config Connector and helm-controller apply caveat with the settled behavior; reworded evidence caveats from research narration ("turned up", "searches returned") to statements about public evidence
- replaces: "Config Connector's apply behavior was not found, and the helm-controller's handling ... was not settled" became the documented behavior of both, citing the Config Connector finding and Part 2
- replaces: the Airbnb webhook talk "contents are not described here" became a statement that only a video exists and no written account can be cited
- replaces: "turned up", "surfaced" and "a search ... found" wording became "is known" or "are" statements about public evidence
- replaces: "Several searches returned nothing, so each absence is weak evidence" became "Each of these absences is weak evidence and not proof that nothing exists"

## [2026-12-10] summarize | outputs: flux-ramp-up: WaitForTermination timeout behavior, reword caveats
- file: outputs/products/flux-ramp-up.md
- todos: t-20261126-91cf, t-20261126-efed (Edits 26-30)
- changes: added the WaitForTermination timeout behavior and its consequence for provider-managed resources, labelled as inference; reworded caveats that narrated the research or the wiki
- replaces: the WaitForTermination sentence that mentioned only children's finalizers now also states the timeout limit and the provider-resource consequence
- replaces: "follows the wiki's evidence" became "follows from the design"
- replaces: "no answer in the available sources" became "no public answer", and "different sources" became "different documents"
- replaces: "The documentation excerpts behind this document are summaries ..." became an instruction to check field names against the reference pages, since the original narrated how the document was built
- replaces: "The sources consulted do not say" became "Flux's documentation does not say"
- replaces: "not stated in the sources, and they do not describe" became a statement about the sharding documentation

## [2026-12-10] summarize | outputs: crossplane-ramp-up: Function package caveat, remove wiki narration
- file: outputs/products/crossplane-ramp-up.md
- todos: t-20261126-efed (Edits 31-34)
- changes: updated the Function package activation-policy caveat from the Go types; removed the pointer to the internal gap list and wiki narration
- replaces: "The wiki's synthesis (the wiki authors' own ...)" became a plain statement that no published source compares the two, so this is an interpretation
- replaces: "activation policy and history limit for Function packages are not stated" became the documented Provider and Configuration behavior, the same fields in the Function Go types, and the remaining open question about the controller
- replaces: "Check open-knowledge-gaps for the live list" was dropped because it points readers at the research gap list
- replaces: "Source URLs surfaced in the wiki pages" became "Source URLs cited in the pages above"
