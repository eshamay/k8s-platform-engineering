---
title: A recheck of the scale dossier's digest-derived figures against raw text matched every quoted number
type: finding
status: active
created: 2026-11-25
updated: 2026-11-26
sources:
  - id: research-gap-b1-recheck-flux-k8s
    hash: c78dc9a9635e
    ingested: 2026-11-26
  - id: research-scale-and-sharding
    hash: d082d1d36d7e
    ingested: 2026-11-25
  - id: research-gap-g3-scale-recheck
    hash: d9bd6911bff7
    ingested: 2026-11-26
aliases: ["The scale dossier relies on model digests for most numbers, so limits need rechecking"]
tags: [source-quality, scale, caveat]
---

# A recheck of the scale dossier's digest-derived figures against raw text matched every quoted number

## Observation

Eleven of the thirteen pages behind [[sources/research-scale-and-sharding]] were read through WebFetch, which returns a model-generated digest and not the raw page text. The API Priority and Fairness page and KEP-1040 were only partly read, with about 39,000 and 69,000 characters unread respectively. Only the client-go architecture document and the Crossplane provider-families blog were read in full.

## Which numbers are affected

The figures read through digests are the per-CRD memory in the Upbound post, the Gardener etcd, object, and node limits, the Argo CD processor sizes and the experimental label on its algorithms, the Crossplane CRD and pod estimates, and the SIG Scalability thresholds. The recheck described below compared them with raw text and found no numeric value to change. The dossier marked the KEP-1040 sentence about crowding out load as a paraphrase, and the KEP-1040 README supports quoting it verbatim.

## Status of pages built on the dossier

Pages built from this dossier stay at `draft` where they depend on a single digest, and the numbers are attributed to the source. [[concepts/scale-and-sharding]] is active because its structure is supported by several independent sources, not because every figure is verified. Figures that the recheck does not name remain digest-derived and are attributed to their source.

## Recheck result

A read of the raw pages in [[sources/research-gap-g3-scale-recheck]], using full-page scrapes and raw files from GitHub, compared the digest-derived figures with raw text and found no numeric value that needed correcting. Three wordings differ from the digest: the Upbound figure is "a little over 4MiB" of resident memory per CRD and not "several MiB", the Argo CD processor guidance is 50 and 25 for 1,000 applications against defaults of 20 and 10, and the Crossplane memory figures are design-doc targets. The APF page was read in full. The KEP-1040 README was fetched in full, and the sentence that the dossier had marked as a paraphrase is quotable verbatim. The digest caveat applies only to figures that the recheck does not name.

## KEP-1040 README read in full

The KEP-1040 README (3,337 lines) was read by section, covering the fair queuing equations, LIST width, test plan, graduation criteria, and production readiness answers, and `kep.yaml` was read. See [[findings/apf-fair-queuing-allocates-seats-equally-and-a-slow-reader-can-hold-hand-size-times-ten-seats]] and [[findings/the-kep-1040-readme-history-stops-at-v1-26-while-its-kep-yaml-records-stable-in-v1-29]]. The figures from the recheck (SIG Scalability, Gardener, Upbound, Argo CD, Crossplane) were not reread afterward and stand as recorded. [[sources/research-gap-b1-recheck-flux-k8s]]
