---
title: Config Connector acquires by name or ID, service-generated-ID kinds need resourceID, and three kinds cannot be acquired
type: finding
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: config-connector-managing-deleting-resources
    hash: 6f882062213d
    ingested: 2026-12-10
aliases: []
tags: [config-connector, acquisition, resourceid, adoption]
confidence: medium
---

# Config Connector acquires by name or ID, service-generated-ID kinds need resourceID, and three kinds cannot be acquired

## Observation

Acquisition in Config Connector has no separate import step. Applying a manifest whose name matches an existing resource in the organization, project, or folder takes that resource over. That works only where the cloud API lets the caller choose the identity. The documentation lists three groups of behavior. [[sources/config-connector-managing-deleting-resources]]

Most kinds are acquired by name, or by resource ID when the resource has no name. Thirty-three kinds correspond to Google Cloud resources whose IDs the service generates, such as `MonitoringAlertPolicy`, `ComputeFirewallPolicy`, `TagsTagKey`, and `SecretManagerSecretVersion`. A name cannot identify these, so they can be acquired only by setting `resourceID` to the existing ID. `Folder` is mixed: with `resourceID` it acquires that folder, and without it it acquires the folder with the same `displayName` under the parent, or creates one. Three kinds, `DataflowFlexTemplateJob`, `FirestoreIndex`, and `IAMServiceAccountKey`, cannot be acquired.

## Consequences

For a service-generated-ID kind with no `resourceID`, a manifest cannot find an existing resource, so, by inference from the page, applying it would create a new one. That is the duplicate-creation path described in [[findings/adopt-or-create-can-take-over-a-look-alike-resource]] and the 409 case in [[findings/acquiring-an-existing-cloud-resource-can-strip-settings-the-custom-resource-definition-does-not-model]]. The `Folder` display-name match is a name-based takeover for a kind that otherwise uses generated IDs, so a look-alike folder can be adopted.

## Related

[[entities/config-connector]], [[examples/config-connector-acquires-an-existing-google-cloud-resource-by-name]], [[comparisons/ambiguous-create-and-adoption-strategies-across-crossplane-sap-ack-and-config-connector]], [[decisions/adopt-or-create-or-require-explicit-import]]
