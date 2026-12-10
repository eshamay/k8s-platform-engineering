---
title: "kro-crossplane-eks-idp-lab (suzuki0430): README and kro/Crossplane manifests"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: kro-crossplane-eks-idp-lab
    hash: f0aca2c3a492
    ingested: 2026-12-10
aliases: []
tags: [kro, crossplane, managed-resource, eks, third-party, lab, status, readywhen]
---

# kro-crossplane-eks-idp-lab (suzuki0430): README and kro/Crossplane manifests

> [!NOTE]
> **Raw file:** `raw/kro-crossplane-eks-idp-lab.md` (sha256 prefix f0aca2c3a492)<br>
> **Kind:** Repository files from https://github.com/suzuki0430/kro-crossplane-eks-idp-lab at commit d607397747f2172bf05fec30cddcaccd0320e1f9, fetched 2026-12-10: `README.md` (in Japanese), `platform/storage-app.yaml` (the kro RGD), `platform/composition/` (XRD, Composition, Function), the other `platform/*.yaml`, and `infrastructure/bootstrap.yaml`.<br>
> **Left out:** scripts, tests, CRD copies, `docs/` (including `docs/verification.md` and `docs/composition-comparison.md`) and images. Claims about the verification runs rest on the README's own statements.<br>
> **Kind of evidence:** a personal learning lab by one author. It is not a production deployment.<br>
> **Translation:** the README is Japanese. Each Japanese quote below is the original text, followed by an English translation marked as a translation.

## Summary

The lab builds a self-service "app with S3" API, `StorageApp`, on EKS. A developer applies one `StorageApp`, and the platform creates a Deployment, a Service, a ServiceAccount, an S3 bucket with a public-access block and default encryption, an IAM role with an inline policy, and an EKS Pod Identity association.

The repository carries two implementations of the same API and uses one at a time. By default (`COMPOSER=kro`) a kro ResourceGraphDefinition declares the whole graph, and the Crossplane AWS provider's namespaced managed resources (MRs) are nodes in it. There is no Crossplane composite resource in that variant. The alternative (`COMPOSER=crossplane`) uses a Crossplane XRD, a Composition and `function-go-templating`, and installs no kro. The README says the two variants share an API name and need separate lab ids and fresh clusters.

In the default variant, status flows from the Crossplane MRs into kro: kro reads each MR's `Ready` and `Synced` conditions in `readyWhen`, reads provider fields such as `status.atProvider.arn` into dependent resources, and projects MR conditions and annotations into the `StorageApp` instance status. No manifest feeds kro status into a Crossplane composite, and none feeds a composite's status into a kro instance.

## Key claims

- The README states the goal as one API producing the whole stack. Original: "ひとつの `StorageApp` からアプリ、専用S3、IAMロール、EKS Pod Identityを用意します。" Translation (my rendering, not a quote): From a single `StorageApp` it prepares the app, a dedicated S3 bucket, an IAM role, and EKS Pod Identity. (`README.md`, opening)
- In the default variant kro creates the MRs directly and no Composition is involved. Original: "既定の `COMPOSER=kro` では、Compositionは使わずKROが名前空間（Namespace）に属するMRを直接生成します。" Translation (my rendering, not a quote): With the default `COMPOSER=kro`, no Composition is used and KRO directly creates the namespaced MRs. (`README.md`, intro after the diagram)
- The author says the choice is for learning, not a need. Original: "Crossplane v2単独でもKubernetesリソースを合成できるため、これは学習のための設計上の選択です。" Translation (my rendering, not a quote): Crossplane v2 alone can also compose Kubernetes resources, so this is a design choice made for learning. (`README.md`, intro)
- The README separates the two tools' jobs: kro does not touch AWS. Original: "KRO本体はAWS APIを操作しません。" Translation (my rendering, not a quote): KRO itself does not operate the AWS API. (`README.md`, intro)
- The Composition variant is the alternative, and the two cannot be switched in place. Original: "`COMPOSER=crossplane` では [XRD・Composition・Function](platform/composition/) を使います。" Translation (my rendering, not a quote): `COMPOSER=crossplane` uses the XRD, Composition and Function. Original: "同じAPI名を使うため、切り替えには別のLAB_IDと新規EKSが必要です。" Translation (my rendering, not a quote): Because they use the same API name, switching needs a separate LAB_ID and a new EKS cluster. (`README.md`, intro)
- The README's diagram draws kro producing MRs: "KRO --> MR[Crossplane Managed Resources]" (`README.md`, mermaid flowchart).
- The author labels the scope as a shared-namespace learning demo and lists what a company platform would still need. Original: "名前空間を共有する学習デモです。" Translation (my rendering, not a quote): This is a learning demo that shares a namespace. Original: "管理クラスタの復旧・RGDの段階的更新は、自社IDPへの採用前に別途設計が必要です。" Translation (my rendering, not a quote): Recovery of the management cluster and staged RGD updates need separate design before adoption in an in-house IDP. (`README.md`, "権限と運用の境界")
- The README records one verification run on a new cluster. Original: "2026-10-02に新規EKS上で、実S3の読み書き・権限不足からの復旧・削除後の保持と再接続を検証しました。" Translation (my rendering, not a quote): On 2026-10-02, on a new EKS cluster, I verified real S3 reads and writes, recovery from missing permissions, and retention and reconnection after deletion. (`README.md`, opening; the detail is in the omitted `docs/verification.md`)
- The tests fake only the AWS side. Original: "kind + 実KRO + 実CRD。AWSの状態（status）のみ模擬" Translation (my rendering, not a quote): kind plus real KRO plus real CRDs; only the AWS status is simulated. This is the comment on the `make graph` target. (`README.md`, "作成と検証")
- S3 retention on app deletion is set through MR management policies, with no deletion policy on the namespaced MRs. Original: "S3保持は `managementPolicies: [Observe, Create, Update, LateInitialize]` で指定します。" Translation (my rendering, not a quote): S3 retention is set with `managementPolicies: [Observe, Create, Update, LateInitialize]`. (`README.md`, "バージョン")
- The RGD takes its identity fields from the instance schema: "storageId: string | required=true immutable=true maxLength=16" (`platform/storage-app.yaml`, `spec.schema.spec`).
- The RGD reads a platform ConfigMap as an external reference, and uses it in MR fields: "crossplane.io/external-name: ${platformConfig.data.bucketPrefix}${schema.spec.storageId}" (`platform/storage-app.yaml`, node `bucket`).
- Each MR node gates its dependents on two Crossplane conditions: "- ${bucket.status.conditions.exists(c, c.type == 'Ready' && c.status == 'True')}" and "- ${bucket.status.conditions.exists(c, c.type == 'Synced' && c.status == 'True')}" (`platform/storage-app.yaml`, node `bucket`, `readyWhen`). The same pair appears on `publicAccess`, `encryption`, `role`, `rolePolicy` and `association`.
- kro passes a Crossplane provider's observed field into a later MR: "roleArn: ${role.status.atProvider.arn}" (`platform/storage-app.yaml`, node `association`).
- kro passes a provider field into a Deployment's pod template: "platform.example.com/association: ${association.status.atProvider.associationId}" (`platform/storage-app.yaml`, node `deployment`).
- kro reads the Crossplane external-name annotation of one MR into another: "bucket: ${bucket.metadata.annotations['crossplane.io/external-name']}" (`platform/storage-app.yaml`, node `publicAccess`).
- A reference creates a graph dependency without a functional use: "# A real reference makes policy readiness an explicit graph dependency." with "platform.example.com/policy: ${rolePolicy.metadata.name}" (`platform/storage-app.yaml`, node `association`).
- The instance status is built from MR fields and conditions with CEL: "bucketName: ${bucket.metadata.annotations['crossplane.io/external-name']}" and "storageMessage: ${bucket.status.?conditions.orValue([]).filter(c, c.type == 'Synced').map(c, c.?message.orValue('')).join('; ')}" (`platform/storage-app.yaml`, `spec.schema.status`). The `identityMessage` and `associationMessage` fields use the same expression on `role` and `association`.
- The Deployment node's readiness is three CEL comparisons, one of them "- ${deployment.status.?availableReplicas.orValue(0) == deployment.spec.replicas}" (`platform/storage-app.yaml`, node `deployment`, `readyWhen`).
- The `serviceAccount` and `service` nodes have no `readyWhen` (`platform/storage-app.yaml`).
- kro's controller gets its permissions on the Crossplane MR kinds through an aggregated ClusterRole: "rbac.kro.run/aggregate-to-controller: 'true'" (`platform/rbac.yaml`), with rules for `s3.aws.m.upbound.io`, `iam.aws.m.upbound.io` and `eks.aws.m.upbound.io`, and `rbac: mode: aggregation` in `platform/kro-values.yaml`.
- Crossplane's provider activation is restricted to six MR kinds: `defaultActivations: []` in `platform/crossplane-values.yaml`, and a `ManagedResourceActivationPolicy` named `storage-app` in `platform/activation.yaml`.
- The Composition variant is a Pipeline with one Go-templating step: "# A single Go-templating Function composes native Kubernetes resources and AWS MRs." (`platform/composition/composition.yaml`, header comment).
- The Composition derives composite status from composed-resource conditions. The template loops over node ids with "{{- $r := getComposedResource $ $id | default dict -}}" and reads `Ready` and `Synced` from each, then writes the XR `status` fields `bucketName`, `endpoint`, `availableReplicas`, `storageMessage`, `identityMessage` and `associationMessage` (`platform/composition/composition.yaml`). This is the same set of status fields the RGD projects.
- The Composition sets XR readiness explicitly: "# Explicit XR readiness prevents a partially rendered graph from becoming Ready." with the annotation "gotemplating.fn.crossplane.io/ready:" set from `$allReady` on the XR (`platform/composition/composition.yaml`).
- The Composition gates later resources on earlier ones by emitting them only after the bucket is ready: "{{- if or (not (empty (index $seen" followed by the `publicAccess` id, so the resource is emitted once it exists or the bucket is ready (`platform/composition/composition.yaml`).
- The XRD is namespaced and pins its Composition: "scope: Namespaced" and "enforcedCompositionRef:" with "name: storage-app" (`platform/composition/xrd.yaml`).
- The XRD declares the immutability rule in the schema: "- rule: self == oldSelf" with the message "storageId is immutable; recreate to reconnect." (`platform/composition/xrd.yaml`). The RGD uses the `immutable=true` marker for the same rule.
- The provider authenticates with Pod Identity and no stored keys: "credentials:" with "source: PodIdentity" in the `ProviderConfig` (`platform/tenant.yaml`).
- The developer role can create `storageapps` and read only pods, events, services and logs, with no verbs on MRs or ConfigMaps: `resources: [storageapps]` in `storage-app-developer` (`platform/tenant.yaml`).

## Pages touched by this source

[[examples/kro-resource-graph-composes-crossplane-managed-resources-and-reads-their-status-in-a-third-party-lab]] carries the walkthrough. [[findings/no-documentation-was-found-of-a-standalone-kro-controller-feeding-a-crossplane-composite-and-function-kro-s-readiness-link-is-unlocated]] now records what this lab does and does not show. [[entities/kro]] and [[concepts/managed-resource]] hold the use in context.
