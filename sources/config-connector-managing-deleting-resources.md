---
title: "Source: Config Connector docs, Managing and deleting resources"
type: source
status: draft
created: 2026-12-10
updated: 2026-12-10
sources:
  - id: config-connector-managing-deleting-resources
    hash: 6f882062213d
    ingested: 2026-12-10
aliases: [config-connector-managing-deleting-resources]
tags: [config-connector, acquisition, adoption, deletion-policy, abandon, resourceid]
confidence: medium
---

> [!NOTE]
> Raw file: `raw/config-connector-managing-deleting-resources`, the Google Cloud documentation page at https://docs.cloud.google.com/config-connector/docs/how-to/managing-deleting-resources, fetched 2026-12-10.<br>
> The URL in the earlier todo, `concepts/resource-acquisition`, redirects and then returns 404. This page is the one that covers acquisition.<br>
> Earlier dossiers cited this page through a summarizing fetch. This is the first full read of the text.

## Citation

"Managing and deleting resources", Config Connector documentation, Google Cloud. https://docs.cloud.google.com/config-connector/docs/how-to/managing-deleting-resources

## Summary

The page explains what Config Connector does when a manifest is applied. If no resource with that name exists, it creates one. If one exists in the organization, project, or folder, it acquires the resource and starts managing it. The page walks through this with a BigQuery dataset: create an empty dataset with `bq`, apply a `BigQueryDataset` manifest of the same name (with different description and friendly name values), and `kubectl describe` shows status and ownership metadata. The page does not say what happens to the differing field values on acquisition.

Acquisition matches on the resource name, or on the resource ID when a resource has no name. By default, deleting the Kubernetes object deletes the Google Cloud resource, and the page demonstrates this with `kubectl delete` followed by `bq show` returning `Not Found`. To keep the resource, the annotation `cnrm.cloud.google.com/deletion-policy: abandon` has to be in the manifest before it is deleted.

Two restrictions follow. Resources whose IDs the service generates can be acquired only through the `resourceID` field, and the page lists 33 such kinds. `Folder` is the special case: with no `resourceID` it acquires the folder with the given `displayName` in the parent, or creates one if none is found. Three kinds do not support acquisition at all: `DataflowFlexTemplateJob`, `FirestoreIndex`, and `IAMServiceAccountKey`.

Findings from this source: [[findings/config-connector-acquires-by-name-or-id-only-service-generated-id-kinds-need-resourceid-and-three-kinds-cannot-be-acquired]].

## Key claims

- "If a resource with the same name already exists, Config Connector acquires that resource and starts managing it." — opening list
- "Config Connector checks for the name in either the [organization, project, or folder](https://docs.cloud.google.com/config-connector/docs/how-to/organizing-resources/overview.md.txt)." — opening list
- "Config Connector acquires, or takes control of, resources when the values in the manifest and the resource name match." — Acquiring a BigQuery dataset
- "If a resource does not have a name (for example, a Project ID), the ID of the resource is used." — Acquiring a BigQuery dataset
- "By default, after Config Connector acquires and manages a resource, deleting the object from your cluster will delete the resource." — Deleting the dataset
- "**Warning:** When deleting a Config Connector resource the associated Google Cloud resource is deleted by default. To keep the Google Cloud resource, add the following to the Config Connector resource YAML before deleting:" — Keeping resources after deletion
- "cnrm.cloud.google.com/deletion-policy: abandon" — Keeping resources after deletion, YAML example
- "You can only acquire Google Cloud resources which have a [service-generated resource ID](https://docs.cloud.google.com/config-connector/docs/how-to/managing-resources-with-resource-ids#types_of_resource_ids) by using the `resourceID` field." — Resources with a service-generated resource ID
- "However, if you leave `resourceID` unspecified, `Folder` acquires the folder with the given `displayName` in the given parent folder/organization. If none can be found, then a new folder is created." — Folder note
- "The following Config Connector resources do not have support for acquiring existing Google Cloud resources:" — Resources that cannot be acquired (`DataflowFlexTemplateJob`, `FirestoreIndex`, `IAMServiceAccountKey`)

## Open questions

- The page does not say whether acquisition overwrites existing field values with the manifest, or which fields. See [[findings/acquiring-an-existing-cloud-resource-can-strip-settings-the-custom-resource-definition-does-not-model]] for a reporter claim.
- The page does not mention finalizers, conflict prevention, or what happens when two objects name the same resource. See [[findings/config-connector-conflict-prevention-defaults-to-none-so-two-objects-can-manage-one-cloud-resource-unless-a-lease-policy-is-set]].
