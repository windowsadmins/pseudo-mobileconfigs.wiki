# Assignments

A profile in Intune does nothing until it is assigned to a group. The samples do not
carry their assignments inline — with one exception — because assignment is a
fleet-shaped concern, not a profile-shaped one. Instead the assignment stage derives
the desired state from a **manifest tree** and reconciles Intune against it.

If you have run Munki, the manifest model here is deliberately the same idea:
manifests include other manifests, and a device inherits everything its manifest
chain lists.

## The two inputs

| Input | Location | Ships in this repo? |
|---|---|---|
| Profile YAML | `profiles/**/*.yaml` (or `Assigned/`, `Shared/`, `System/`, `Apps/`) | yes |
| Manifest tree | `deployment/manifests/**/*.yaml` | no |
| Device inventory | `deployment/enroll/computers.csv` | no |

The manifest tree and inventory CSV are yours to build; the samples repo is a profile
library. What follows is the contract the assignment stage expects of them.

## Manifest schema

A manifest is a YAML file naming profiles and apps, and optionally including other
manifests.

```yaml
included_manifests:
  - Assigned/Core
  - Shared/Labs/Common

managed_profiles:
  - SharedChromePrefs
  - EnableRemoteDesktop

managed_apps:
  - Company Portal

managed_uninstalls:
  - SharedWindowsUpdateRing

conditional_items:
  - condition: "some_condition_expression"
    managed_uninstalls:
      - DisableBluetooth
```

| Key | Type | Meaning |
|---|---|---|
| `included_manifests` | list of manifest keys | Paths relative to the manifest root, without `.yaml`. Resolved recursively. |
| `managed_profiles` | list of strings | Profile **`displayName`** values to assign. |
| `managed_apps` | list of strings | App names, resolved through the pipeline's WinGet mapping table. |
| `managed_uninstalls` | list of strings | Names this manifest's devices must *not* receive. Becomes an Intune exclusion. |
| `conditional_items` | list of blocks | Each carries a `condition` plus the same keys. Only walked for `managed_uninstalls`. |

`managed_profiles` entries are matched against Intune object display names, so they
must equal the profile YAML's `displayName` exactly. Include cycles are detected and
logged as `Cyclic include`, then broken.

## Group naming

The stage derives an Entra group name from each manifest's path, not from anything in
the manifest body.

```text
deployment/manifests/Assigned/Marketing/Floor2.yaml  ->  Devices-Assigned-Marketing-Floor2
```

The rules, exactly as implemented:

- Prefix every name with `Devices-` and join the path segments with `-`.
- At the top level, keep only `Assigned.yaml` and `Shared.yaml`. Every other
  top-level manifest maps to no group and is skipped entirely — its contents only
  reach a device by being included from an `Assigned` or `Shared` manifest.
- Under `Assigned` or `Shared`, a path five segments deep or more is truncated to
  four. The fifth segment is treated as an allocation or per-device leaf, not a
  group.

Because the names mirror the tree, a group is a hyphen-descendant of its ancestors —
`Devices-Assigned-Marketing-Floor2` sits under `Devices-Assigned-Marketing`. The
exclusion logic below relies on that.

Group resolution is by display name: `GET /groups?$filter=displayName eq '<name>'`,
first result, cached per run. A group that does not exist logs
`Group '<name>' not found; skipping` — the assignment is quietly dropped, not failed.

## Include and exclude

Intune assignment targets come in two flavours and the stage emits both:

| Target | Graph `@odata.type` | Source |
|---|---|---|
| Include | `#microsoft.graph.groupAssignmentTarget` | A manifest's resolved `managed_profiles` |
| Exclude | `#microsoft.graph.exclusionGroupAssignmentTarget` | The profile's `assignmentExcludeGroups`, plus `managed_uninstalls` when enabled |

Exclusions win in Intune. A device in both an included and an excluded group does not
get the profile.

Assignments are written with the `/assign` action, which **replaces the entire
assignment list**:

```text
POST /deviceManagement/deviceConfigurations/{id}/assign
POST /deviceManagement/configurationPolicies/{id}/assign
POST /deviceAppManagement/mobileApps/{id}/assign
POST /deviceManagement/windowsFeatureUpdateProfiles/{id}/assign
POST /deviceManagement/windowsQualityUpdatePolicies/{id}/assign
```

Body shape for a profile:

```json
{
  "assignments": [
    { "target": { "@odata.type": "#microsoft.graph.groupAssignmentTarget", "groupId": "<guid>" } },
    { "target": { "@odata.type": "#microsoft.graph.exclusionGroupAssignmentTarget", "groupId": "<guid>" } }
  ]
}
```

App assignments additionally carry `"@odata.type": "#microsoft.graph.mobileAppAssignment"`
on each entry.

Before writing, the stage reads the current assignments and compares include and
exclude sets. Identical means no call and a log line saying
`assignments unchanged, skipping`. Graph rejects a group that is both included and
excluded, so the stage subtracts the exclude set from the include set first.

## Per-profile assignment schema

One key on a profile participates in assignment: `assignmentExcludeGroups`, a list of
Entra group display names.

```yaml
displayName: "SharedWindowsUpdateRing"
identifier: "com.example.winadmins.SharedWindowsUpdateRing"
description: "Update ring for shared devices."
version: 2026.05.15

assignmentExcludeGroups:
  - "Devices-Shared-Provisioning-Servers"
  - "Devices-Assigned-Marketing-Floor2"

windowsUpdate:
  type: updateRing
  automaticUpdateMode: autoInstallAndRebootAtScheduledTime
```

Use it when manifest inheritance would assign a profile somewhere it must not go and
you want the carve-out recorded next to the profile rather than in the tree. The
canonical case is two conflicting update rings: a subtree that inherits the shared
ring but should take the assigned ring instead, since two update rings on one device
is an Intune conflict.

There is no corresponding `assignmentIncludeGroups`. Inclusions come only from
manifests.

## managed_uninstalls as exclusions

`managed_uninstalls` in a manifest means "devices under this manifest must not have
this". The stage maps that to an exclusion, but only when the exclusion would
actually do something:

1. The name must be a profile that manifests assign somewhere. Otherwise it is not
   ours and is ignored.
2. This manifest's group must be a strict hyphen-descendant of a group the profile is
   actually assigned to. If the device would not have inherited the profile anyway,
   an exclusion is inert and is skipped.
3. The entry must be unconditional. A `managed_uninstalls` reached through a
   `conditional_items` block would need an Intune assignment filter, which is not
   supported here, so it is logged as
   `SKIPPED conditional exclusion` and dropped.

Everything surviving those checks is logged, and written **only** when the pipeline
is run with `applyManagedExclusions=true`. The default run logs the plan and writes
nothing:

```text
managed_uninstalls -> profile exclusions [DRY-RUN (log only; rerun with applyManagedExclusions=true to apply)]: 3 exclusion(s) across 2 profile(s).
  EXCLUDE Devices-Shared-Labs-Floor3 from profile 'SharedChromePrefs'
```

Managed exclusions are applied only in the device-configuration loop. Settings
Catalog and app exclusions are plan-logged and not written.

## Clearing and protection

| Object type | Not referenced by any manifest | Notes |
|---|---|---|
| Device configuration | assignments cleared | Named legacy profiles are skipped explicitly |
| Settings Catalog policy | assignments cleared | Policies whose name starts with a prefix owned by another pipeline are skipped, so this reconciler never clears them |
| WinGet app | assignments cleared | |
| Feature update profile | left alone | Deliberate: a stranger profile is a human's to delete |
| Hotpatch policy | left alone | Same rule |

Skip lists are literal name checks in the stage script. If you have policies managed
elsewhere — another pipeline, or by hand — add their names or a name prefix there
before the first run, or their assignments will be cleared.

At the end of the run the stage reports what it could not do:

```text
Profile 'ExampleProfile' referenced in manifests but not pushed to Intune.
App 'Example App' referenced in manifests but not available in Intune.
Assignment summary: 12 updated, 40 unchanged, 2 cleared
```

A profile in that first warning is usually a `displayName` mismatch between the YAML
and the manifest, or a push stage that skipped the file as invalid YAML.

## Group membership

Assignments target groups; something has to put devices in them. The
`syncGroupMembership` stage does that from a device inventory CSV whose rows carry
`serial`, `usage`, `catalog`, `area` and `location` columns. It builds
`Devices-{usage}-{catalog}-{area}-{location}`, dropping empty trailing segments,
creates the group if it does not exist, and reconciles membership.

Resolving a serial to an Entra object is a two-step lookup, because the device object
you must add to a group is the Entra device, not the Intune managed device:

```text
GET /beta/deviceManagement/managedDevices?$filter=startsWith(serialNumber,'<serial>')
GET /v1.0/devices?$filter=deviceId eq '<azureADDeviceId>'
```

The stage filters the first result set for an exact case-insensitive serial match,
sorts by `enrolledDateTime` descending, and prefers a record whose `managementState`
is neither `retired` nor `deleted` — a device that has been wiped and re-enrolled has
more than one managed-device record, and picking the stale one puts an object that no
longer receives policy into the group.

Membership writes are `$ref` operations:

```text
POST   /v1.0/groups/{groupId}/members/$ref
DELETE /v1.0/groups/{groupId}/members/{objectId}/$ref
```

An add that returns 400 containing "already exist" is treated as success.

Static group membership is the approach here. Dynamic membership rules would be an
alternative and would remove the need for this stage entirely, at the cost of encoding
your device taxonomy in rule syntax instead of in a git-tracked tree.
