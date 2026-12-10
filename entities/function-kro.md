---
title: function-kro
type: entity
status: active
created: 2026-11-25
updated: 2026-12-10
sources:
  - id: research-composite-resource
    hash: 8640896d06b9
    ingested: 2026-11-25
  - id: research-gap-o5-kro-ecosystem
    hash: 7905031da128
    ingested: 2026-11-26
  - id: function-kro-engine
    hash: 29c9755883e9
    ingested: 2026-12-10
aliases: [function-kro Crossplane function]
tags: [tool, crossplane, kro, composition-function]
---

# function-kro

## What it is

`function-kro` is a Crossplane composition function. It runs kro's graph compiler, CEL evaluator, and runtime inside a Crossplane pipeline step, so the `resources` and `status` blocks of a kro `ResourceGraphDefinition` can be used as the step's input without changes. Jared Watts of Upbound announced it on 2026-03-19. [[sources/research-composite-resource]] URL: https://blog.crossplane.io/function-kro-yaml-cel/. [[sources/function-kro-engine]] (`README.md`, Usage).

The function accepts two inputs. A `ResourceGraph` mirrors the RGD. A `Graph` mirrors kro's alpha Graph API and adds `def` nodes that compute a value once, nested `graph` nodes, and CEL in a resource's `apiVersion` or `kind`. [[sources/function-kro-engine]] (`README.md`, Graph input; `fn.go:266-283`).

## What it adds and what it implies

The compiler, runtime, CEL package, and RGD adapter come from the kro Go module. The executor is a copy kept in the function-kro repository at `kro/graphengine/executor/`, extended with a `Crossplane` type that collects rendered objects as desired composed resources, reads observed state from the request, and requests external references from Crossplane. [[sources/function-kro-engine]] (`fn.go:364-381`; `crossplane.go:1412-1416`).

Features that run inside the function:

- CEL expressions, type-checked against the XR's OpenAPI schema; the function context is readable as `schema.context`.
- The resource graph, with dependency order inferred from the expressions.
- `readyWhen`, with readiness gating on. A resource without `readyWhen` leaves readiness unset for another pipeline step to decide.
- `includeWhen` and `forEach` collections, listed as working examples in the README. Their evaluation code is in `simple.go`, which the wiki has not read. The `forEach` dimension and collection size limits are enforced in `fn.go`.
- External references, fetched by Crossplane through required resources.
- Status projection, as a patch to the XR's status. The function returns only the declared status paths.

Features that do not run, or run differently:

- A `patch` node can only target the XR's status.
- CEL in `apiVersion` or `kind` is accepted for the `Graph` input and rejected for `ResourceGraph`.
- Crossplane, not the function, applies, watches, and prunes composed resources.
- Namespace scope is inferred from the XR and templates, and the XR's status is not checked against the XRD.
- kro's built-in instance conditions are approximated from a single run, and `InstanceManaged` is omitted.

Details and locators are in [[findings/function-kro-replaces-kro-s-apply-step-with-an-executor-that-emits-crossplane-desired-state]]. Running inside Crossplane adds CompositionRevisions for pinning and rollback, more pipeline steps for policy or tagging, several Compositions behind one API, pause annotations, and `crossplane render` for local tests. `crossplane xrd generate --from simpleschema` produces an XRD from a kro-style schema. The announcement post says "One schema, many implementations." See [[examples/function-kro-runs-a-kro-resource-graph-as-a-crossplane-pipeline-step]], [[comparisons/crossplane-composition-functions-versus-kro-resource-graph-execution-models]], [[entities/crossplane]], and [[entities/kro]].

## Parity with kro

The README claims "full feature parity" with kro. The repository's `patches/UPSTREAM_DIFFERENCES.md` lists behavioral differences, and the code agrees with several of them, so the accurate description is the same engine with a different back end and a list of gaps. v0.4.0 (2026-11-26) runs kro v0.10.0's graph engine. OWNERS.md lists one maintainer, Jared Watts, and no independent production report has been found. See [[findings/function-kro-lists-documented-behavioral-differences-from-upstream-kro-so-its-full-parity-claim-reads-as-same-engine-with-gaps]] and [[examples/function-kro-v0-4-0-moved-onto-the-kro-v0-10-0-graph-engine-on-2026-11-26-with-one-listed-maintainer]]. [[sources/research-gap-o5-kro-ecosystem]]
