---
title: "kro (kube-resource-orchestrator): Releases, ecosystem and adoption"
type: entity
status: active
created: 2026-11-25
updated: 2026-12-10
facet_of: "[[entities/kro]]"
sources:
  - id: bex-co-kro-radar-post
    hash: 748c0bc7495e
    ingested: 2026-11-26
  - id: resource-composition-with-kro
    hash: 1d5781610376
    ingested: 2026-11-26
  - id: research-gap-m2-ownership-gc
    hash: 62aafaded9c0
    ingested: 2026-11-26
  - id: research-gitops-pull-based-delivery
    hash: 335ba8f50b2b
    ingested: 2026-11-25
  - id: research-composite-resource
    hash: 8640896d06b9
    ingested: 2026-11-25
  - id: research-gap-g3-kro
    hash: e8d7c5923d98
    ingested: 2026-11-26
  - id: research-gap-g1-other-tool-pitfalls
    hash: a942f0ae1b1b
    ingested: 2026-11-26
  - id: research-gap-o5-kro-ecosystem
    hash: 7905031da128
    ingested: 2026-11-26
  - id: kro-crossplane-eks-idp-lab
    hash: f0aca2c3a492
    ingested: 2026-12-10
---

# kro (kube-resource-orchestrator): Releases, ecosystem and adoption

## Relationship to GitOps

A platform team defines a ResourceGraphDefinition that becomes a new CRD, and developers commit one small instance to Git that kro expands into underlying resources, composing with ACK, Config Connector, and Azure Service Operator. kro brings its own in-cluster dynamic controller with continuous reconciliation and drift detection, so it runs a second loop beneath the GitOps agent's loop, and it validates CEL expressions at creation time. [[sources/research-gitops-pull-based-delivery]] See [[findings/two-reconcile-loops-hide-status-and-drift-at-two-layers]] and [[concepts/gitops-pull-based-delivery]].

## Hosting under Argo CD and use inside Crossplane

For Argo CD, the FAQ says to add an ownerReference and an `argocd.argoproj.io/tracking-id` annotation to every templated resource, which also partly answers how kro marks children. The FAQ example uses `controller: false` and `blockOwnerDeletion: true`. [[sources/research-gap-m2-ownership-gc]] AWS offers kro as a managed EKS capability that composes ACK resources. The Crossplane project's `function-kro` embeds kro's graph builder in a pipeline step. See [[examples/kro-resources-need-owner-references-and-tracking-ids-to-be-tracked-by-argo-cd]], [[examples/the-eks-kro-capability-composes-ack-s3-buckets-with-deployments-and-config-maps]], [[entities/function-kro]], and [[comparisons/crossplane-composition-functions-versus-kro-resource-graph-execution-models]]. [[sources/research-composite-resource]]
A third-party learning lab runs kro 0.9.4 with Crossplane 2.4.2 and the AWS provider on EKS. In its default variant a kro ResourceGraphDefinition lists six Crossplane managed resources as graph nodes, with no composite resource, and gates dependents on each managed resource's `Ready` and `Synced` conditions. Its README says kro does not call the AWS API, so the provider is a separate need. The author calls the lab a learning design choice and not a production use. See [[examples/kro-resource-graph-composes-crossplane-managed-resources-and-reads-their-status-in-a-third-party-lab]]. [[sources/kro-crossplane-eks-idp-lab]]

## Released version v0.10.0, the Graph API, and governance

The latest stable release is v0.10.0, published 2026-11-10. The previous stable release was v0.9.4 (2026-09-04), and a v0.10.0-rc.0 prerelease followed on 2026-09-22, so a September 2026 blog that cites v0.9.x described the stable release of its day. That settles the version discrepancy noted earlier in this page: the documentation was not newer than the release, and the blog was not stale. The earlier line in this page that the site "showed version 0.10.0" while third-party material said v0.9.x is therefore explained by timing. [[sources/research-gap-g3-kro]]

**Tuning at v0.10.0.** The defaults are 1 dynamic-controller worker, a 36000 second resync, 20 retries, backoff from 200 ms to 1000 s with a bucket of 10 events per second and burst 100, and client QPS 100 with burst 150. New or newly recorded settings are a 30 second `watchSyncTimeout`, a Graph controller with its own concurrency (1), `applyConcurrency` 20, a collection limit of 1000 items and 10 dimensions, and a CEL cost limit of 0 (disabled). The instance requeue interval is 3 seconds with exponential backoff that doubles up to five minutes. At v0.9.4 the same setting is described as a fixed delay, so the exponential backoff appears to be new in v0.10.0, which is an inference from comparing two pages. The docs call the shared queue a design principle and say per-RGD queues may replace it in future versions. See [[examples/kro-shared-queue-tunes-throughput]] and [[findings/a-kro-foreach-collection-above-the-1000-item-default-limit-gets-stuck-during-deletion]].

**Instance conditions and state.** An instance has four built-in conditions, `InstanceManaged`, `GraphResolved`, `ResourcesReady`, and the root `Ready`, and the docs say to rely only on `Ready` because sub-conditions may change. The `state` field is reserved and kro-driven. The Instances page lists ACTIVE, IN_PROGRESS, DELETING, and ERROR, while the Schema page adds FAILED. The annotation `kro.run/reconcile: suspended` suspends one instance for debugging. See [[findings/kro-reserves-the-right-to-change-instance-sub-conditions-so-only-ready-is-a-stable-contract]] and [[findings/the-kro-docs-disagree-on-whether-an-instance-state-of-failed-exists]].

**Dependencies and readiness.** Every CEL reference is a dependency edge, including references written with the optional operator. Resources that reference only `schema` are created in parallel. In an RGD, dependents wait for the upstream `readyWhen`, and `readyWhen` may reference only the resource itself or `each`. `includeWhen` controls existence, and skipping a resource skips its dependents. See [[findings/a-kro-includewhen-on-a-volatile-upstream-status-field-makes-resources-flip-flop]] and [[comparisons/ordering-models-flux-argo-cd-kro-crossplane]].

**Status schema.** An RGD's `spec.schema.status` maps field names to CEL expressions, and the generated CRD gives them typed schemas. kro adds `conditions` and `state` to every instance status and overrides any user-defined `state`. Authors build conditions with `runtime.newCondition`, and one entry can return a list. RGD-level `status.state` is a separate enum, `Active` or `Inactive`, with `Active` requiring `GraphAccepted`, `KindReady`, and `ControllerReady` to be True. See [[concepts/spec-status-split]].

**The Graph API.** `Graph` (`kro.run/v1alpha1`) is alpha, off by default behind the `GraphKind` gate, and carries no compatibility guarantee. It has no schema, no generated API, and no instances, and its nodes come in five kinds. The RGD controller now runs on the graph engine unconditionally and issues `GraphRevision` objects, while RGD stays a separate Kind that is not deprecated. In a Graph, `readyWhen` feeds status only and does not gate downstream nodes. See [[findings/enabling-the-kro-graph-api-needs-a-manual-crd-apply-because-helm-does-not-update-crds-on-upgrade]], [[findings/a-kro-graph-has-no-revision-history-and-sets-no-owner-references-on-the-resources-it-creates]], and [[findings/kro-readywhen-gates-dependents-in-a-resource-graph-definition-but-only-reports-health-in-the-alpha-graph-api]].

**Governance.** The kro README, kro.run, and the Kubernetes community SIG Cloud Provider README all say kro is a subproject of Kubernetes SIG Cloud Provider, and the repository is under kubernetes-sigs. The kro.run footer adds that Kubernetes is a CNCF graduated project, which is a statement about Kubernetes and not about kro. No first-party page read calls kro a CNCF sandbox, incubating, or graduated project, and absence from the CNCF landscape was not verified. On main, the maintainers are a-hilaly, jakobmoellerdev, and jlbutler, with four reviewers, and a 2026-11-23 commit moved one maintainer to emeritus. The in-repo roadmap is dated 2026-04-03 and lags the release, and no promotion timeline for Graph was found. See [[findings/the-kro-in-repo-roadmap-predates-the-v0-10-0-release-and-gives-no-graph-promotion-timeline]].

## First-party pitfall reports from the other-tool pitfalls dossier

The 2026-11-26 dossier read kro's issue tracker and release notes and found user reports and one fault-injection finding, but no production postmortem. kro v0.8.0 (2026-01-28) blocks breaking CRD changes by default with the `kro.run/allow-breaking-changes` override, and issue 1395 says the error did not name the override, which pushed a live-cluster user toward deleting the RGD. Issue 1391 says an added `enum=` or CEL `validation=` marker is accepted but never patched into the live CRD. See [[findings/a-kro-breaking-change-error-did-not-name-the-override-annotation-and-an-added-enum-or-cel-marker-was-not-patched-into-the-live-crd]]. Issue 886 says one misconfigured RGD blocked updates to every other RGD until it was deleted and the controller restarted ([[findings/one-unhealthy-kro-resource-graph-definition-blocked-updates-to-every-other-definition]]). Issue 1171, from the fault-injection tool kamera on v0.8.4, says a crash mid-deletion can leave the instance finalizer and children, and it was open and unconfirmed ([[findings/a-kro-controller-crash-during-instance-deletion-can-leave-the-finalizer-and-children-according-to-a-fault-injection-report]]). v0.10.0 (2026-11-10) lists graph-cleanup fixes and a per-resource deletion policy, but the dossier did not tie them to 1171. [[sources/research-gap-g1-other-tool-pitfalls]]

## Updates from the o5 kro ecosystem dossier

Update 2026-11-26: the o5 dossier confirms the governance wording above from the README, the SIG README, and OWNERS files, and adds that the live kro.run roadmap still lists v0.10.0 as "Next" after the release. The Graph design document says an RGD "internally is a graph" and Graph "does not replace or deprecate the RGD Kind", and a newer proposal, KREP-026 propagation control (issue 1510), was opened 2026-11-13. No Graph promotion timeline and no CNCF listing check exist yet. See [[decisions/build-platform-apis-on-resourcegraphdefinitions-or-track-the-alpha-graph-api]]. [[sources/research-gap-o5-kro-ecosystem]]

Correction note: the docs FAQ still says kro "deploys a dedicated controller" per RGD, but the tuning page and the v0.10.0 source describe one shared queue, see [[findings/the-kro-docs-faq-says-a-dedicated-controller-per-rgd-while-the-tuning-page-and-source-describe-one-shared-queue]]. Scale evidence stays qualitative, see [[findings/kro-scale-evidence-is-two-open-issues-and-a-closed-unmerged-pull-request-with-no-benchmark-and-no-named-production-adopter]]. The function-kro integration now has a documented difference list, see [[findings/function-kro-lists-documented-behavioral-differences-from-upstream-kro-so-its-full-parity-claim-reads-as-same-engine-with-gaps]].

## Managed kro on Amazon EKS (EKS Capabilities overview)

The Amazon EKS documentation page "Resource composition with kro" states that under EKS Capabilities kro is "fully managed by AWS", so customers do not install, maintain, or scale kro controllers on their clusters. It describes the RGD as the single primary resource type, composes native resources and any installed CRD, and names two integrations with other EKS managed capabilities: ACK for AWS resources and Argo CD for deploying kro custom resources across clusters. A customer enables it by creating a kro capability resource through the console, the CLI, or an infrastructure-as-code tool. The page is vendor documentation, it names no kro version, no scale limit, and no mention of the alpha `Graph` kind, and its example is `kro.run/v1alpha1`. It is the first-party AWS statement behind the earlier remark that AWS offers kro as a managed capability, and it is still not evidence of production adopters or scale. See [[findings/the-amazon-eks-kro-overview-lists-resourcegraphdefinition-as-the-only-primary-resource-type-and-names-no-kro-version]]. [[sources/resource-composition-with-kro]]

## The bex.co radar post, read in full (secondary)

The bex.co post of 2026-07-29 is now read in full, and it repeats what [[entities/kro/kro-controller#Correction on the controller model and adoption evidence|entities/kro/kro-controller#correction-on-the-controller-model-and-adoption-evidence]] already recorded as a secondary-only claim: the CNCF and SlashData Q1 2026 Platform Engineering Radar rated kro "Adopt" in application delivery next to Helm and Backstage, from a Q4 2025 survey of more than 400 developers. The radar itself is still unread, so the placement stays attributed to the blog. The post names no company running kro in production and reports no scale figure or incident, so it does not fill the adopter gap. Its author is a Cluster API platform company that is evaluating kro, see [[examples/bex-co-weighs-a-kro-resourcegraphdefinition-against-a-hand-rolled-operator-for-a-cluster-api-paas-on-hetzner]]. See [[findings/one-blog-reports-that-the-cncf-and-slashdata-q1-2026-radar-rated-kro-adopt-from-a-survey-of-more-than-400-developers]].

Correction note on dates: the post says kro was introduced as a joint Google, AWS, and Microsoft experiment in "late 2024", while this page records the announcement on 2025-01-30. The announcement date here comes from a stronger source, so the post's wording is treated as loose, and the discrepancy is recorded and not resolved. The post's description of kro as a SIG Cloud Provider subproject agrees with the governance section above, and its title wording about CNCF refers to the survey's sponsor and not to kro's project status. [[sources/bex-co-kro-radar-post]]
