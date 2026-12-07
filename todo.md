# TODOs / Followups — k8s-platform-engineering

Concrete actions for this wiki. Distinct from `open-knowledge-gaps.md`:

- **Gaps** = "we don't know X yet" (knowledge work).
- **TODOs** = "we know what to do, do it" (execution work).

Write authority: agent-may-write. Agents may add entries, transition status (`open → in-progress → done | dropped`), and record outcomes.

H2 slug is the anchor for each entry; refer to entries with `[[#slug]]`.

## Index of open todos

- [#promote-draft-pages-to-active](#promote-draft-pages-to-active--status-open) — open
- [#add-sticki-lint-to-the-recurring-routine](#add-sticki-lint-to-the-recurring-routine--status-open) — open
- [#deepen-the-dossiers-that-rest-on-model-digests](#deepen-the-dossiers-that-rest-on-model-digests--status-open) — open
- [#decide-on-the-23-partial-and-4-still-open-gaps-from-the-evidence-pass](#decide-on-the-23-partial-and-4-still-open-gaps-from-the-evidence-pass--status-open) — open
- [#batch-3-p4-benchmarks-and-scale-by-controller-gaps](#batch-3-p4-benchmarks-and-scale-by-controller-gaps--status-open) — open
- [#batch-3-p4b-turn-design-choice-evidence-into-decision-pages](#batch-3-p4b-turn-design-choice-evidence-into-decision-pages--status-open) — open
- [#review-closed-gap-resolutions-refined-by-the-b1-recheck](#review-closed-gap-resolutions-refined-by-the-b1-recheck--status-open) — open
- [#review-closed-gap-resolutions-refined-by-the-b1-recheck-of-cluster-api-and-argo-cd](#review-closed-gap-resolutions-refined-by-the-b1-recheck-of-cluster-api-and-argo-cd--status-open) — open
- [#review-closed-gap-resolutions-refined-by-the-b1-recheck-of-kro-and-crossplane](#review-closed-gap-resolutions-refined-by-the-b1-recheck-of-kro-and-crossplane--status-open) — open
- [#review-closed-gap-resolutions-refined-by-the-b1-recheck-of-flux-and-kubernetes](#review-closed-gap-resolutions-refined-by-the-b1-recheck-of-flux-and-kubernetes--status-open) — open
- [#decide-on-the-26-partial-and-3-still-open-mechanics-gaps](#decide-on-the-26-partial-and-3-still-open-mechanics-gaps--status-open) — open
- [#fetch-the-sources-the-mechanics-and-accuracy-pass-could-not-read](#fetch-the-sources-the-mechanics-and-accuracy-pass-could-not-read--status-open) — open
- [#recheck-cluster-api-machinehealthcheck-and-clusterclass-once-v1-15-0-final-ships](#recheck-cluster-api-machinehealthcheck-and-clusterclass-once-v1150-final-ships--status-open) — open
- [#review-the-unrevised-passages-that-kept-their-caveats-in-the-seven-outputs](#review-the-unrevised-passages-that-kept-their-caveats-in-the-seven-outputs--status-open) — open
- [#update-flux-ramp-up-waitfortermination-passage-with-the-timeout-behavior](#update-flux-ramp-up-waitfortermination-passage-with-the-timeout-behavior--status-open) — open
- [#decide-on-the-19-partial-and-5-still-open-other-tool-gaps](#decide-on-the-19-partial-and-5-still-open-other-tool-gaps--status-open) — open
- [#review-the-radius-single-blog-finding-that-the-other-tool-pass-marked-contradicted](#review-the-radius-single-blog-finding-that-the-other-tool-pass-marked-contradicted--status-open) — open
- [#fetch-the-flux-ocirepository-docs-from-the-controller-repository](#fetch-the-flux-ocirepository-docs-from-the-controller-repository--status-open) — open
- [#fetch-the-flux-changelog-and-adopters-list](#fetch-the-flux-changelog-and-adopters-list--status-open) — open
- [#fetch-the-argo-cd-resource-hooks-and-applicationset-docs](#fetch-the-argo-cd-resource-hooks-and-applicationset-docs--status-open) — open
- [#find-named-flux-versus-argo-cd-migration-case-studies](#find-named-flux-versus-argo-cd-migration-case-studies--status-open) — open
- [#fetch-the-crossplane-composition-functions-docs-page](#fetch-the-crossplane-composition-functions-docs-page--status-open) — open
- [#find-the-function-kro-engine-and-crossplane-package-revision-source-files](#find-the-function-kro-engine-and-crossplane-package-revision-source-files--status-open) — open
- [#read-the-kro-crossplane-eks-idp-lab-repository](#read-the-kro-crossplane-eks-idp-lab-repository--status-open) — open
- [#add-the-speaker-s-account-of-kcp-workspaces-to-the-part-1-kcp-passage](#add-the-speakers-account-of-kcp-workspaces-to-the-part-1-kcp-passage--status-open) — open

- [#update-the-pitfalls-dossier-finding-that-predates-the-primary-incident-pages](#update-the-pitfalls-dossier-finding-that-predates-the-primary-incident-pages--status-open) — open
- [#reconcile-the-kro-drift-issue-framing-between-the-kro-entity-and-the-immature-abstractions-finding](#reconcile-the-kro-drift-issue-framing-between-the-kro-entity-and-the-immature-abstractions-finding--status-open) — open
- [#consolidate-the-stale-cache-finding](#consolidate-the-stale-cache-finding--status-open) — open
- [#fix-the-self-contradiction-in-the-upjet-async-operation-finding](#fix-the-self-contradiction-in-the-upjet-async-operation-finding--status-open) — open
- [#reconcile-the-kep-5647-flag-layout-finding-with-its-correction-note](#reconcile-the-kep-5647-flag-layout-finding-with-its-correction-note--status-open) — open
- [#add-the-argo-cd-integration-detail-to-the-eks-kro-capability-example](#add-the-argo-cd-integration-detail-to-the-eks-kro-capability-example--status-open) — open
- [#remove-research-process-wording-from-the-universal-control-plane-concept-and-the-evidence-dispositions-finding](#remove-research-process-wording-from-the-universal-control-plane-concept-and-the-evidence-dispositions-finding--status-open) — open
- [#consolidate-the-crossplane-v1-claims-versus-v2-composites-comparison](#consolidate-the-crossplane-v1-claims-versus-v2-composites-comparison--status-open) — open
- [#remove-the-speculative-folklore-attribution-from-the-flux-jitter-finding](#remove-the-speculative-folklore-attribution-from-the-flux-jitter-finding--status-open) — open
- [#narrow-or-archive-the-single-blog-radius-finding](#narrow-or-archive-the-single-blog-radius-finding--status-open) — open
- [#consolidate-the-forced-finalizer-removal-finding](#consolidate-the-forced-finalizer-removal-finding--status-open) — open
- [#consolidate-the-propagation-modes-comparison-and-settle-the-kubectl-cascade-version](#consolidate-the-propagation-modes-comparison-and-settle-the-kubectl-cascade-version--status-open) — open
- [#remove-correction-narration-and-the-unreproducible-adopter-count-from-the-flux-entity](#remove-correction-narration-and-the-unreproducible-adopter-count-from-the-flux-entity--status-open) — open
- [#remove-update-narration-from-the-flux-concepts-five-minute-finding](#remove-update-narration-from-the-flux-concepts-five-minute-finding--status-open) — open
- [#repair-the-concurrency-and-cache-memory-controls-comparison](#repair-the-concurrency-and-cache-memory-controls-comparison--status-open) — open
- [#settle-the-updatefailure-versus-updatefailed-naming-in-the-config-connector-ready-example](#settle-the-updatefailure-versus-updatefailed-naming-in-the-config-connector-ready-example--status-open) — open
- [#fix-the-missing-pull-request-number-and-process-wording-on-the-argo-cd-polling-finding](#fix-the-missing-pull-request-number-and-process-wording-on-the-argo-cd-polling-finding--status-open) — open
- [#consolidate-and-promote-the-config-connector-dependency-graph-finding](#consolidate-and-promote-the-config-connector-dependency-graph-finding--status-open) — open
- [#strengthen-or-narrow-the-forced-namespace-finalization-finding](#strengthen-or-narrow-the-forced-namespace-finalization-finding--status-open) — open
- [#recheck-the-cluster-api-machinehealthcheck-short-circuit-finding-against-v1-15-0-final](#recheck-the-cluster-api-machinehealthcheck-short-circuit-finding-against-v1150-final--status-open) — open
- [#promote-or-corroborate-the-kro-radar-rating-finding-and-add-the-eks-and-bex-co-details](#promote-or-corroborate-the-kro-radar-rating-finding-and-add-the-eks-and-bexco-details--status-open) — open
- [#tighten-the-crossplane-v2-4-and-v2-5-memory-example](#tighten-the-crossplane-v24-and-v25-memory-example--status-open) — open
- [#remove-evolution-wording-from-the-radius-and-score-sandbox-finding](#remove-evolution-wording-from-the-radius-and-score-sandbox-finding--status-open) — open
- [#remove-revision-wording-from-the-cluster-api-v1-15-release-candidate-finding](#remove-revision-wording-from-the-cluster-api-v115-release-candidate-finding--status-open) — open
- [#update-the-tofu-controller-finding-and-entity-for-v0-17-0](#update-the-tofu-controller-finding-and-entity-for-v0170--status-open) — open
- [#remove-history-wording-from-the-crossplane-v2-5-stage-label-disagreement-finding](#remove-history-wording-from-the-crossplane-v25-stage-label-disagreement-finding--status-open) — open
- [#reconcile-the-legacycluster-xrd-scope-finding-with-the-404-finding](#reconcile-the-legacycluster-xrd-scope-finding-with-the-404-finding--status-open) — open
- [#remove-earlier-text-wording-from-the-kro-faq-versus-tuning-page-finding](#remove-earlier-text-wording-from-the-kro-faq-versus-tuning-page-finding--status-open) — open
- [#remove-process-wording-from-the-kro-scale-evidence-finding](#remove-process-wording-from-the-kro-scale-evidence-finding--status-open) — open
- [#update-or-supersede-the-scale-dossier-finding-that-tells-readers-to-recheck-digest-figures](#update-or-supersede-the-scale-dossier-finding-that-tells-readers-to-recheck-digest-figures--status-open) — open
- [#state-the-function-kro-facts-directly-on-the-entity-page](#state-the-function-kro-facts-directly-on-the-entity-page--status-open) — open
- [#remove-process-wording-from-the-research-landscape-page](#remove-process-wording-from-the-research-landscape-page--status-open) — open
- [#define-finalizer-before-first-use-on-the-finalizers-concept-page](#define-finalizer-before-first-use-on-the-finalizers-concept-page--status-open) — open
- [#repair-the-gitops-revert-loop-postmortem-absence-finding](#repair-the-gitops-revert-loop-postmortem-absence-finding--status-open) — open
- [#finish-the-retry-and-backoff-comparison](#finish-the-retry-and-backoff-comparison--status-open) — open
- [#cite-the-source-of-the-faq-advice-for-argo-cd-users-on-the-kro-owner-reference-finding](#cite-the-source-of-the-faq-advice-for-argo-cd-users-on-the-kro-owner-reference-finding--status-open) — open
- [#move-the-argo-cd-integration-claim-into-the-eks-kro-overview-finding](#move-the-argo-cd-integration-claim-into-the-eks-kro-overview-finding--status-open) — open
- [#correct-the-flux-v2-2-0-drift-detection-claim-in-the-b1-recheck-source-page](#correct-the-flux-v220-drift-detection-claim-in-the-b1-recheck-source-page--status-open) — open
- [#update-the-persistent-volume-statements-around-the-flux-source-controller-artifacts](#update-the-persistent-volume-statements-around-the-flux-source-controller-artifacts--status-open) — open
- [#separate-the-ack-and-kro-ten-hour-figures-on-the-cost-of-constant-reconciliation-page](#separate-the-ack-and-kro-ten-hour-figures-on-the-cost-of-constant-reconciliation-page--status-open) — open
- [#remove-history-wording-from-the-flux-kustomization-finalizer-finding](#remove-history-wording-from-the-flux-kustomization-finalizer-finding--status-open) — open
- [#remove-history-wording-from-the-force-conflicts-strip-or-adopt-decision](#remove-history-wording-from-the-force-conflicts-strip-or-adopt-decision--status-open) — open
- [#describe-evidence-and-not-research-passes-in-the-o3-pass-flux-postmortem-finding](#describe-evidence-and-not-research-passes-in-the-o3-pass-flux-postmortem-finding--status-open) — open
- [#remove-self-referential-phrasing-from-the-skyscanner-outage-example](#remove-self-referential-phrasing-from-the-skyscanner-outage-example--status-open) — open
- [#remove-verification-wording-from-the-helm-controller-override-manager-finding](#remove-verification-wording-from-the-helm-controller-override-manager-finding--status-open) — open
- [#remove-verification-wording-from-the-helmchart-shard-label-finding](#remove-verification-wording-from-the-helmchart-shard-label-finding--status-open) — open
- [#remove-pass-wording-from-the-flux-image-automation-kinds-finding](#remove-pass-wording-from-the-flux-image-automation-kinds-finding--status-open) — open
- [#remove-accumulation-wording-from-the-flux-composite-tracking-finding](#remove-accumulation-wording-from-the-flux-composite-tracking-finding--status-open) — open
- [#describe-the-reddit-outage-example-without-reference-to-a-superseded-index-page](#describe-the-reddit-outage-example-without-reference-to-a-superseded-index-page--status-open) — open
- [#corroborate-the-closed-as-not-planned-status-of-upjet-issue-3037](#corroborate-the-closed-as-not-planned-status-of-upjet-issue-3037--status-open) — open
- [#date-the-vshn-figures-on-the-vshn-appcat-example](#date-the-vshn-figures-on-the-vshn-appcat-example--status-open) — open
- [#remove-the-corrects-earlier-statements-section-wording-from-the-crossplane-entity](#remove-the-corrects-earlier-statements-section-wording-from-the-crossplane-entity--status-open) — open
- [#decide-whether-to-restore-the-flux-five-minute-origin-speculation-in-part-2](#decide-whether-to-restore-the-flux-five-minute-origin-speculation-in-part-2--status-open) — open
- [#make-the-orphan-and-dangling-link-checks-work-with-markdown-links](#make-the-orphan-and-dangling-link-checks-work-with-markdown-links--status-open) — open

## Open

## Promote draft pages to active — status: open

- **Id:** t-20261207-e749
- **What:** 421 of 493 pages are `draft`. Triage the ones backed by official documentation, and promote or revise them.
- **Why:** Draft-heavy corpora hide which claims have been checked. Single-digest and vendor-sourced findings should stay draft until re-verified.
- **Acceptance:** Draft count reduced, with promotions logged.

## Add sticki-lint to the recurring routine — status: open

- **Id:** t-20261207-2859
- **What:** Re-run lint after each batch of ingests and after the 180-day staleness horizon (first pages cross it around 2027-05).
- **Why:** All pages were created on 2026-11-25, so staleness and stuck-gap checks (60 days, around 2027-01-24) have not yet been able to fire.
- **Acceptance:** Lint entry appended to `log.md` each cycle.

## Deepen the dossiers that rest on model digests — status: open

- **Id:** t-20261207-63ec
- **What:** Read primary sources for `research-scale-and-sharding`, `research-pitfalls-and-case-studies`, and `research-landscape`, which the wiki's own findings flag as relying on summarizing fetches, vendor posts, or older versions.
- **Why:** Numeric scale limits, incident details, and landscape comparisons need rechecking before the outputs lean on them.
- **Acceptance:** Findings that flag the caveats updated or closed out with primary citations.

## Decide on the 23 partial and 4 still-open gaps from the evidence pass — status: open

- **Id:** t-20261126-c779
- **What:** Review the partial gaps (a named remainder exists) and the four still-open gaps (forced-finalizer orphaning rate, named end-user convergence case study, named operator postmortems, named Flux sharding adopter or APF incident) in [findings/evidence-and-fact-check-pass-gap-dispositions](findings/evidence-and-fact-check-pass-gap-dispositions.md). Decide which need another targeted pass and which should be closed as unanswerable with current sources.
- **Why:** The Skyscanner, Reddit and Spotify primaries were unreadable with the tools available, so those need a different retrieval route.
- **Acceptance:** Each gap has a decision recorded.
- **Drafted by:** agent on 2026-11-26

## Batch 3 (P4): benchmarks and scale-by-controller gaps — status: open

- **Id:** t-20261126-ac21
- **What:** Look for independent benchmarks for etcd, vcluster, kcp and the Argo CD footprint, and measured scaling for kro, ACK, Cluster API and Config Connector controllers. Expect many to be recorded as unanswerable with current public sources.
- **Why:** Needs measurements that may not exist, so it is lower value per token.
- **Acceptance:** Each gap has independent numbers or a recorded reason none exist.
- **Drafted by:** agent on 2026-11-26

## Batch 3 (P4b): turn design-choice evidence into decision pages — status: open

- **Id:** t-20261126-e49e
- **What:** After Batch 1 lands, write `decisions/` pages with options, evidence and a recommendation for the user to accept or change: the default SSA conflict policy for GitOps beside in-cluster controllers, force-conflicts versus strip-or-adopt, Git versus OCI, condition polarity, and operator framework choice.
- **Why:** These are judgment calls, so the user decides; research only supplies evidence.
- **Acceptance:** Each decision page exists with a status the user sets; the matching gaps can then be closed with `sticki-gaps`.
- **Drafted by:** agent on 2026-11-26

## Review closed gap resolutions refined by the b1 recheck — status: open

- **Id:** t-20261126-a873
- **What:** Closed gaps were not edited. Two closed Resolutions carry statements the b1 recheck refines: "Argo CD sharding algorithm maturity in current releases" says the default is unconfirmed (the default is `legacy`, confirmed in source), and "Argo CD default reconcile interval across versions" says the reason for the jitter is unverified (pull request 22342 explains only that the 3 minute ceiling was kept). Pages were updated instead, see [findings/argo-cd-v3-6-3-still-defaults-to-legacy-sharding-because-the-source-says-so-even-though-the-docs-page-dropped-the-marker](findings/argo-cd-v3-6-3-still-defaults-to-legacy-sharding-because-the-source-says-so-even-though-the-docs-page-dropped-the-marker.md) and [findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes](findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes.md). A human decides whether to reopen either gap or leave the Resolution as a record of what was known at close.
- **Why:** Closed Resolutions stay as the reasoning trail, and the reader should know which statements were later refined. The 2026-11-26 dossier [sources/research-gap-b1-unverified-claims](sources/research-gap-b1-unverified-claims.md) supplies the evidence.
- **Acceptance:** Passage revised and citing the page named above.
- **Drafted by:** agent on 2026-11-26

## Review closed gap resolutions refined by the b1 recheck of Cluster API and Argo CD — status: open

- **Id:** t-20261126-acbc
- **What:** Closed gaps were not edited. Four closed Resolutions carry statements the recheck refines. "Current Cluster API MachineHealthCheck behavior" and "ClusterClass maturity and the managed topologies proposal" say a recheck is needed at v1.15.0 final, which still does not exist, and `main` matches rc.0 on the fields checked. "Argo CD sharding algorithm maturity in current releases" says the default is unconfirmed, and the default is `legacy` in code at v3.6.3. "Argo CD default reconcile interval across versions" says the v2.1 to v2.4 values were not found, and they are 180 seconds. Pages were updated instead, see [findings/cluster-api-v1-15-0-final-was-not-released-on-2026-11-26-so-every-v1-15-statement-is-a-release-candidate-claim](findings/cluster-api-v1-15-0-final-was-not-released-on-2026-11-26-so-every-v1-15-statement-is-a-release-candidate-claim.md) and [findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes](findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes.md). A human decides whether to reopen any of them or leave the Resolution as a record of what was known at close.
- **Why:** Closed Resolutions stay as the reasoning trail, and the reader should know which statements were later refined. The 2026-11-26 dossier [sources/research-gap-b1-recheck-capi-argocd](sources/research-gap-b1-recheck-capi-argocd.md) supplies the evidence.
- **Acceptance:** Passage revised and citing the page named above.
- **Drafted by:** agent on 2026-11-26

## Review closed gap resolutions refined by the b1 recheck of kro and Crossplane — status: open

- **Id:** t-20261126-6de4
- **What:** Closed gaps were not edited. Two closed Resolutions carry statements the recheck refines. "kro released-version tuning defaults and instance conditions" says the v0.9.4 rate-limiter table was not fully read and conditions come from docs (both are now read from source, and the `FAILED` state is a deprecated legacy constant). "Crossplane v2 condition behavior and the fix for async Synced signaling" says the body of PR 8080 was not read (it is read: it fixes stale XR condition replay and not async Synced). Review whether the user wants to reopen or annotate them through `sticki-gaps`.
- **Why:** Closed Resolutions stay as the reasoning trail, and the reader should know which statements were later refined. The 2026-11-26 dossier [sources/research-gap-b1-recheck-kro-crossplane](sources/research-gap-b1-recheck-kro-crossplane.md) supplies the evidence.
- **Acceptance:** Passage revised and citing the page named above.
- **Drafted by:** agent on 2026-11-26

## Review closed gap resolutions refined by the b1 recheck of Flux and Kubernetes — status: open

- **Id:** t-20261126-76dc
- **What:** Closed gaps were not edited. Six closed Resolutions carry "Not settled" statements the recheck refines: "Flux default reconcile interval and drift-detection wording" (the jitter value is 5 percent and the wording originated in a 2022-08-10 docs commit), "Flux pre-dry-run manager takeover flag and current SSA documentation" (the helm-controller flag and Helm 4 server-side apply are now read), "Mutating Admission Policy release status" (the v1.30 docs figure is explained by the gate registration), "StorageVersionMigration GA details in Kubernetes v1.37" (the progress layout is text in the `Running` message), "Requeue true backoff behavior in current controller-runtime" (issue 808 never claims an immediate requeue), and "Scale numbers from model digests need rechecking" (the KEP-1040 residual is now read). Review whether the user wants to annotate them through `sticki-gaps`.
- **Why:** Closed Resolutions stay as the reasoning trail, and the reader should know which statements were later refined. The 2026-11-26 dossier [sources/research-gap-b1-recheck-flux-k8s](sources/research-gap-b1-recheck-flux-k8s.md) supplies the evidence.
- **Acceptance:** User decision recorded for each closed gap.
- **Drafted by:** agent on 2026-11-26

## Decide on the 26 partial and 3 still-open mechanics gaps — status: open

- **Id:** t-20261126-49fa
- **What:** Review the 26 partial and 3 still-open rows in [findings/mechanics-and-accuracy-pass-gap-dispositions](findings/mechanics-and-accuracy-pass-gap-dispositions.md). Two still-open gaps ("best default conflict policy" and "criteria for choosing an operator framework") are decisions the user can make without more research, using [decisions/force-conflicts-or-strip-or-adopt-when-two-controllers-co-own-a-field](decisions/force-conflicts-or-strip-or-adopt-when-two-controllers-co-own-a-field.md) and the operator-framework decision page.
- **Why:** Each needs a user decision: another targeted pass, close as unanswerable with current sources, or accept the decision page.
- **Acceptance:** Each gap has a decision recorded.
- **Drafted by:** agent on 2026-11-26

## Fetch the sources the mechanics and accuracy pass could not read — status: open

- **Id:** t-20261126-e191
- **What:** Save the pages listed under "Needs manual fetch" in [findings/mechanics-and-accuracy-pass-gap-dispositions](findings/mechanics-and-accuracy-pass-gap-dispositions.md) into `raw/`, then ingest them. They include the Skyscanner Medium post, the Crossplane Pods guide page, the kro KREP-004 and KREP-014 documents, the Config Connector ways-to-install and resource-acquisition pages, Crossplane runtime issue 1150 in full, and the OneUptime and Kubernetes finalizer blogs whose URLs were not found.
- **Why:** The scrape tools returned empty bodies or no results, and some remainders in partial gaps depend on these pages.
- **Acceptance:** Each source is saved and ingested, or recorded as unavailable.
- **Drafted by:** agent on 2026-11-26
- **Outcome:** 2026-11-26: partly done. The Kubernetes finalizers blog was fetched and ingested as [sources/kubernetes-finalizers-blog](sources/kubernetes-finalizers-blog.md) (seq 80). The other listed sources are still unread.

## Recheck Cluster API MachineHealthCheck and ClusterClass once v1.15.0 final ships — status: open

- **Id:** t-20261126-e45d
- **What:** Cluster API v1.15.0 final did not exist on 2026-11-26; every v1.15 statement in Part 1, Part 4 and the Cluster API pages is a release-candidate claim (see [findings/cluster-api-v1-15-0-final-was-not-released-on-2026-11-26-so-every-v1-15-statement-is-a-release-candidate-claim](findings/cluster-api-v1-15-0-final-was-not-released-on-2026-11-26-so-every-v1-15-statement-is-a-release-candidate-claim.md)). When it ships, recheck the MachineHealthCheck threshold and the `ClusterTopology` gate.
- **Why:** The outputs now state these as release-candidate claims and need the final-release check.
- **Acceptance:** Pages and outputs corrected or confirmed against the final release.
- **Drafted by:** agent on 2026-11-26

## Review the unrevised passages that kept their caveats in the seven outputs — status: open

- **Id:** t-20261126-efed
- **What:** The diff check found no output todo left unapplied, but several revised passages keep caveats the dossiers could not settle (for example unread KREP documents, the Airbnb webhook talk, Config Connector direct controllers, and managed-distribution defaults for the owner-reference admission plugin). Read each output once for these and decide whether to keep the caveat or reopen research.
- **Why:** The outputs are still `draft`, and a delivery review is the point at which leftover caveats should be accepted or removed.
- **Acceptance:** Each remaining caveat is accepted, researched, or dropped.
- **Drafted by:** agent on 2026-11-26

## Update flux-ramp-up WaitForTermination passage with the timeout behavior — status: open

- **Id:** t-20261126-91cf
- **What:** In `outputs/products/flux-ramp-up.md`, the paragraph beginning "The `spec.deletionPolicy` takes four values" says WaitForTermination waits for the children to leave etcd. It should add that the wait is bounded by `.spec.timeout`, after which the controller logs an error and lets the Kustomization be deleted, which matters for provider-managed resources with finalizers.
- **Why:** The passage predates the dossier [sources/research-gap-o4-config-connector-ack](sources/research-gap-o4-config-connector-ack.md).
- **Acceptance:** Passage revised and citing [findings/a-flux-waitfortermination-deletion-policy-gives-up-at-spec-timeout-and-lets-the-kustomization-be-deleted-while-a-provider-resource-may-still-be-finalizing](findings/a-flux-waitfortermination-deletion-policy-gives-up-at-spec-timeout-and-lets-the-kustomization-be-deleted-while-a-provider-resource-may-still-be-finalizing.md).
- **Drafted by:** agent on 2026-11-26

## Decide on the 19 partial and 5 still-open other-tool gaps — status: open

- **Id:** t-20261126-a79b
- **What:** Review the 19 partial and 5 still-open rows in [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md). Anything needing a neutral third party (an independent Argo CD versus Flux benchmark, a neutral Config Connector versus Crossplane study, a named kro adopter) or a measured number (Flux shard outcomes, Upjet memory and CPU, Crossplane capacity limits) is unlikely to be found with current public sources.
- **Why:** Each needs a user decision: another targeted pass, close as unanswerable with current sources, or accept the relevant decision page.
- **Acceptance:** Each gap has a decision recorded.
- **Drafted by:** agent on 2026-11-26

## Review the Radius single-blog finding that the other-tool pass marked contradicted — status: open

- **Id:** t-20261126-b003
- **What:** [findings/radius-maturity-and-governance-claims-rest-on-a-single-third-party-blog](findings/radius-maturity-and-governance-claims-rest-on-a-single-third-party-blog.md) moved to `contradicted` because primary listings now settle Radius status and governance. Decide whether to narrow it to the Bicep-dependency claim, which still rests on one blog, or archive it, and resolve its Contradictions block.
- **Why:** The contradiction is documented, but the lifecycle transition is a judgment call.
- **Acceptance:** The page is `active` (narrowed) or `archived`, with the Contradictions block resolved.
- **Drafted by:** agent on 2026-11-26

## Fetch the Flux OCIRepository docs from the controller repository — status: open

- **Id:** t-20261126-51e6
- **What:** The path `content/en/flux/components/source/ocirepositories.md` in fluxcd/website returned 404, so the Flux side of the Git versus OCI comparison rests on other pages. Find where the OCIRepository documentation now lives (the source-controller repository docs or fluxcd.io), save it into `raw/`, and ingest it.
- **Why:** Flux's own OCIRepository behavior (provenance, signature verification, polling) is the Flux half of the gap 'Git versus OCI as the canonical GitOps source'. It is listed under "Needs manual fetch" in [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md) (cluster o1-argocd-flux-gitops).
- **Acceptance:** The source is saved in `raw/` and ingested, or recorded as unavailable with the reason.
- **Drafted by:** agent on 2026-11-26

## Fetch the Flux changelog and adopters list — status: open

- **Id:** t-20261126-8e1e
- **What:** The paths CHANGELOG.md, docs/adopters.md and ADOPTERS.md in fluxcd/flux2 all returned 404. Locate the current adopters file and release history (it may sit in the fluxcd/community repository or on fluxcd.io), save them into `raw/`, and ingest them.
- **Why:** Named adopters and release dates are the missing evidence for 'Named GitOps adopters and GitOps-caused outages' and for Flux release-cadence claims. It is listed under "Needs manual fetch" in [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md) (cluster o1-argocd-flux-gitops).
- **Acceptance:** The source is saved in `raw/` and ingested, or recorded as unavailable with the reason.
- **Drafted by:** agent on 2026-11-26

## Fetch the Argo CD resource hooks and ApplicationSet docs — status: open

- **Id:** t-20261126-d04c
- **What:** The paths docs/user-guide/resource_hooks.md and docs/operator-manual/applicationset.md in argoproj/argo-cd returned 404 (the docs may have moved under docs/operator-manual/applicationset/ or to a new site). Find the current locations, save the pages into `raw/`, and ingest them.
- **Why:** Hooks and ApplicationSet generators are the Argo CD half of the hub-and-spoke and Argo CD versus Flux gaps. It is listed under "Needs manual fetch" in [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md) (cluster o1-argocd-flux-gitops).
- **Acceptance:** The source is saved in `raw/` and ingested, or recorded as unavailable with the reason.
- **Drafted by:** agent on 2026-11-26

## Find named Flux-versus-Argo-CD migration case studies — status: open

- **Id:** t-20261126-5312
- **What:** A web search for 'Flux vs Argo CD comparison CNCF case study migrated adopter' returned zero results. Try CNCF case studies, KubeCon talk write-ups and vendor engineering blogs with different queries; save any primary account into `raw/` and ingest it.
- **Why:** Named adopters who moved between the two tools are the evidence the head-to-head gap lacks. It is listed under "Needs manual fetch" in [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md) (cluster o1-argocd-flux-gitops).
- **Acceptance:** The source is saved in `raw/` and ingested, or recorded as unavailable with the reason.
- **Drafted by:** agent on 2026-11-26

## Fetch the Crossplane composition functions docs page — status: open

- **Id:** t-20261126-9d1b
- **What:** https://docs.crossplane.io/latest/concepts/composition-functions/ returned an empty body; the pass read the same content from the crossplane/docs repository through gh instead. Save the rendered page into `raw/` only if the rendered text differs from the repository source, otherwise record the substitution as sufficient.
- **Why:** The rendered page is what readers see and what the tutorials cite. It is listed under "Needs manual fetch" in [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md) (cluster o7-krm-functions).
- **Acceptance:** The source is saved in `raw/` and ingested, or recorded as unavailable with the reason.
- **Drafted by:** agent on 2026-11-26

## Find the function-kro engine and Crossplane package revision source files — status: open

- **Id:** t-20261126-22b9
- **What:** The contents API returned 404 for crossplane-contrib/function-kro `engine.go` and crossplane/crossplane `apis/pkg/v1/revision.go`; the files were probably renamed or moved. List the repository trees, find the current paths, read them, and ingest the findings (function-kro feature parity, package revision activation).
- **Why:** The two source files settle function-kro parity with standalone kro and the package revision and upgrade policy. It is listed under "Needs manual fetch" in [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md) (cluster o8-crossplane-residuals).
- **Acceptance:** The source is saved in `raw/` and ingested, or recorded as unavailable with the reason.
- **Drafted by:** agent on 2026-11-26

## Read the kro-crossplane-eks-idp-lab repository — status: open

- **Id:** t-20261126-69fe
- **What:** https://github.com/suzuki0430/kro-crossplane-eks-idp-lab was found by search and not read. Read its README and manifests; if it shows kro and Crossplane used together, record it as a third-party example with the caveat that it is a lab, not a production use.
- **Why:** It may show how kro status feeds a Crossplane composite, which the residual gap on status propagation asks about. It is listed under "Needs manual fetch" in [findings/other-tool-coverage-pass-gap-dispositions](findings/other-tool-coverage-pass-gap-dispositions.md) (cluster o8-crossplane-residuals).
- **Acceptance:** The source is saved in `raw/` and ingested, or recorded as unavailable with the reason.
- **Drafted by:** agent on 2026-11-26

## Add the speaker's account of kcp workspaces to the part-1 kcp passage — status: open

- **Id:** t-20261126-88b9
- **What:** In `outputs/k8s-platform-rampup/part-1-core-architectural-principles.md`, the paragraph beginning "At the far edge of the idea is a project like kcp" could add that a KubeCon speaker describes a workspace as a Kubernetes API without nodes, created in about a second, and say plainly that the figure is an unmeasured spoken estimate. Outputs are not edited by ingest.
- **Why:** The passage predates the ingest of the KubeCon kcp talk transcript. The addition is optional because the speaker's description agrees with the passage.
- **Acceptance:** Passage revised through `sticki-summarize` or by hand, citing [examples/a-kcp-speaker-says-a-workspace-takes-about-a-second-to-create-where-a-managed-cluster-takes-half-an-hour-to-an-hour](examples/a-kcp-speaker-says-a-workspace-takes-about-a-second-to-create-where-a-managed-cluster-takes-half-an-hour-to-an-hour.md) and [entities/kcp](entities/kcp.md).
- **Drafted by:** agent on 2026-11-26

## Update the pitfalls dossier finding that predates the primary incident pages — status: open

- **Id:** t-20261126-5767
- **What:** Repair [findings/the-pitfalls-dossier-rests-on-index-summaries-an-older-crossplane-version-and-few-primary-incident-reports](findings/the-pitfalls-dossier-rests-on-index-summaries-an-older-crossplane-version-and-few-primary-incident-reports.md). The page says Skyscanner, Reddit, Spotify and Jetstack appear only as k8s.af index summaries and that the Flux blog is the only 2026 primary source. The wiki now holds primary-source pages for Skyscanner, Reddit, Spotify, Jetstack, Neon and OpenAI, so the page is stale.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page is updated to match the primary-source pages, or marked superseded with a successor.
- **Drafted by:** agent on 2026-11-26

## Reconcile the kro drift-issue framing between the kro entity and the immature-abstractions finding — status: open

- **Id:** t-20261126-aef5
- **What:** Repair [entities/kro](entities/kro.md), [findings/immature-abstractions-in-the-control-plane-ecosystem](findings/immature-abstractions-in-the-control-plane-ecosystem.md). The kro entity says the 2025-11-04 drift issue was closed as a duplicate of issue 323. The immature-abstractions finding says only that it was closed as completed and that drift handling has matured recently. Both pages mark this history unverified.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** Both pages state the same closure reason, or the difference is explained on one of them.
- **Drafted by:** agent on 2026-11-26

## Consolidate the stale-cache finding — status: open

- **Id:** t-20261126-f6ab
- **What:** Repair [findings/stale-cache-and-double-action](findings/stale-cache-and-double-action.md). The page has several correction and update sections that repeat the v1.36 staleness content and say a section previously held a different summary. It also says the StatefulSet counter was unregistered at v1.36.0, which the main section does not reflect.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page reads as one consistent statement with no stacked correction sections.
- **Drafted by:** agent on 2026-11-26

## Fix the self-contradiction in the Upjet async-operation finding — status: open

- **Id:** t-20261126-4ea1
- **What:** Repair [findings/upjet-and-crossplane-runtime-source-still-reports-reconcilesuccess-while-an-async-operation-runs](findings/upjet-and-crossplane-runtime-source-still-reports-reconcilesuccess-while-an-async-operation-runs.md). The body says only the title of pull request 8080 was read, while the page's own later correction says the body was read and that the pull request addresses composite-level stale condition replay, not async signaling. The observation text and the update disagree inside one page.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md), [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The body states what pull request 8080 covers and the correction block is folded in.
- **Drafted by:** agent on 2026-11-26

## Reconcile the KEP 5647 flag-layout finding with its correction note — status: open

- **Id:** t-20261126-58d1
- **What:** Repair [findings/kep-5647-lists-a-different-gate-shape-from-the-shipped-code-and-monitorinformerstaleness-is-not-found-in-kubernetes-source](findings/kep-5647-lists-a-different-gate-shape-from-the-shipped-code-and-monitorinformerstaleness-is-not-found-in-kubernetes-source.md). The body says whether MonitorInformerStaleness and BookmarkFunc exist at v1.36.0 is unverified, and a later correction note says they are confirmed absent. The opening text does not match the correction.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The opening text states the confirmed result.
- **Drafted by:** agent on 2026-11-26

## Add the Argo CD integration detail to the EKS kro capability example — status: open

- **Id:** t-20261126-0c37
- **What:** Repair [examples/the-eks-kro-capability-composes-ack-s3-buckets-with-deployments-and-config-maps](examples/the-eks-kro-capability-composes-ack-s3-buckets-with-deployments-and-config-maps.md). The page says the overview names Argo CD as an integration with another managed capability but gives no detail on what the Argo CD integration does. A multi-cluster claim in one review issue could not be confirmed.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page records what the AWS documentation says about the Argo CD integration, or states that it says nothing further.
- **Drafted by:** agent on 2026-11-26

## Remove research-process wording from the universal-control-plane concept and the evidence dispositions finding — status: open

- **Id:** t-20261126-f258
- **What:** Repair [concepts/universal-control-plane](concepts/universal-control-plane.md), [findings/evidence-and-fact-check-pass-gap-dispositions](findings/evidence-and-fact-check-pass-gap-dispositions.md). Both pages use research-process wording such as so far, later pass and now carrying version labels, which the timeless-voice rule discourages for pages that outputs draw on.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** Both pages state facts without process or revision wording.
- **Drafted by:** agent on 2026-11-26

## Consolidate the Crossplane v1 claims versus v2 composites comparison — status: open

- **Id:** t-20261126-9c1b
- **What:** Repair [comparisons/crossplane-v1-claims-versus-v2-namespaced-composite-resources](comparisons/crossplane-v1-claims-versus-v2-namespaced-composite-resources.md). The page is built from dated correction and update notes. Its summary line says claims are removed for new-style XRDs, while a later note says claims remain supported for legacy cluster-scoped composites. It also says the wiki did not check URL redirects, which the 404 finding already answers, and uses wording such as wiki found no removal date.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md), [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page gives one consistent claims statement and drops the process wording.
- **Drafted by:** agent on 2026-11-26

## Remove the speculative folklore attribution from the Flux jitter finding — status: open

- **Id:** t-20261126-5c41
- **What:** Repair [findings/flux-controllers-jitter-reconcile-intervals-by-plus-or-minus-5-percent-by-default](findings/flux-controllers-jitter-reconcile-intervals-by-plus-or-minus-5-percent-by-default.md). The page has a What this settles section that narrates earlier wiki pages. It also attributes the five-minute folklore to a jitter-package comment, which the sibling five-minute finding treats as unverified.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The section states the jitter facts without narration and the attribution is removed or labeled unverified.
- **Drafted by:** agent on 2026-11-26

## Narrow or archive the single-blog Radius finding — status: open

- **Id:** t-20261126-8a4e
- **What:** Repair [findings/radius-maturity-and-governance-claims-rest-on-a-single-third-party-blog](findings/radius-maturity-and-governance-claims-rest-on-a-single-third-party-blog.md). The page is marked contradicted but its body still reads as current (everything the wiki knows about Radius comes from one blog) and does not say which primary listings contradict it. Sandbox status and Microsoft origin are settled by primary listings, while the Bicep dependency and early-maturity wording remain single-source.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md), [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md), [outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale](outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page is narrowed to the claims that remain single-source, with the contradicting listings named, or it is archived.
- **Drafted by:** agent on 2026-11-26

## Consolidate the forced-finalizer-removal finding — status: open

- **Id:** t-20261126-bf15
- **What:** Repair [findings/forcing-a-finalizer-off-skips-cleanup-and-can-leak-billing-resources-or-corrupt-data](findings/forcing-a-finalizer-off-skips-cleanup-and-can-leak-billing-resources-or-corrupt-data.md). Stacked addendum sections (Addition from and Namespace-deletion evidence) repeat the no-rate point several times, and the page carries was re-read on 2026-11-26 process wording.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page is one consistent finding without addenda or process wording.
- **Drafted by:** agent on 2026-11-26

## Consolidate the propagation-modes comparison and settle the kubectl cascade version — status: open

- **Id:** t-20261126-81c8
- **What:** Repair [comparisons/background-foreground-and-orphan-propagation-modes](comparisons/background-foreground-and-orphan-propagation-modes.md). The page ends with a Correction note saying a blog is now read in full, which narrates wiki history, and the earlier paragraph it corrects is still present. The version in which kubectl --cascade began accepting string values is not established.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md), [outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics](outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The correction is folded into the body and the kubectl version is stated or marked unknown.
- **Drafted by:** agent on 2026-11-26

## Remove correction narration and the unreproducible adopter count from the Flux entity — status: open

- **Id:** t-20261126-0434
- **What:** Repair [entities/flux](entities/flux.md). The page contains a Correction note, 2026-11-26 about a replaced sentence on Flux's default interval. It also keeps the unreproducible more than 200 organizations adopter figure beside the 127-entry data file count, and uses verified language for an inference.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md), [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the interval and adopter facts directly with the 127-entry count and its source.
- **Drafted by:** agent on 2026-11-26

## Remove update narration from the Flux concepts five-minute finding — status: open

- **Id:** t-20261126-7995
- **What:** Repair [findings/the-flux-concepts-page-says-five-minutes-by-default-but-the-kustomization-and-helmrelease-references-require-the-interval-and-set-no-default](findings/the-flux-concepts-page-says-five-minutes-by-default-but-the-kustomization-and-helmrelease-references-require-the-interval-and-set-no-default.md). The page carries Update 2026-11-26 narration about items not traced being now answered, which describes wiki history.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the current answers without narration.
- **Drafted by:** agent on 2026-11-26

## Repair the concurrency and cache memory controls comparison — status: open

- **Id:** t-20261126-d5dd
- **What:** Repair [comparisons/concurrency-and-cache-memory-controls-across-flux-argo-cd-and-crossplane](comparisons/concurrency-and-cache-memory-controls-across-flux-argo-cd-and-crossplane.md). The page is marked contradicted because its Crossplane cells still call --max-reconcile-rate a per-second cap, which v2.5.0 source contradicts (a worker-pool alias with default 100). The finding on the worker-pool alias is correct.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics](outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md), [outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale](outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale.md), [outputs/products/crossplane-ramp-up](outputs/products/crossplane-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The Crossplane cells match v2.5.0 source and the status returns to active.
- **Drafted by:** agent on 2026-11-26

## Settle the UpdateFailure versus UpdateFailed naming in the Config Connector Ready example — status: open

- **Id:** t-20261126-abe6
- **What:** Repair [examples/config-connector-ready-condition-moves-through-updating-uptodate-and-updatefailure](examples/config-connector-ready-condition-moves-through-updating-uptodate-and-updatefailure.md). The page is marked contradicted. Its slug and title use UpdateFailure while shipped code uses UpdateFailed.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics](outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page uses the shipped reason name, or a successor page replaces it.
- **Drafted by:** agent on 2026-11-26

## Fix the missing pull request number and process wording on the Argo CD polling finding — status: open

- **Id:** t-20261126-a7b9
- **What:** Repair [findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes](findings/argo-cd-changed-its-default-polling-from-a-flat-180-seconds-to-120-seconds-plus-60-seconds-of-jitter-in-v3-0-and-some-docs-still-say-three-minutes.md). The sentence attributing the change says pull request with the number missing (22342 appears only in the linked example page), and the body uses later pass revision-history language.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics](outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The pull request number is stated and the revision wording is removed.
- **Drafted by:** agent on 2026-11-26

## Consolidate and promote the Config Connector dependency-graph finding — status: open

- **Id:** t-20261126-4af1
- **What:** Repair [findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering](findings/config-connector-has-no-terraform-style-dependency-graph-and-argo-cd-deletes-children-without-ordering.md). The page is still draft and organized as stacked Update from sections. Its Argo CD half is acknowledged unconfirmed. It reports a practitioner's Argo CD no-ordering claim without noting that Argo CD documents reversed wave order on prune, and cascade-delete wave behavior is unestablished.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics](outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md), [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page is consolidated, notes the documented prune wave order, and has a status matching its evidence.
- **Drafted by:** agent on 2026-11-26

## Strengthen or narrow the forced namespace finalization finding — status: open

- **Id:** t-20261126-02e8
- **What:** Repair [findings/forcing-namespace-finalization-can-leave-orphan-objects-in-a-namespace-that-no-longer-exists-and-recreating-the-namespace-may-bring-them-back](findings/forcing-namespace-finalization-can-leave-orphan-objects-in-a-namespace-that-no-longer-exists-and-recreating-the-namespace-may-bring-them-back.md). The page is draft and rests on one practitioner statement with no condition for when orphans reappear.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics](outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** A second source or an explicit single-source caveat and reproduction condition is added.
- **Drafted by:** agent on 2026-11-26

## Recheck the Cluster API MachineHealthCheck short-circuit finding against v1.15.0 final — status: open

- **Id:** t-20261126-9ae0
- **What:** Repair [findings/the-cluster-api-machine-health-check-short-circuit-is-off-by-default-so-remediation-is-unbounded-until-a-threshold-is-set](findings/the-cluster-api-machine-health-check-short-circuit-is-off-by-default-so-remediation-is-unbounded-until-a-threshold-is-set.md). The page is read at a release-candidate tag (v1.15.0-rc.0) and the final release is not confirmed by the sources.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics](outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page is confirmed or corrected against the final release.
- **Drafted by:** agent on 2026-11-26

## Promote or corroborate the kro radar-rating finding and add the EKS and bex.co details — status: open

- **Id:** t-20261126-8130
- **What:** Repair [findings/one-blog-reports-that-the-cncf-and-slashdata-q1-2026-radar-rated-kro-adopt-from-a-survey-of-more-than-400-developers](findings/one-blog-reports-that-the-cncf-and-slashdata-q1-2026-radar-rated-kro-adopt-from-a-survey-of-more-than-400-developers.md). The page is draft and single-source. The AWS EKS managed-kro and bex.co build-versus-compose details used in Part 3 come from the kro and ACK entity pages and not from this page.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics](outputs/k8s-platform-rampup/part-3-controller-and-operator-mechanics.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page cites the EKS and bex.co details it supports, or the output cites the entity pages directly.
- **Drafted by:** agent on 2026-11-26

## Tighten the Crossplane v2.4 and v2.5 memory example — status: open

- **Id:** t-20261126-7be6
- **What:** Repair [examples/crossplane-v2-4-and-v2-5-cut-memory-on-clusters-with-hundreds-to-two-thousand-crds](examples/crossplane-v2-4-and-v2-5-cut-memory-on-clusters-with-hundreds-to-two-thousand-crds.md). The page carries recheck and tightened-figure revision language and a digests caveat that contradicts its own raw-text comparison. The title says managed resources while the finding counts CRDs.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the figures with their source and a title that matches what is counted.
- **Drafted by:** agent on 2026-11-26

## Remove evolution wording from the Radius and Score sandbox finding — status: open

- **Id:** t-20261126-048a
- **What:** Repair [findings/radius-and-score-are-both-cncf-sandbox-projects-per-the-landscape-file-and-both-passed-sandbox-votes](findings/radius-and-score-are-both-cncf-sandbox-projects-per-the-landscape-file-and-both-passed-sandbox-votes.md). The page uses earlier reading, firmer than earlier drafts and confirms wording, which is evolution and process language.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the sandbox facts and their sources directly.
- **Drafted by:** agent on 2026-11-26

## Remove revision wording from the Cluster API v1.15 release-candidate finding — status: open

- **Id:** t-20261126-3bdd
- **What:** Repair [findings/cluster-api-v1-15-0-final-was-not-released-on-2026-11-26-so-every-v1-15-statement-is-a-release-candidate-claim](findings/cluster-api-v1-15-0-final-was-not-released-on-2026-11-26-so-every-v1-15-statement-is-a-release-candidate-claim.md). The page contains date of this revision and a further check phrasing instead of stating dated facts.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states dated facts without revision wording.
- **Drafted by:** agent on 2026-11-26

## Update the tofu-controller finding and entity for v0.17.0 — status: open

- **Id:** t-20261126-c701
- **What:** Repair [findings/tofu-controller-is-community-maintained-under-flux-iac-and-v0-17-0-removed-the-v1alpha1-api](findings/tofu-controller-is-community-maintained-under-flux-iac-and-v0-17-0-removed-the-v1alpha1-api.md), [entities/tofu-controller](entities/tofu-controller.md). The finding contains is now checked and refers to an earlier wiki note about version 0.16. The entity page still states that version 0.16 pairs with Terraform 1.5.7 and Flux 2.6.x as if current, although v0.17.0 is released.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** Both pages state the v0.17.0 pairing and carry no revision wording.
- **Drafted by:** agent on 2026-11-26

## Remove history wording from the Crossplane v2.5 stage-label disagreement finding — status: open

- **Id:** t-20261126-aae4
- **What:** Repair [findings/crossplane-v2-5-docs-and-source-disagree-on-stage-labels-condition-status-and-group-suffixes](findings/crossplane-v2-5-docs-and-source-disagree-on-stage-labels-condition-status-and-group-suffixes.md). The page refers to an earlier statement about management policies and deletionPolicy, which is history and not a fact about Crossplane.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the current management policy and deletionPolicy facts.
- **Drafted by:** agent on 2026-11-26

## Reconcile the LegacyCluster XRD scope finding with the 404 finding — status: open

- **Id:** t-20261126-b2e8
- **What:** Repair [findings/the-crossplane-xrd-docs-list-legacycluster-beside-v2-scopes-although-it-exists-only-on-the-v1-xrd-api](findings/the-crossplane-xrd-docs-list-legacycluster-beside-v2-scopes-although-it-exists-only-on-the-v1-xrd-api.md). The page says the scope answer is firmer than earlier drafts and that the wiki did not check old URL redirects, while the 404 finding for the old latest concepts URLs holds the answer. The two pages are inconsistent. The Crossplane ramp-up review also could not recheck it in full.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md), [outputs/products/crossplane-ramp-up](outputs/products/crossplane-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page cites the 404 finding and drops the draft and later-read wording.
- **Drafted by:** agent on 2026-11-26

## Remove earlier-text wording from the kro FAQ versus tuning page finding — status: open

- **Id:** t-20261126-de40
- **What:** Repair [findings/the-kro-docs-faq-says-a-dedicated-controller-per-rgd-while-the-tuning-page-and-source-describe-one-shared-queue](findings/the-kro-docs-faq-says-a-dedicated-controller-per-rgd-while-the-tuning-page-and-source-describe-one-shared-queue.md). The page uses earlier text wording for what is a documentation conflict inside kro's own pages.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page describes the conflict between the two documentation pages without revision wording.
- **Drafted by:** agent on 2026-11-26

## Remove process wording from the kro scale evidence finding — status: open

- **Id:** t-20261126-8c55
- **What:** Repair [findings/kro-scale-evidence-is-two-open-issues-and-a-closed-unmerged-pull-request-with-no-benchmark-and-no-named-production-adopter](findings/kro-scale-evidence-is-two-open-issues-and-a-closed-unmerged-pull-request-with-no-benchmark-and-no-named-production-adopter.md). The page uses the wiki's check and earlier text process language.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the evidence and its dates without process wording.
- **Drafted by:** agent on 2026-11-26

## Update or supersede the scale dossier finding that tells readers to recheck digest figures — status: open

- **Id:** t-20261126-4fc9
- **What:** Repair [findings/the-scale-dossier-relies-on-model-digests-for-most-numbers-so-limits-need-rechecking](findings/the-scale-dossier-relies-on-model-digests-for-most-numbers-so-limits-need-rechecking.md). The page tells readers to distrust figures that the recheck dossier says were compared with raw text and matched. It is stale and self-contradictory.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page is updated to the recheck result or marked superseded.
- **Drafted by:** agent on 2026-11-26

## State the function-kro facts directly on the entity page — status: open

- **Id:** t-20261126-38ff
- **What:** Repair [entities/function-kro](entities/function-kro.md). The page narrates what the wiki also notes instead of stating the facts directly.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the facts without narration.
- **Drafted by:** agent on 2026-11-26

## Remove process wording from the research landscape page — status: open

- **Id:** t-20261126-343d
- **What:** Repair [sources/research-landscape](sources/research-landscape.md). The page has many process-language phrases (the wiki found, the wiki's evidence, source URLs recorded in those summaries, and a 180-day staleness window described as the wiki's own).
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the landscape facts without process wording.
- **Drafted by:** agent on 2026-11-26

## Define finalizer before first use on the finalizers concept page — status: open

- **Id:** t-20261126-7e9e
- **What:** Repair [concepts/finalizers](concepts/finalizers.md). The term finalizer is used before it is defined in the page's own flow.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-4-platform-abstractions](outputs/k8s-platform-rampup/part-4-platform-abstractions.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The definition appears at or before the first use.
- **Drafted by:** agent on 2026-11-26

## Repair the GitOps revert-loop postmortem absence finding — status: open

- **Id:** t-20261126-e86f
- **What:** Repair [findings/no-named-organization-postmortem-was-found-for-a-gitops-revert-loop-a-gitops-outage-or-controller-retry-amplification](findings/no-named-organization-postmortem-was-found-for-a-gitops-revert-loop-a-gitops-outage-or-controller-retry-amplification.md). The page is marked contradicted and its text carries process wording such as now holds and still found.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale](outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the absence evidence with dates, and its status matches the evidence.
- **Drafted by:** agent on 2026-11-26

## Finish the retry and backoff comparison — status: open

- **Id:** t-20261126-c1f3
- **What:** Repair [comparisons/retry-and-backoff-controls-across-tools](comparisons/retry-and-backoff-controls-across-tools.md). The page is draft and contains correction-note wording. Its Argo CD cell does not distinguish self-heal from the separate automated-sync retry.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale](outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The Argo CD cell separates the two retry paths and the page is promoted or its draft status explained.
- **Drafted by:** agent on 2026-11-26

## Cite the source of the FAQ advice for Argo CD users on the kro owner-reference finding — status: open

- **Id:** t-20261126-417d
- **What:** Repair [findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory](findings/kro-sets-no-owner-references-on-instance-children-and-tracks-them-with-labels-and-an-applyset-inventory.md). The page does not say where the FAQ advice for Argo CD users comes from. That detail rests on a linked example page only.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale](outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page cites the FAQ directly or states the advice with the example page as its source.
- **Drafted by:** agent on 2026-11-26

## Move the Argo CD integration claim into the EKS kro overview finding — status: open

- **Id:** t-20261126-0cf7
- **What:** Repair [findings/the-amazon-eks-kro-overview-lists-resourcegraphdefinition-as-the-only-primary-resource-type-and-names-no-kro-version](findings/the-amazon-eks-kro-overview-lists-resourcegraphdefinition-as-the-only-primary-resource-type-and-names-no-kro-version.md). The page is draft. The claim that AWS names ACK and Argo CD as integrations is in the linked example, not on this page itself.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale](outputs/k8s-platform-rampup/part-5-platform-architecture-principles-and-operating-at-scale.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The claim appears on this page with its source, and the page is promoted or its draft status explained.
- **Drafted by:** agent on 2026-11-26

## Correct the Flux v2.2.0 drift-detection claim in the b1 recheck source page — status: open

- **Id:** t-20261126-cbec
- **What:** Repair [sources/research-gap-b1-recheck-flux-k8s](sources/research-gap-b1-recheck-flux-k8s.md). The page lists the Flux v2.2.0 per-release drift-detection claim as not rechecked and unverified, while Flux ramp-up stated it as settled fact.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The claim is rechecked and settled on the page, or the output carries the caveat.
- **Drafted by:** agent on 2026-11-26

## Update the persistent-volume statements around the Flux source-controller artifacts — status: open

- **Id:** t-20261126-e355
- **What:** Repair [examples/flux-controllers-expose-worker-concurrency-and-helm-cache-size-as-tuning-knobs](examples/flux-controllers-expose-worker-concurrency-and-helm-cache-size-as-tuning-knobs.md), [findings/the-stock-flux-source-controller-keeps-artifacts-in-an-emptydir-with-one-minute-retention-so-a-restart-rebuilds-them](findings/the-stock-flux-source-controller-keeps-artifacts-in-an-emptydir-with-one-minute-retention-so-a-restart-rebuilds-them.md). Flux's vertical-scaling page recommends persistent volumes in place of emptyDir. Related findings still treat the persistent-volume alternative as unread.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md), [outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The related findings state the persistent-volume recommendation and its source.
- **Drafted by:** agent on 2026-11-26

## Separate the ACK and kro ten-hour figures on the cost-of-constant-reconciliation page — status: open

- **Id:** t-20261126-83e6
- **What:** Repair [findings/cost-of-constant-reconciliation](findings/cost-of-constant-reconciliation.md). The page says kro uses the same ten-hour figure as ACK. The resync-mechanisms finding shows these are different mechanisms, a cache replay versus a real cloud re-read, so the page is misleading on its own.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page distinguishes the two mechanisms and links the resync finding.
- **Drafted by:** agent on 2026-11-26

## Remove history wording from the Flux Kustomization finalizer finding — status: open

- **Id:** t-20261126-d614
- **What:** Repair [findings/flux-kustomization-uses-finalizers-fluxcd-io-and-removes-it-even-when-waitfortermination-times-out](findings/flux-kustomization-uses-finalizers-fluxcd-io-and-removes-it-even-when-waitfortermination-times-out.md). The page contains history-of-the-research language such as now read and an earlier version of this document.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the finalizer behavior without history wording.
- **Drafted by:** agent on 2026-11-26

## Remove history wording from the force-conflicts, strip or adopt decision — status: open

- **Id:** t-20261126-402c
- **What:** Repair [decisions/force-conflicts-or-strip-or-adopt-when-two-controllers-co-own-a-field](decisions/force-conflicts-or-strip-or-adopt-when-two-controllers-co-own-a-field.md). The page contains history language (earlier draft, later pass, confirmed).
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The decision states its context and consequences without history wording.
- **Drafted by:** agent on 2026-11-26

## Describe evidence and not research passes in the o3 pass Flux postmortem finding — status: open

- **Id:** t-20261126-20fb
- **What:** Repair [findings/the-o3-pass-found-no-flux-postmortem-and-no-new-named-gitops-outage-and-the-ack-3152-and-3153-reproductions-ran-on-kind-with-moto](findings/the-o3-pass-found-no-flux-postmortem-and-no-new-named-gitops-outage-and-the-ack-3152-and-3153-reproductions-ran-on-kind-with-moto.md). The page describes research passes (later targeted pass, confirmed) and not the evidence itself.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states what the sources show and the reproduction conditions.
- **Drafted by:** agent on 2026-11-26

## Remove self-referential phrasing from the Skyscanner outage example — status: open

- **Id:** t-20261126-e4c6
- **What:** Repair [examples/skyscanner-s-2021-global-outage-an-incorrect-template-change-was-reconciled-by-argo-cd-into-deleting-478-services](examples/skyscanner-s-2021-global-outage-an-incorrect-template-change-was-reconciled-by-argo-cd-into-deleting-478-services.md). The page uses the wiki now holds phrasing about itself.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the incident facts and sources without self-reference.
- **Drafted by:** agent on 2026-11-26

## Remove verification wording from the helm-controller override-manager finding — status: open

- **Id:** t-20261126-c60e
- **What:** Repair [findings/helm-controller-has-had-a-repeatable-override-manager-flag-since-v1-5-0-and-it-is-unrelated-to-helm-v4-server-side-apply](findings/helm-controller-has-had-a-repeatable-override-manager-flag-since-v1-5-0-and-it-is-unrelated-to-helm-v4-server-side-apply.md). The page uses now confirms evolution and verification language.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the flag history without verification wording.
- **Drafted by:** agent on 2026-11-26

## Remove verification wording from the HelmChart shard label finding — status: open

- **Id:** t-20261126-5f8e
- **What:** Repair [findings/a-flux-helmchart-generated-from-a-helmrelease-takes-its-shard-label-from-spec-chart-metadata-labels](findings/a-flux-helmchart-generated-from-a-helmrelease-takes-its-shard-label-from-spec-chart-metadata-labels.md). The page uses now verified language.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the label behavior and its source.
- **Drafted by:** agent on 2026-11-26

## Remove pass wording from the Flux image automation kinds finding — status: open

- **Id:** t-20261126-53d7
- **What:** Repair [findings/flux-image-automation-kinds-are-image-toolkit-fluxcd-io-v1-with-older-versions-still-in-the-api-directory](findings/flux-image-automation-kinds-are-image-toolkit-fluxcd-io-v1-with-older-versions-still-in-the-api-directory.md). The page uses later pass and settled phrasing.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the API versions and their sources.
- **Drafted by:** agent on 2026-11-26

## Remove accumulation wording from the Flux composite tracking finding — status: open

- **Id:** t-20261126-99c5
- **What:** Repair [findings/flux-tracks-composite-resources-through-its-inventory-and-kstatus-or-cel-health-checks-and-documents-no-owner-reference-recipe-or-kro-guidance](findings/flux-tracks-composite-resources-through-its-inventory-and-kstatus-or-cel-health-checks-and-documents-no-owner-reference-recipe-or-kro-guidance.md). The page uses now holds enough reports phrasing.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page states the evidence without accumulation wording.
- **Drafted by:** agent on 2026-11-26

## Describe the Reddit outage example without reference to a superseded index page — status: open

- **Id:** t-20261126-79b4
- **What:** Repair [examples/reddit-s-march-2023-pi-day-outage-a-kubernetes-1-24-upgrade-removed-the-master-node-label-that-calico-route-reflectors-selected](examples/reddit-s-march-2023-pi-day-outage-a-kubernetes-1-24-upgrade-removed-the-master-node-label-that-calico-route-reflectors-selected.md). The page describes its sourcing history relative to a superseded index page. It also states a reconstructed timeline and a 52 million user count that come from a secondary retelling.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/flux-ramp-up](outputs/products/flux-ramp-up.md), [outputs/k8s-platform-rampup/part-1-core-architectural-principles](outputs/k8s-platform-rampup/part-1-core-architectural-principles.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The page names its primary and secondary sources and drops the sourcing history.
- **Drafted by:** agent on 2026-11-26

## Corroborate the closed-as-not-planned status of Upjet issue 3037 — status: open

- **Id:** t-20261126-19d1
- **What:** Repair [examples/provider-restart-blocks-a-crossplane-resource-on-external-create-pending](examples/provider-restart-blocks-a-crossplane-resource-on-external-create-pending.md). The closed-as-not-planned status of issue 3037 comes from a single secondary summary and is not restated by the issue page. Wiki pages disagree on whether the wording is established.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/crossplane-ramp-up](outputs/products/crossplane-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The status is confirmed against the issue page or labeled as secondary.
- **Drafted by:** agent on 2026-11-26

## Date the VSHN figures on the VSHN AppCat example — status: open

- **Id:** t-20261126-2af5
- **What:** Repair [examples/vshn-appcat-sells-self-service-databases-queues-and-object-storage-through-composition-functions](examples/vshn-appcat-sells-self-service-databases-queues-and-object-storage-through-composition-functions.md). The page states the Swiss attribution and the roughly-three-years figure as present facts, though the figure is from VSHN's December 2023 post. The page's own source is only the research-composition dossier.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/crossplane-ramp-up](outputs/products/crossplane-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The figure is dated to its post and the attribution is sourced.
- **Drafted by:** agent on 2026-11-26

## Remove the corrects-earlier-statements section wording from the Crossplane entity — status: open

- **Id:** t-20261126-3456
- **What:** Repair [entities/crossplane](entities/crossplane.md). The v2.5.0 section says it corrects earlier statements on this page, which is evolution language inside the wiki and may hide stale statements elsewhere on the page.
- **Why:** The output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) found this while checking [outputs/products/crossplane-ramp-up](outputs/products/crossplane-ramp-up.md) against the wiki, and the outputs draw on these pages.
- **Acceptance:** The section states the v2.5.0 facts and the rest of the page is checked for stale statements.
- **Drafted by:** agent on 2026-11-26

## Decide whether to restore the Flux five-minute origin speculation in Part 2 — status: open

- **Id:** t-20261126-1b50
- **What:** Decide whether Part 2 of the tutorial series should restore the speculation about the origin of the Flux five-minute sentence. The five-minute-sentence finding says the origin is a 2022-08-10 docs commit with no stated reason and treats the jitter-package comment as an unverified inference. The jitter finding says that comment may feed the five-minute folklore. Part 2 now states only the commit and the one-minute flux create flag and drops the speculation, so no ruling is needed unless the speculation should be restored. Pages: [findings/the-flux-concepts-page-five-minute-sentence-replaced-one-minute-in-an-august-2022-docs-commit-with-no-stated-reason](findings/the-flux-concepts-page-five-minute-sentence-replaced-one-minute-in-an-august-2022-docs-commit-with-no-stated-reason.md), [findings/flux-controllers-jitter-reconcile-intervals-by-plus-or-minus-5-percent-by-default](findings/flux-controllers-jitter-reconcile-intervals-by-plus-or-minus-5-percent-by-default.md).
- **Why:** Two wiki pages disagree, and the output review of 2026-11-26 ([findings/outputs-review-2026-11-26](findings/outputs-review-2026-11-26.md)) removed the speculation from [outputs/k8s-platform-rampup/part-2-krm-and-api-machinery](outputs/k8s-platform-rampup/part-2-krm-and-api-machinery.md) pending a ruling.
- **Acceptance:** A decision is recorded either to keep the document as it stands or to restore the speculation, and the two findings agree.
- **Drafted by:** agent on 2026-11-26

## Make the orphan and dangling-link checks work with markdown links — status: open

- **Id:** t-20261126-a2e4
- **What:** sticki-lint checks 3 (orphan pages) and 4 (dangling links) look only for `[[wikilinks]]`, so after the wikilink conversion it would report every page as an orphan and find no dangling links. Until the plugin reads markdown links, use `python3 -I bin/gh_links.py --check` for dangling links and treat lint orphan results as invalid. Either request markdown-link support in the sticki-wiki plugin source (never edit the installed cache) or add an orphan report to `bin/gh_links.py` (pages with no inbound markdown link from another page, excluding `index.md` and `type: output` pages).
- **Why:** The wiki now stores relative markdown links so that GitHub renders them, which the lint skill does not recognize.
- **Acceptance:** Orphan and dangling-link checks give correct results on the converted wiki.
- **Drafted by:** agent on 2026-11-26

## Done

Done and dropped todos are archived in [todo-archive](todo-archive.md) (118 done, 2 dropped as of 2026-11-26). Move a todo there once it is marked done or dropped.
