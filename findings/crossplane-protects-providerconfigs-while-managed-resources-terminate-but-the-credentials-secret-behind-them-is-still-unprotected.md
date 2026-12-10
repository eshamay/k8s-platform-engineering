---
title: "Crossplane protects ProviderConfigs while managed resources terminate but the credentials Secret behind them is still unprotected"
type: finding
status: active
created: 2026-11-26
updated: 2026-12-10
sources:
  - id: research-gap-m1-finalizers
    hash: 014549e333b6
    ingested: 2026-11-26
  - id: crossplane-runtime-issue-1150
    hash: 7b3ad0642913
    ingested: 2026-12-10
aliases: []
tags: [crossplane, finalizers, credentials, providerconfig, namespace-deletion]
---

# Crossplane protects ProviderConfigs while managed resources terminate but the credentials Secret behind them is still unprotected

## Observation

On 2026-09-08, three related items landed. crossplane-runtime pull request 1113, "Protect ProviderConfigs while managed resources terminate", merged. Crossplane pull request 7594, a one-pager on ProviderConfig deletion protection under foreground deletion, merged. Issue 4661, "ProviderConfigUsage does not work when deletion policy is set to Foreground", was closed. [[sources/research-gap-m1-finalizers]]

The `Secret` that holds the credentials is not covered. Issue 7801, opened on 2026-09-02, says the Secret has no finalizer and that pull request 7594 treats Secret protection as out of scope. When a namespace is deleted, its objects go in arbitrary order, so the Secret can vanish while managed resources still need it to call the cloud API. Those resources then cannot authenticate and stay Terminating. [[sources/research-gap-m1-finalizers]]

## Status on 2026-11-26

Issue 7801 is open, labeled `enhancement`, with two comments and no maintainer reply or linked fix pull request. Its body lists three directions, "none of them decided": a Usage-style or generic dependency-protection controller, provider-side credential caching, and ordered namespace teardown. The Secret-protection question is therefore unresolved, and the wiki cannot say that a fix shipped. See [[examples/crossplane-issue-7801-asks-how-to-protect-provider-credentials-during-namespace-deletion-and-is-open-with-no-maintainer-reply]] and [[decisions/protect-shared-credentials-with-finalizers-caching-or-ordered-teardown]]. [[sources/research-gap-m1-finalizers]]

## What pull request 1113 leaves open

Pull request 1113 does not fully remove the namespace-deletion hang reported in crossplane-runtime issue 1150. With the finalizer, the namespace controller's sweep only gives a `ProviderConfigUsage` a deletion timestamp, so a managed resource's usage tracking takes its update leg, which a terminating namespace allows. A commenter on the issue says the create leg is still refused when the usage object never existed before the namespace began terminating, and that the tracker's error handling is unchanged, so the managed reconciler still returns before deleting. That claim is untested here, and the issue is open with no maintainer reply. A read-only lookup shows 1113 merged on 2026-09-08 and is contained in the `v2.5.0` runtime tag, but not in `v2.4.4`. See [[examples/crossplane-runtime-issue-1150-reports-a-rejected-providerconfigusage-create-in-a-terminating-namespace-blocking-managed-resource-deletion-for-hours]]. [[sources/crossplane-runtime-issue-1150]]

## Related

[[findings/a-credentials-secret-without-a-finalizer-can-vanish-before-managed-resources-finish-cleanup]], [[entities/crossplane]], [[concepts/finalizers]]
