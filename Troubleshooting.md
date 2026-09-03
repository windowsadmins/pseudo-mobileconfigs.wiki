# Troubleshooting

Symptom first. Most failures here are quiet: the pipeline is green, the console says
Succeeded, and nothing happened.

## Opaque Intune error codes

Intune surfaces the device-side CSP result as a hex code with no explanation. The
codes you will actually see:

| Code | Decimal | What it usually means |
|---|---|---|
| `0x87D1FDE8` | -2016281112 | Remediation failed. The generic "the CSP rejected this" code. Most often a node that does not exist on this edition or build, a wrong scope, or a value the node will not accept. |
| `0x87D101F4` | -2016345612 | The CSP node is not supported on this device. |
| `0x86000011` | | The node was not found. Commonly a path that stops one segment short of the leaf that accepts a value. |
| `0x87D1FDE9` | | Value out of range or of the wrong type for the node. |
| `0x82B00006` | | Sync in progress; the setting has not been evaluated yet. Transient. |
| `0x80070005` | | Access denied writing the target. The key is owned by something else, or the CSP has no permission to it. |
| `0x8018000A` | | The device is already enrolled with another MDM authority. |

Working a `0x87D1FDE8`, in order:

1. **Check the scope.** `./Device/` versus `./User/`. This is the first thing to
   re-read, every time, because it is by far the most common cause.
2. **Check the edition and build.** The CSP reference lists applicability per policy.
   Enterprise-only policies fail on Pro with exactly this code.
3. **Check the leaf.** Certificate paths must terminate at `/EncodedCertificate`; a
   path missing its final segment gets `0x86000011` and silently drops the entry.
4. **Check the value type.** A `dataType` typo falls back to String silently in the
   pipeline; the device is where you find out.
5. **Read `MDMDiagReport.html`** from `mdmdiagnosticstool.exe`. It names the failing
   node, which the console will not.

A false positive worth knowing about: certificate profiles pushed through
`RootCATrustedCertificates` can report `0x87D1FDE8` in the console while the
certificate is present and trusted on the device. Verify in the device's certificate
store before chasing it. Trust the device, not the console.

## The profile applies to nothing

Symptom: the profile exists in Intune, the pipeline is green, zero devices report it.

Walk it from the outside in.

**Is it assigned at all?**

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/v1.0/deviceManagement/deviceConfigurations/<id>/assignments"
```

An empty `value` means the assignment stage never assigned it. Causes, in order of
frequency:

| Cause | How to spot it |
|---|---|
| The manifest names a profile whose `displayName` does not match the YAML | The run logs `Profile '<name>' referenced in manifests but not pushed to Intune.` |
| The target group does not exist | The run logs `Group '<name>' not found; skipping.` The assignment is dropped, not failed. |
| The manifest is top-level and not `Assigned.yaml` or `Shared.yaml` | It maps to no group name at all and is skipped silently. |
| No manifest references the profile | The stage *clears* its assignments; a previously working profile goes to zero. |

**Is the group empty?** Assignments to an empty group are valid and do nothing.

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/v1.0/groups/<groupId>/members?\$select=id&\$top=5"
```

**Is the right device object in the group?** A wiped and re-enrolled device has more
than one managed-device record, and the stale one's Entra object receives nothing.
Resolve the serial yourself and compare:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/beta/deviceManagement/managedDevices?\$filter=startsWith(serialNumber,'<serial>')&\$select=id,azureADDeviceId,enrolledDateTime,managementState"
```

Pick the record whose `managementState` is not `retired` or `deleted`, take its
`azureADDeviceId`, and find the Entra object:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/v1.0/devices?\$filter=deviceId eq '<azureADDeviceId>'&\$select=id,displayName"
```

That `id` is what must be in the group.

**Is it excluded?** Exclusions beat inclusions. Check both the profile's
`assignmentExcludeGroups` and any `managed_uninstalls` in a manifest below the one
that includes it. The run logs every exclusion it plans:

```text
EXCLUDE Devices-Shared-Labs-Floor3 from profile 'SharedChromePrefs'
```

**Has the device synced?** Nothing applies until the next MDM poll — up to 8 hours by
default. Force it:

```powershell
Get-ScheduledTask -TaskPath "\Microsoft\Windows\EnterpriseMgmt\*" -TaskName "PushLaunch" | Start-ScheduledTask
```

## The profile disappeared from Intune

Both push stages delete Intune objects with no matching YAML. If a profile vanished,
one of these happened:

| Cause | Fix |
|---|---|
| The YAML was deleted or moved out of the scanned directory | Restore it; the next run re-creates the profile with a new id and the assignment stage re-assigns it. |
| `displayName` was changed | The old object was orphaned and deleted. Update the manifests to the new name too. |
| The YAML became unparseable | The loader skipped it with `Skipping invalid YAML file`, so the profile counted as absent and was swept. Fix the YAML. |
| `$ProfilesPath` points at a directory with no profiles | The Settings Catalog stage runs its orphan sweep even with zero local profiles, and will delete every catalog policy not on the exclusion list. |
| The policy is managed by another pipeline | Add its name, or a `Prefix -*` wildcard, to `$ExcludeFromDeletion`. |

Deletion is unrecoverable through the API — you re-create from the YAML. Everything
being in git is what makes that survivable, which is the whole argument for this
practice.

## Conflicting profiles

Two profiles setting the same CSP node to different values is a conflict. Intune
reports the setting as Conflict on the device and applies neither reliably.

Common shapes:

| Conflict | Why it happens |
|---|---|
| Two Windows Update rings on one device | A device inherits the shared ring from an ancestor manifest and the assigned ring from its own. This is exactly what `assignmentExcludeGroups` exists for. |
| An OMA-URI profile and a Settings Catalog profile setting the same policy | The same policy is reachable through both surfaces. Pick one; never model a setting in both. |
| A pipeline profile and a portal-created profile | Someone configured the same setting by hand. Find it and delete it, or add it to the exclusion list and remove it from the repo. |
| Device-scope and user-scope versions of the same policy | Not strictly a conflict, but the effective value is whichever the CSP resolves last, which is not something to rely on. |

Find who else touches a setting:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/beta/deviceManagement/deviceConfigurations?\$select=id,displayName" \
  | grep -i '<policy name>'
```

For a device already in conflict, per-setting status is the fastest read:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/beta/deviceManagement/deviceConfigurations/<id>/deviceSettingStateSummaries"
```

Resolve a conflict by removing the setting from one profile — not by reordering
assignments, which has no defined precedence.

## The pipeline is green but nothing shipped

Both push stages catch per-profile errors, log a warning, and continue. The stage
exits zero. Search the run log for these strings:

| Log line | Meaning |
|---|---|
| `Skipping invalid YAML file: <path>` | The file did not parse. It counts as absent for orphan deletion. |
| `Failed to sync profile '<name>'` | The create or patch call failed. The Graph error body follows. |
| `Failed to process Settings Catalog profile '<name>'` | Conversion threw — usually a missing `definitionId`, `valueType`, `value`, or `children`, or an unknown `kind`. |
| `Unknown windowsUpdate.type '<t>'` | Typo in the discriminator. Only `updateRing`, `featureUpdateProfile` and `hotpatchPolicy` are handled. |
| `No WinGet mapping for '<name>'` | The manifest names an app absent from the pipeline's mapping table. |
| `Skipping PATCH (no change)` | Not an error. The sync hash matched. |
| `No profile changes detected in commit range` | Change detection found nothing. Re-run with `forceFullRun` if you expected work. |

## Authentication failures

| Symptom | Cause | Fix |
|---|---|---|
| `InvalidAuthenticationToken`, `IDX14102`, "cannot decode header" | `Az.Accounts` 5.x returned the token as a `SecureString` and it was sent as-is | Convert to plaintext before building the header, as the samples do |
| `403 Forbidden` on every Graph call | Permissions added but never admin-consented, or granted as delegated instead of application | Re-grant as Application and consent; re-run so a new token is issued |
| `403` only on the app stage | `DeviceManagementApps.ReadWrite.All` missing | Grant it |
| `403` only on group membership | The stage writes groups; `Group.Read.All` is not enough | Grant `Group.ReadWrite.All`, or drop that stage |
| `401` with a token that looks valid | Token acquired for the wrong audience | The resource must be `https://graph.microsoft.com` |

## Throughput and throttling

`429` responses are retried automatically, honouring `Retry-After` and otherwise
backing off exponentially to a 60-second cap. Runs are slow on a large tenant because
both push stages re-list every object after each profile write. If a run takes an
implausible length of time, that is why — not a hang.

## Nothing changed after a settings edit

Check for `Skipping PATCH (no change)` or
`Skipping DELETE+RECREATE (no change)` in the log. The stage compares a SHA-256 of
the canonical payload against a `[cimian-sync-hash:...]` marker in the object's
description. If someone edited the description in the portal — including deleting the
marker — the hashes will not match and a write happens. If the marker matches but the
device state is wrong, the profile in Intune is correct and the problem is on the
device: go to [Validating A Profile](Validating-A-Profile#level-3--prove-it-on-a-real-device).

## Log locations

| Where | What |
|---|---|
| Pipeline run log, per stage | Everything the push and assignment stages did, including the skipped and failed lines above |
| `MDMDiagReport.html` from `mdmdiagnosticstool.exe` | The device's own record of every policy area and node applied |
| `Microsoft-Windows-DeviceManagement-Enterprise-Diagnostics-Provider/Admin` | Per-node set operations with result codes |
| `HKLM:\SOFTWARE\Microsoft\PolicyManager\current\device` | Current effective value of Policy CSP settings on the device |
| Graph `deviceStatuses` / `deviceSettingStateSummaries` | Intune's per-device and per-setting view |
