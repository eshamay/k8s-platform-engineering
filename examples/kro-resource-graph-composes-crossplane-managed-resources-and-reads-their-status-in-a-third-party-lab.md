---
title: "A kro resource graph composes Crossplane managed resources and reads their status, in a third-party lab"
type: example
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: kro-crossplane-eks-idp-lab
    hash: f0aca2c3a492
    ingested: 2026-12-10
aliases: []
tags: [kro, crossplane, managed-resource, status, readywhen, third-party, lab, eks]
---

# A kro resource graph composes Crossplane managed resources and reads their status, in a third-party lab

> [!NOTE]
> **Evidence level:** a personal learning lab by one author, not a production deployment. The author describes it as a learning demo and lists the design work still needed before an in-house platform could use it. [[sources/kro-crossplane-eks-idp-lab]]

## Scenario

The lab publishes one `StorageApp` API on EKS. A developer applies a `StorageApp` with a storage id, an image and a replica count, and the platform creates the app, a dedicated S3 bucket with a public-access block and encryption, an IAM role with a policy, and an EKS Pod Identity association that lets the pod reach the bucket. The author's default design has kro own the API and the graph, and Crossplane's AWS provider own the cloud calls. The README states the split: kro does not operate the AWS API, so something else must. [[sources/kro-crossplane-eks-idp-lab]]

## How the two tools are wired together

In the default variant the ResourceGraphDefinition lists six Crossplane managed resources (bucket, public-access block, encryption configuration, role, role policy and Pod Identity association) next to a Deployment, a Service and a ServiceAccount. Crossplane provider activation is limited to those six kinds. There is no Crossplane composite resource, XRD or Composition in this variant: kro stands where a composite would stand, and the managed resources are its children. See [[concepts/managed-resource]] for the managed resource, and [[concepts/composite-resource]] for the composite that this variant leaves out. [[sources/kro-crossplane-eks-idp-lab]]

The repository also carries the same API built the other way, as a Crossplane XRD, a Composition and `function-go-templating`, with no kro installed. The two are alternatives. They share an API name, so the README says switching needs a separate lab id and a fresh cluster. That makes the lab a side-by-side comparison of two ways to publish one API, as well as an example of the two tools working together. See [[comparisons/crossplane-composition-functions-versus-kro-resource-graph-execution-models]]. [[sources/kro-crossplane-eks-idp-lab]]

## Which way status flows

Status flows from the Crossplane managed resources into the kro instance. It never flows the other way, and no manifest connects a kro instance to a Crossplane composite. The RGD uses four mechanisms.

1. **Readiness gates.** Each managed-resource node declares a `readyWhen` list with two CEL expressions, one for the managed resource's `Ready` condition being `True` and one for its `Synced` condition being `True`. A dependent node does not start until both hold. This puts Crossplane's own two conditions, described in [[concepts/conditions]], to work as kro's readiness signal. See [[findings/kro-readywhen-gates-dependents-in-a-resource-graph-definition-but-only-reports-health-in-the-alpha-graph-api]].
2. **Provider output fields used as inputs.** The association node reads `role.status.atProvider.arn` for its `roleArn`, and the Deployment's pod template reads `association.status.atProvider.associationId` as an annotation. Each of these is both a value and a dependency edge, because kro orders nodes by the expressions that reference one another.
3. **The external-name annotation.** The bucket's name is read back from the `crossplane.io/external-name` annotation on the managed resource and passed into the public-access block, the encryption configuration, the role policy and the pod's environment.
4. **Instance status fields.** The `StorageApp` status maps names to CEL expressions: `bucketName` from the external-name annotation, `availableReplicas` from the Deployment, and three message fields (`storageMessage`, `identityMessage`, `associationMessage`) that filter a managed resource's conditions for type `Synced` and join their messages. The messages let a developer who can only read the `StorageApp` see why a provider call failed, without access to the managed resources. The README ties this to a failure test that removes a permission, observes `Ready=False`, and restores it; the detail is in a document that was not ingested. [[sources/kro-crossplane-eks-idp-lab]]

The Composition variant computes the same six status fields in a Go template. It reads each composed resource's `Ready` and `Synced` conditions with `getComposedResource`, combines them into one flag, and sets that flag as the composite's readiness through the function's ready annotation. A comment in the template says the explicit flag keeps a partly rendered graph from becoming `Ready`. Here Crossplane's composed-resource status feeds the Crossplane composite through a function, which is the same direction (children to parent) as the kro variant, with the Go template doing the work the CEL expressions do in kro. See [[findings/a-crossplane-composed-resource-counts-as-ready-only-when-the-function-sets-ready-true-so-unspecified-readiness-leaves-the-xr-creating]]. [[sources/kro-crossplane-eks-idp-lab]]

## What this example answers on status propagation

The residual question was whether kro status feeds a Crossplane composite, or a Crossplane composite's status feeds a kro instance. In this lab neither happens. Crossplane managed-resource status feeds a kro instance, through `readyWhen`, through `status.atProvider` field references and through the instance's status expressions. The composite-resource path (a function building the composite's status from composed resources) is a separate variant that does not run alongside kro. The route by which kro's graph engine feeds a composite is `function-kro`, covered by [[entities/function-kro]] and [[findings/function-kro-approximates-kro-built-in-conditions-from-one-run-and-writes-only-declared-status-paths-to-the-desired-xr]], and this lab does not use it. [[sources/kro-crossplane-eks-idp-lab]]

## Other design points

- **Deletion keeps the data.** The bucket and its protection settings use the management policies `Observe`, `Create`, `Update` and `LateInitialize`, with no `Delete`. Removing the managed resource therefore leaves the bucket and its objects, and creating a `StorageApp` with the same storage id reconnects to it. The `storageId` field is immutable in both variants. See [[concepts/managed-resource]].
- **Developers cannot touch the managed resources.** The developer role can write `StorageApp` objects and read pods, events, services and logs. kro's controller receives its rights on the Crossplane kinds through an aggregated ClusterRole. See [[entities/kro]].
- **Testing is layered.** According to the README, the kro graph and the Composition each run on a local cluster with the real tool and its real CRDs while only the AWS status is simulated, before the end-to-end run on EKS. [[sources/kro-crossplane-eks-idp-lab]]

## Lesson

Where a platform wants kro's CEL status and readiness model over Crossplane's provider coverage, managed resources can be graph nodes directly, and the platform team skips the XRD and Composition. The cost the lab's own README names is that the platform team then designs staged RGD updates, tenant isolation and recovery itself. The lab shows the wiring and the status direction. It does not show behavior at scale or under a real tenant mix. See [[decisions/choose-kro-crossplane-or-both-for-a-platform-abstraction-layer]] and [[comparisons/provider-fixed-versus-author-defined-condition-semantics-crossplane-versus-kro]].
