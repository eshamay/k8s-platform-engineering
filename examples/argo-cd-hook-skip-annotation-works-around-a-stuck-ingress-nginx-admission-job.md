---
title: The Argo CD hook Skip annotation works around a stuck ingress-nginx admission Job
type: example
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: argo-cd-sync-phases-waves-and-hooks
    hash: 543bc858d66b
    ingested: 2026-12-10
aliases: []
tags: [argo-cd, hooks, skip, helm, ingress-nginx, workaround]
confidence: medium
---

# The Argo CD hook Skip annotation works around a stuck ingress-nginx admission Job

## Scenario

The Argo CD user guide describes upgrading the ingress-nginx controller, managed through Helm, with Argo CD 2.x. The sync sometimes does not finish. The operation shows phase `Running` and the message "waiting for completion of hook batch/Job/ingress-nginx-admission-create". The Job `ingress-nginx-admission-create` is a `PreSync` hook, its status is `Running`, and its message is "Pending deletion". [[sources/argo-cd-sync-phases-waves-and-hooks]]

## The workaround

The guide's fix is a Helm values override that adds `argocd.argoproj.io/hook: Skip` to the admission webhook annotations of the chart, which "results in a successful sync". Helm hook annotations in the chart become Argo CD hooks, and the `Skip` value tells Argo CD not to apply the manifest at all. So the admission-create Job, which the chart runs as a Helm hook, is never created by Argo CD.

## What it shows

Argo CD maps the hooks of a Helm chart onto its own phases, and a chart hook that is deleted by its own policy at the moment Argo CD waits on it can leave the sync waiting. The guide gives no root cause and does not say whether the Job that is skipped had work Argo CD needed, so confidence is medium: the workaround is documented, and the reason it works is inferred from the annotation's meaning. The guide also notes that delete-policy evaluation for Helm-mapped hooks follows Argo CD sync phases and not Helm's per-hook-event lifecycle. See [[entities/argo-cd]] and [[findings/an-argo-cd-hook-job-with-ttlsecondsafterfinished-can-vanish-before-argo-cd-reads-its-result]] for the related risk of a hook vanishing before Argo CD reads it.
