---
title: "function-kro: README, RunFunction (fn.go), engine.go, graph engine executors"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: function-kro-engine
    hash: 29c9755883e9
    ingested: 2026-12-10
aliases: []
tags: [function-kro, kro, crossplane, composition-function, source-code, parity]
---

# function-kro: README, RunFunction (fn.go), engine.go, graph engine executors

> [!NOTE]
> **Raw file:** `raw/function-kro-engine.md` (sha256 prefix 29c9755883e9)<br>
> **Kind:** Repository files from https://github.com/crossplane-contrib/function-kro at commit e31601535601dafbb06e9ce530012b4e78ab2176, fetched 2026-12-10: `README.md`, `fn.go`, `engine.go`, `kro/graphengine/executor/executor.go`, `kro/graphengine/executor/crossplane.go`<br>
> **Left out:** `kro/graphengine/executor/simple.go` (103 KB) was cut for size. Anything that lives in `simple.go`, including the `includeWhen` and `forEach` evaluation itself, is therefore read only from the README and from the code that calls into it.<br>
> **Locators:** `fn.go:N`, `engine.go:N` and `crossplane.go:N` are line numbers in the files as they appear in the raw file's sections.

## Summary

function-kro is a Crossplane composition function. `fn.go` implements `RunFunction`: it reads the input (a `ResourceGraph` or a `Graph`), wraps it as a kro `ResourceGraphDefinition`, builds kro's compiler and runtime from the Go module `github.com/kubernetes-sigs/kro/pkg/...`, and runs a kro executor over the graph. The executor is the part function-kro carries in its own tree, at `kro/graphengine/executor/`. Where kro's executor applies each rendered object to the API server, function-kro's `Crossplane` type collects the rendered objects as Crossplane desired composed resources, reads observed state from the request, and asks Crossplane to fetch external references.

The code shows that CEL type-checking, dependency ordering, `readyWhen`, collections, external references, and status projection all run inside the function. It also shows the things that cannot run there: patching anything except the XR's status, asking the API server for scope, pruning, ownership tracking, and kro's own instance finalizers and labels. Crossplane does those jobs instead.

## Key claims

- The README states that it uses kro's engine rather than a reimplementation: "There is no need to install KRO itself" (`README.md`, Overview).
- The README says the input blocks carry over: "blocks are identical to what you'd write in a standalone KRO" (`README.md`, Usage).
- A second input kind, `Graph`, exposes node kinds an RGD lacks: "use the node kinds an RGD doesn't have: `def` nodes that compute a value once," (`README.md`, Graph input).
- A function can only write the XR's status: "A function can only set its XR's status, so a `patch` node must target the" XR's status (`README.md`, Graph input).
- Dependency ordering is inferred from CEL: "You don't need to manually order your resources or wire up dependencies." (`README.md`, CEL Expressions). The executor interface documents the walk as topological: `Apply` "walks the runtime in topological order" (`executor.go:1337-1338`).
- The README's example table lists `includeWhen` and `forEach` as supported: "| [conditionals](example/conditionals/) | Conditional resource creation with `includeWhen` |" and "| [collections](example/collections/) | Dynamic resource expansion with `forEach` |" (`README.md`, Examples). The evaluation code is in the omitted `simple.go`.
- `forEach` limits are enforced in the function because RGD validation does not run: "// KRO limits how many dimensions a forEach can have when it validates an" RGD, which function-kro does not run, so `fn.go:333-340` checks `MaxCollectionDimensionSize` itself, and `fn.go:373` passes `runtime.WithMaxCollectionSize`.
- Collection items are named from `metadata.name`, and two items with one name are an error (`crossplane.go:1659-1670`); items carry the `kro.run/collection-index` label (`crossplane.go:1631-1637`, `fn.go:772`).
- Readiness gating is on, as in kro's instance controller: `GateReadiness: true,` (`crossplane.go:1481`). A node with `readyWhen` is not ready until Crossplane has created it: `if len(n.Spec().ReadyWhen) > 0 && !observed {` (`crossplane.go:1686`).
- Readiness is written only for nodes that declare `readyWhen`: "// markReady records readiness on desired composed resources. With no readyWhen" the function leaves readiness unspecified so later pipeline functions such as function-auto-ready can decide (`crossplane.go:1856-1859`).
- External references are fetched by Crossplane, not read by the function: `Get` and `List` set a `ResourceSelector` in `ExternalRefSelectors` and answer from `Required` (`crossplane.go:1531-1603`), and `fn.go:416-422` copies those selectors into the response requirements.
- Selector expressions are filtered inside the function because of a Crossplane limit: "Crossplane's required resources can only match exact label values, not" `matchExpressions` (`crossplane.go:1555`, citing crossplane/crossplane issue 6744).
- CEL is type-checked against the XR's OpenAPI schema rather than the RGD's SimpleSchema (`engine.go:1089-1118`), and the XR's `status` is dropped from the `schema` variable (`engine.go:1130`). The function context is exposed as `schema.context` (`fn.go:319-331`).
- The ResourceGraph's status fields are not checked against the XRD: "Standalone KRO generates the status schema from those same fields," while an XRD's status schema is written by hand, so `schemalessStatusResolver` makes status an open object (`engine.go:1155-1182`).
- Namespace scope is guessed, not asked: "// Because we just infer the scope from the templates, and we don't know if the" author has made a real mistake, so kro cannot run a real scope check; the comment calls this a trade-off accepted for functions not having API server access (`engine.go:975-978`).
- CEL in `apiVersion` or `kind` is allowed only for the `Graph` input: "// KRO doesn't allow CEL in an RGD's apiVersion or kind, only in a Graph's," so a `ResourceGraph` that uses it is rejected (`fn.go:383-388`).
- Patches are limited to the XR's status: "capturePatch takes the place of applyPatch." and rejects any patch whose target is not the XR or that sets fields other than `status` (`crossplane.go:1725-1751`).
- Ownership, watching, and pruning belong to Crossplane: "Crossplane applies, watches and garbage collects composed resources itself." (`crossplane.go:1416`). The `ApplyResult` that kro uses for pruning is discarded (`crossplane.go:1486-1490`).
- A resource that exists but cannot be rendered fails the run, because Crossplane deletes whatever the function omits: "// A resource that can't be rendered would be left out of desired state and" deleted (`fn.go:424-436`; `crossplane.go:1783-1788`, `preserve`).
- Built-in conditions are approximated: "// runtime.condition(schema, ...) reads KRO's built-in instance conditions," which a function does not compute. `GraphResolved` is always True, `ResourcesReady` and `Ready` follow whether every resource is ready, and `InstanceManaged` is left out (`fn.go:817-837`). Crossplane-reserved condition types raise a warning and are skipped (`fn.go:840-844`).
- Schemas come from Crossplane one of two ways: "If Crossplane supports required_schemas (v2.2+), use those exclusively." Otherwise the function asks for CustomResourceDefinitions through required resources (`fn.go:559-586`, `fn.go:588-595`).
- Observed state arrives over gRPC with every number as float64, so the function re-decodes objects with the API server's JSON decoder before kro sees them (`fn.go:510-537`).
- The executor package in the function-kro tree carries kro's license header and kro's field manager name, `FieldManager = "kro.run/applyset"` (`executor.go:1185-1219`), and extends kro's `Simple` executor with Crossplane methods (`emitTemplate`, `capturePatch`, `preserve`, defined on `*Simple` in `crossplane.go`).

## Pages this source touches

- [[entities/function-kro]]
- [[findings/function-kro-lists-documented-behavioral-differences-from-upstream-kro-so-its-full-parity-claim-reads-as-same-engine-with-gaps]]
- [[findings/function-kro-replaces-kro-s-apply-step-with-an-executor-that-emits-crossplane-desired-state]]
