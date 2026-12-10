---
title: function-kro replaces kro's apply step with an executor that emits Crossplane desired state
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: function-kro-engine
    hash: 29c9755883e9
    ingested: 2026-12-10
aliases: [function-kro feature parity matrix, function-kro executor]
tags: [function-kro, kro, crossplane, parity, executor, composition-function]
---

# function-kro replaces kro's apply step with an executor that emits Crossplane desired state

## Observation

function-kro imports kro's compiler, runtime, CEL package, and RGD adapter as a Go module, and keeps its own copy of the executor package at `kro/graphengine/executor/`. Everything up to "render each node" is kro code. The step that differs is what happens to a rendered object. kro's executor server-side-applies it to the API server. function-kro's `Crossplane` type, wired into kro's `Simple` executor with `GateReadiness: true`, adds the object to the function response as a desired composed resource. [[sources/function-kro-engine]] (`fn.go:364-381`, `crossplane.go:1412-1416` and `1476-1491`).

What runs inside the function, by feature:

- **CEL expressions.** Run in kro's compiler and are type-checked against the XR's OpenAPI schema, which Crossplane sends in place of the RGD's SimpleSchema (`engine.go:1089-1118`). The function context is readable as `schema.context` (`fn.go:319-331`).
- **Resource graph and dependency order.** The executor walks the runtime in topological order, and the README says authors do not wire dependencies by hand (`executor.go:1337-1338`, `README.md`).
- **`readyWhen`.** Evaluated, with readiness gating on. A node with `readyWhen` is held not ready until Crossplane has created the resource (`crossplane.go:1686`). A node without `readyWhen` leaves readiness unset so another function, such as function-auto-ready, can decide (`crossplane.go:1856-1859`).
- **`includeWhen` and `forEach`.** The README lists both as working examples. Their evaluation is in `simple.go`, which this source did not include, so the code for them is not read here. The `forEach` dimension limit and collection size limit are enforced by `fn.go:333-340` and `fn.go:373`, and collection items get composed-resource names built from `metadata.name`, with duplicates rejected (`crossplane.go:1659-1670`).
- **External references.** Run through Crossplane's required-resources mechanism. The function writes a selector, Crossplane fetches the objects and calls the function again, and until the answer arrives the reference reads as not found and the node is not ready (`crossplane.go:1531-1549`). Label selectors with `matchExpressions` are filtered inside the function, because Crossplane matches exact label values only (`crossplane.go:1555-1603`).
- **Status projection.** The status block becomes a patch to the XR's status, merged and returned as the desired XR containing only the declared paths (`fn.go:453-465`, `crossplane.go:1765-1781`).

What does not run, or runs differently:

- A `patch` node can only target the XR's status. Any other target, or any field other than `status` and the name and namespace in metadata, is an error (`crossplane.go:1725-1751`).
- CEL in `apiVersion` or `kind` works for the `Graph` input and is rejected for `ResourceGraph` input, matching what kro allows for an RGD (`fn.go:383-388`).
- Pruning, ownership tracking, and watching are Crossplane's job. The `ApplyResult` kro uses to compute a prune set is discarded (`crossplane.go:1486-1490`).
- Namespace scope is inferred from the XR and templates instead of read from the API server (`engine.go:964-1015`), and status fields are not checked against the XRD (`engine.go:1155-1182`).
- `runtime.condition` sees three approximated built-in conditions and no `InstanceManaged` condition (`fn.go:817-837`).
- An existing resource that cannot be rendered makes the whole run fatal, because Crossplane would otherwise delete it as omitted (`fn.go:424-436`, `crossplane.go:1783-1788`).

## What is not known

`simple.go` was not read, so the code paths for `includeWhen` and `forEach` evaluation, and any further edits function-kro made to kro's `Simple` executor beyond the methods in `crossplane.go`, are unchecked. The repository's list of differences, which is the other half of this picture, is summarized in [[findings/function-kro-lists-documented-behavioral-differences-from-upstream-kro-so-its-full-parity-claim-reads-as-same-engine-with-gaps]].

## Why it matters

"Parity" here means the same compiler and graph semantics with a different back end. The differences all sit at the boundary where kro would have talked to the API server, and Crossplane takes over there. A platform author gets kro's authoring model and Crossplane's lifecycle controls, and loses kro's creation-time validation, kro-managed ownership, and live scope lookup. See [[entities/function-kro]], [[entities/kro]], [[entities/crossplane]], and [[comparisons/crossplane-composition-functions-versus-kro-resource-graph-execution-models]].
