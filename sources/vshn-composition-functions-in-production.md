---
title: "Crossplane blog: Composition Functions in Production (VSHN, December 2023)"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: vshn-composition-functions-in-production
    hash: fbd451e1c084
    ingested: 2026-12-10
aliases: []
tags: [crossplane, composition-functions, vshn, appcat, adopters, service-catalog]
---

# Crossplane blog: Composition Functions in Production (VSHN, December 2023)

> [!NOTE]
> **Raw file:** `raw/vshn-composition-functions-in-production` (staged on 2026-12-10 from https://blog.crossplane.io/composition-functions-in-production/)<br>
> **Author and date:** Tobias Brunner, VSHN, 13 December 2023. The author bio gives the author's roles at VSHN.<br>
> **Republication:** VSHN republished the post on vshn.ch on 9 January 2024. The wiki does not ingest that copy separately.<br>
> **Caveat:** A first-party account hosted on the Crossplane project blog, written when composition functions were beta in Crossplane 1.14. It reports one provider's experience, and the figures are self-reported and dated to the post.

## Summary

Brunner describes how VSHN, a Swiss managed DevOps and Kubernetes provider, uses Crossplane composition functions in its Application Catalog (AppCat). The post dates the figures it gives: as of December 2023 VSHN had run Crossplane in production for almost three years. The Swiss description appears only in the author bio, not in the post body.

The post explains why patch and transform ran out of room (no conditions, no loops, no runtime lookups), says VSHN adopted functions as soon as they existed, and lists what functions allowed: checking current values before deploying, driving Helm chart deployments, conditionals, and shared backup and maintenance logic. It then records alpha lessons (OpenShift and crun, slow execution, resources omitted from a request being deleted), VSHN's own gRPC function runner running as a sidecar to the Crossplane pod, and a migration to the 1.14 beta. VSHN was migrating its remaining patch and transform compositions to pure functions with the Go function SDK, and warns that managing the same objects with both approaches raises complexity sharply. The post gives no customer counts, composite counts or performance figures.

## Key claims

- Production tenure, dated by the post: "we've been using it in production for almost three years now." The sentence opens with Crossplane having recently celebrated its fifth birthday, and the "we" is VSHN. Locator: first paragraph, post dated 13 Dec 2023.
- Role of Crossplane at VSHN: "it has become a crucial component of one of our most popular products." Locator: first paragraph.
- Open-sourced providers: VSHN built its own providers for Exoscale, cloudscale.ch and MinIO. Locator: first paragraph.
- What AppCat is: "The AppCat is an application marketplace allowing DevOps engineers to", in the post's words, self-provision "different kinds of middleware products, such as databases, message queues, or object storage buckets, in various cloud providers." Locator: "Practical Example: VSHN AppCat".
- Managed by the vendor: "These products are managed by VSHN, which frees application developers from a non-negligible burden of maintenance and oversight." Locator: "Practical Example: VSHN AppCat".
- Swiss attribution, from the author bio only: "Tobias Brunner is CTO, Product Manager and Partner at VSHN (pronounced ˈvɪʒn like "vision"), Switzerland's leading DevOps, Kubernetes, OpenShift and 24/7 cloud operations partner." Locator: author bio at the end of the post.
- Patch and transform limits: "Compositions don't support conditions, meaning that the transformations they provide are applied on an "all or nothing" basis." Locator: "Crossplane Compositions".
- No loops: "They also don't support loops, which means that you cannot apply transformations iteratively." Locator: "Crossplane Compositions".
- Function status at writing: "Note that as of writing, Composition Functions are in Beta in 1.14." Locator: "Crossplane Compositions".
- Language and packaging: "DevOps engineers can create Composition Functions using any programming language; this is because they run as standard OCI containers, following a specific set of interface requirements." Locator: "Composition Functions".
- Pipeline order: "They run in order, as specified in the "pipeline" array of the Composition object, from top to bottom." Locator: "Composition Functions", list.
- Pipeline data flow: "The output of the previous Composition Function is used as input for the following one." Locator: "Composition Functions", list.
- Patch and transform can be a pipeline step: the post names the function-patch-and-transform function as the way to reuse earlier compositions, and says that since alpha, patch and transform "can now run at any step of the pipeline". Locator: "Composition Functions", list.
- Full desired state each call: "Developers must pass the full desired state of their resources at every invocation." Locator: "Composition Functions", list.
- Why VSHN used functions early: "Standard Crossplane "PnT" Compositions proved limited very early in the development of VSHN AppCat, so we started using Composition Functions as soon as they became available." Locator: "Practical Example: VSHN AppCat".
- Function uses: functions verify current deployment values and take decisions before deploying services, drive Helm chart deployments and alter values per customer and cloud provider, use conditionals for environmental decisions, and generalize backup handling and automated maintenance. Locator: "Practical Example: VSHN AppCat", list.
- OpenShift in alpha: "Running Composition Functions in Red Hat OpenShift used to be impossible in Alpha because OpenShift uses crun, but this issue has now been solved in the Beta release." Locator: "Learnings of the Alpha Version".
- Deletion lesson: "We learned the hard way that missing resources on function requests were actually deleted!" Locator: "Learnings of the Alpha Version".
- Custom runner: "Our experience with Composition Functions led us to build our own function runner." Locator: "Learnings of the Alpha Version".
- Runner placement: "Functions run directly on the gRPC server, which, for security reasons, must run as a sidecar to the Crossplane pod." Locator: "Learnings of the Alpha Version".
- Runner moved to the SDK: "As of the composition function beta, we replaced the custom GRPC logic with the go-sdk." Locator: "Learnings of the Alpha Version".
- Local debugging design: VSHN created a proxy that runs in kind and redirects to a gRPC server running locally, so that function code can be debugged and changes tested more efficiently. Locator: "Learnings of the Alpha Version".
- Beta migration: "We recently finished migrating our infrastructure to the most recent Beta version of Composition Functions, released in Crossplane 1.14, and we have been able to do that without incidents." Locator: "Moving to Beta".
- Ongoing move off patch and transform: "We are also migrating all of our standard "PnT" Crossplane Compositions to pure Composition Functions as we speak". Locator: "Moving to Beta".
- SDK gap: the post says typed objects were missing from the Go function SDK, linking function-sdk-go issue 93. Locator: "Moving to Beta".
- Mixed approaches cost clarity: "Managing the same objects with the "PnT" and Composition Functions increases complexity dramatically." Locator: "Moving to Beta".

## Related

[[examples/vshn-appcat-sells-self-service-databases-queues-and-object-storage-through-composition-functions]], [[findings/a-composition-function-that-omits-a-resource-from-its-desired-state-deletes-it]], [[findings/crossplane-moved-composition-functions-from-an-xfn-sidecar-in-v1-11-to-package-manager-deployments-in-v1-14]], [[findings/patch-and-transform-cannot-branch-loop-or-patch-between-composed-resources]], [[concepts/composition]], [[entities/crossplane]]
