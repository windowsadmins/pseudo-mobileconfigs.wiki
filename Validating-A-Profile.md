# Validating A Profile

An invented or slightly-wrong OMA-URI does not error usefully. Intune accepts the
profile, the console shows it deployed, and the device either reports an opaque hex
code or reports Success while changing nothing. There is no compile step to catch it,
because a CSP path is just a string until a device tries to resolve it.

This page is the procedure to prove a path is real **before** you merge it. Do all of
it for a new path; the local checks alone for an edit to an existing one.

## Level 0 — the YAML parses and has the shape you expect

The repo ships no validator, so this is on you. It catches indentation errors, a
`values` that should be `value`, a number YAML turned into a float, and a shape the
push stages would silently skip.

```powershell
Install-Module powershell-yaml -Scope CurrentUser
Import-Module powershell-yaml
$y = Get-Content -Raw .\System\ExampleProfile.yaml | ConvertFrom-Yaml
$y.displayName
$y.omaSettings | Format-Table name, dataType, omaUri
```

Check which stage would claim the file. A file with neither `omaSettings` nor
`settingsCatalog` nor `windowsUpdate` is loaded by nothing and — if a profile of that
name already exists in Intune — will be deleted as an orphan.

```powershell
if ($y.settingsCatalog) { 'settings catalog' }
elseif ($y.omaSettings) { 'oma-uri' }
elseif ($y.windowsUpdate) { "windows update: $($y.windowsUpdate.type)" }
else { 'NO STAGE WILL PROCESS THIS FILE' }
```

Confirm the display name is unique across your whole profile set, because display
name is the matching key everywhere.

```bash
grep -h '^displayName:' */*.yaml | sort | uniq -d
```

Any output there is a duplicate, and duplicates make create-vs-update ambiguous. See
[Pipelines](Pipelines#idempotency-and-the-display-name-hazard).

## Level 1 — the CSP path exists in the documentation

Every OMA-URI resolves to a node in a configuration service provider. Start at the
[MDM CSP reference](https://learn.microsoft.com/en-us/windows/client-management/mdm/)
and find the CSP by the segment after `Vendor/MSFT`.

For a Policy CSP path, the reference page is per-area:

```text
./Device/Vendor/MSFT/Policy/Config/<Area>/<PolicyName>
```

maps to `https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-<area>`
and the anchor is the lowercased policy name. ADMX-backed areas keep their `ADMX_`
prefix in the URL.

Check four things on that page, in this order, because each one is a distinct way to
be wrong:

| Check | Why it bites |
|---|---|
| **Scope.** Does the page list Device, User, or both? | A user-scope-only policy written as `./Device/...` reports Success and does nothing. This is the most common silent failure. |
| **Applicability.** Which Windows editions and which minimum build? | Many policies are Enterprise/Education only. On Pro the node does not exist and the CSP returns an error. |
| **Data type.** String, Integer, Boolean, or an XML blob? | A `dataType` mismatch is accepted by Intune and rejected by the device. |
| **Allowed values.** The exact integers or the exact XML element ids. | An out-of-range integer is a device-side failure; a wrong `<data id="...">` is a silent no-op. |

Record the reference URL in a comment at the top of the file. Every sample in this
repo does this, and it is the fastest way for the next person to re-check your work:

```yaml
# Reference: https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-dnsclient#dns_searchlist

displayName: "DnsSearchList"
```

### Settings Catalog definitions

For the Settings Catalog you can do better than documentation — query Graph for the
definition. Ids are lowercase and the filter is case-sensitive.

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/beta/deviceManagement/configurationSettings?\$filter=id eq 'device_vendor_msft_policy_config_secureboot_enablesecurebootcertificateupdates'"
```

An empty `value` array means the id does not exist. A populated one gives you the
setting's type, its applicability, and — for a choice setting — the exact option ids
you may put in `value`, which is the only reliable way to learn a suffix like `_22852`.

Search by keyword when you do not yet know the id:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/beta/deviceManagement/configurationSettings?\$search=\"secure boot\""
```

Because this is a real lookup, a wrong Settings Catalog `definitionId` fails at push
time with a message rather than silently on the device. That is the strongest reason
to prefer the catalog over OMA-URI when both can express the setting.

## Level 2 — build it once in the portal and read it back

The highest-confidence check, and the one to use whenever the documentation is
ambiguous. Configure the setting by hand in the Intune console — where the UI only
offers paths that exist — then read the resulting object over Graph and copy the
values into your YAML.

For a custom profile, create it in the console, then:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/v1.0/deviceManagement/deviceConfigurations?\$filter=displayName eq 'TEMP-verify'"
```

The `omaSettings` array in the response gives you the exact `omaUri`, the
`@odata.type` (which tells you the correct `dataType`), and the serialized value.
Transcribe those into the YAML, delete the temporary profile, and let the pipeline
create the real one.

For a Settings Catalog policy, get the policy id, then its settings:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/beta/deviceManagement/configurationPolicies/<id>/settings"
```

The response's `settingInstance` objects map one-to-one onto the YAML `kind`s:

| Response `@odata.type` contains | YAML `kind` |
|---|---|
| `SimpleSettingInstance` | `simple` |
| `ChoiceSettingInstance` with empty `children` | `choice` |
| `ChoiceSettingInstance` with populated `children` | `choiceWithChildren` |
| `SimpleSettingCollectionInstance` | `collection` |
| `GroupSettingCollectionInstance` | `groupCollection` |

This round trip is also how you discover that a setting you assumed was standalone is
actually a child of a group container, which is otherwise a frustrating thing to work
out.

## Level 3 — prove it on a real device

Documentation and Graph both tell you the node is defined. Only a device tells you it
does what you meant.

Assign the profile to a group containing exactly one test machine. Force a sync from
the device rather than waiting for the poll:

```powershell
Get-ScheduledTask -TaskPath "\Microsoft\Windows\EnterpriseMgmt\*" -TaskName "PushLaunch" | Start-ScheduledTask
```

Then read the result three ways.

**The device's own CSP diagnostics.** This is the authoritative record of what the MDM
stack did with each node, and it names the nodes that failed:

```powershell
mdmdiagnosticstool.exe -area DeviceEnrollment;DeviceProvisioning;Autopilot -zip C:\Temp\mdmdiag.zip
```

Unpack it and read `MDMDiagReport.html`. The "Managed Policies" table lists each
policy area and value the device actually holds; a node you pushed that is absent
there did not apply.

**The event log.** The MDM channel logs each node set with its result code:

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-DeviceManagement-Enterprise-Diagnostics-Provider/Admin' -MaxEvents 100 |
  Where-Object { $_.Message -match 'YourPolicyName' } |
  Format-List TimeCreated, Id, Message
```

**The effect itself.** For a Policy CSP setting, the value lands in the registry under
the policy manager's current-state tree, and reading it there is the difference
between "Intune says Success" and "the setting is present on the machine":

```powershell
Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\PolicyManager\current\device' -Recurse |
  Where-Object { $_.Property -contains 'AllowTelemetry' }
```

For a vendor path under `Policy/Config/Software/<Vendor>/...` there is no Microsoft
documentation to check, so this registry read *is* the verification: confirm the value
appears where the vendor's agent looks for it.

Finally, check what Intune reports back. A profile can be Succeeded on the device
summary while one setting inside it errored, so look at the per-setting status:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/beta/deviceManagement/deviceConfigurations/<id>/deviceStatuses"
```

## A checklist before you merge

- [ ] The file parses and the intended stage will claim it.
- [ ] `displayName` is unique across every profile file and matches what the manifests
      reference.
- [ ] Every `omaUri` scope segment (`Device` vs `User`) matches the CSP's documented
      scope.
- [ ] Every `dataType` matches the documented type; nothing relies on the
      String fallback.
- [ ] Every Settings Catalog `definitionId` and choice option `value` came from a
      Graph lookup or a portal round trip, not from a guess.
- [ ] A reference URL comment sits at the top of the file.
- [ ] No real tenant id, group name, hostname, thumbprint, certificate, key, or
      password is in the file. See [Contributing A Sample](Contributing-A-Sample).
- [ ] It applied cleanly on one test device and you confirmed the effect, not just the
      status.
