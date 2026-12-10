---
title: VSHN AppCat sells self-service databases, queues, and object storage through composition functions
type: example
status: active
created: 2026-11-25
updated: 2026-12-10
sources:
  - id: research-composition
    hash: f57d89652816
    ingested: 2026-11-25
  - id: vshn-composition-functions-in-production
    hash: fbd451e1c084
    ingested: 2026-12-10
aliases: [VSHN AppCat]
tags: [use-case, crossplane, composition-functions, service-catalog]
---

# VSHN AppCat sells self-service databases, queues, and object storage through composition functions

## Scenario

VSHN runs the VSHN Application Catalog (AppCat), a marketplace where DevOps engineers self-provision middleware such as databases, message queues, and object storage buckets in various cloud providers, with VSHN managing the products. The platform team owns the expansion logic, and customers see only the small API object they create. [[sources/vshn-composition-functions-in-production]]

The figures here are dated to the source. In a post of 13 December 2023, VSHN's CTO Tobias Brunner wrote that VSHN had been using Crossplane in production for "almost three years", so the tenure is as of December 2023 and says nothing about later years. The post calls Crossplane "a crucial component of one of our most popular products". The description of VSHN as Switzerland's leading DevOps, Kubernetes, OpenShift, and 24/7 cloud operations partner comes from the author bio, which is VSHN describing itself. The post body has no such statement. VSHN also wrote and open-sourced its own Crossplane providers for Exoscale, cloudscale.ch, and MinIO. [[sources/research-composition]]

## Why patch and transform was not enough

The post says patch and transform "proved limited very early" in AppCat, and that VSHN started using composition functions as soon as they became available: it has no conditionals, no loops, and no runtime lookups. The post lists four uses of functions: checking current deployment values and deciding before deploying a service, driving Helm chart deployments with values changed per customer and cloud provider, scripting environment-specific decisions with conditionals, and sharing backup and maintenance logic across products. [[sources/vshn-composition-functions-in-production]] The earlier research dossier reports the same pattern. [[sources/research-composition]]

## Lessons from the alpha

The post records several operational lessons. OpenShift's crun runtime initially could not run functions and was slow when it could, and the post says both were fixed in the beta. Resources missing from a function request were deleted, so a function must return the full desired state on every call, as described in [[findings/a-composition-function-that-omits-a-resource-from-its-desired-state-deletes-it]]. Mixing patch and transform with functions for the same objects "increases complexity dramatically" because it hides where a change originates, see [[findings/patch-and-transform-cannot-branch-loop-or-patch-between-composed-resources]]. [[sources/vshn-composition-functions-in-production]]

Functions can be written in any language because they run as OCI containers; the post's example is in Go. During the alpha VSHN built its own function runner: a gRPC server that executes functions and, for security reasons, must run as a sidecar to the Crossplane pod. At the beta it replaced its custom gRPC logic with the Go function SDK. For development it added a proxy that runs in kind and forwards to a gRPC server on the developer's machine, so function code can be debugged locally. The sidecar model belongs to the alpha era, see [[findings/crossplane-moved-composition-functions-from-an-xfn-sidecar-in-v1-11-to-package-manager-deployments-in-v1-14]]. VSHN reported migrating to the 1.14 beta without incident, and was converting its remaining patch and transform compositions to pure functions, noting that the Go SDK lacked typed objects at the time. [[sources/vshn-composition-functions-in-production]]

## Why it is the best catalogue example

The dossier calls this the clearest example of composition as a product catalogue, because one provider sells many service types across clouds from one declarative layer. It is a single self-reported case written by the vendor's own CTO, and neither the post nor the dossier gives scale numbers such as customer, composite, or function-call counts. A broader list of adopters is in [[examples/crossplane-adopters-build-self-service-platforms-and-service-catalogs-on-composite-resources]].

## Related

[[concepts/composition]], [[entities/crossplane]], [[examples/a-composition-function-pipeline-turns-observed-state-into-desired-state]], [[examples/imagine-learning-replaces-thousand-line-patch-and-transform-files-with-a-looping-composition-function]]
