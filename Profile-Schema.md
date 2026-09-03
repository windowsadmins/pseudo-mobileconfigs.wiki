# Profile Schema

One profile is one YAML document in one file. The file name is not the profile
name — `displayName` is. The pipelines determine what kind of Intune object to
create purely by which body key is present.

## Shape discriminator

The push stages branch on these keys, in this order:

| Key present | Stage that claims the file | Intune object created |
|---|---|---|
| `settingsCatalog` | Push Settings Catalog Profiles | Settings Catalog policy |
| `omaSettings` (and no `settingsCatalog`) | Push Profiles | Custom OMA-URI device configuration |
| `windowsUpdate` | Push Windows Update Profiles | Update ring, feature update profile, or hotpatch policy |

The OMA-URI stage explicitly requires `omaSettings` **and no** `settingsCatalog`; the
Settings Catalog stage requires `settingsCatalog`. A file carrying both is loaded by
both stages, which is a mistake — do not mix shapes in one file. A file carrying
`windowsUpdate` alongside either is also processed twice.

A file with no `displayName` is skipped everywhere.

## Top-level keys

| Key | Type | Required | Read by the pipeline? | Meaning |
|---|---|---|---|---|
| `displayName` | string | yes | yes | The Intune profile name. Also the **matching key** for create-vs-update and for assignment lookup. Must be unique across your whole tenant. |
| `description` | string | no | yes | Copied to the Intune object's description. The pipeline appends a sync-hash marker to it. |
| `omaSettings` | list | one shape required | yes | OMA-URI settings. See [OMA-URI Profiles](OMA-URI-Profiles). |
| `customOmaUri` | list | no | yes | Additional OMA-URI settings, appended to `omaSettings` after the same transform. No sample uses it; treat it as an alias. |
| `settingsCatalog` | list | one shape required | yes | Settings Catalog settings. See [Settings Catalog Profiles](Settings-Catalog-Profiles). |
| `windowsUpdate` | map | one shape required | yes | Windows Update for Business object. Requires `windowsUpdate.type`. |
| `platform` | string | no | yes (catalog only) | `platforms` on the Settings Catalog policy. Defaults to `windows10`. Ignored for OMA-URI. |
| `roleScopeTagIds` | list of int | no | yes (catalog only) | Scope tags on the Settings Catalog policy. Every sample uses `[0]`. Ignored for OMA-URI. |
| `assignmentExcludeGroups` | list of string | no | yes (assignment stage) | Entra group *display names* to exclude. See [Assignments](Assignments). |
| `identifier` | string | convention | **no** | Reverse-DNS id, e.g. `com.example.winadmins.CimianPrefs`. Documentation only. |
| `version` | string or date | convention | **no** | Author's revision stamp. Documentation only. |
| `category` | string | no | **no** | Free-text grouping used by the sample library. Documentation only. |
| `applicability` | map | no | **no** | `osEditions` list and `minVersion`. Documentation only — nothing enforces it. |
| `catalogs` | list of string | no | **no** | Appears once in the samples. Documentation only. |

That last block matters. `identifier`, `version`, `category`, `applicability` and
`catalogs` are never read by either sample pipeline — they are author metadata, in
the same spirit as a `PayloadIdentifier` you keep tidy for your own sake. In
particular, `applicability.osEditions` does **not** stop a profile targeting
Windows 11 Pro from being pushed and applied to Windows 11 Pro devices; it only
records what you tested it on. If you need real edition gating, use an Intune
assignment filter, which neither sample pipeline configures.

## Metadata block, annotated

Every sample opens with the same header. Comments carrying the Microsoft reference
URL for the CSP or catalog setting are conventional and worth keeping.

```yaml
displayName: "CimianPrefs"
identifier: "com.example.winadmins.CimianPrefs"
description: "Sets Cimian fallback CSP OMA-URI values for SoftwareRepoURL and ClientIdentifier."
category: Cimian
version: "2025.08.18"
applicability:
  osEditions:
    - "Windows 11 Enterprise"
  minVersion: "21H2"
```

## Complete OMA-URI custom profile

The full shape, with one setting of each common data type. `name` becomes the OMA
setting's `displayName` in the Intune portal; `description` on a setting is optional
and is passed through.

```yaml
displayName: "ExampleOmaProfile"
identifier: "com.example.winadmins.ExampleOmaProfile"
description: "Demonstrates every omaSettings data type."
category: System
version: "2026.01.01"

applicability:
  osEditions:
    - "Windows 11 Enterprise"
  minVersion: "22H2"

omaSettings:
  - name: "Software Repository URL"
    description: "Where the client fetches its catalog"
    dataType: "String"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/Software/Example/Config/SoftwareRepoURL"
    value: "https://repo.example.com/deployment"

  - name: "Allow Telemetry"
    dataType: "Integer"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/System/AllowTelemetry"
    value: 1

  - name: "Allow Cortana"
    dataType: "Boolean"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/Experience/AllowCortana"
    value: false

  - name: "DnsSearchList"
    dataType: "String (XML file)"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/ADMX_DnsClient/DNS_SearchList"
    value: |-
      <enabled/><data id="DNS_SearchListLabel" value="example.com,corp.example.com"/>

  - name: "CodeSign Root"
    dataType: Base64
    fileName: "codesign-root.cer"
    omaUri: "./Device/Vendor/MSFT/RootCATrustedCertificates/Root/0000000000000000000000000000000000000000/EncodedCertificate"
    value: "REPLACE_WITH_BASE64_DER_OF_YOUR_CERT"
```

## Complete Settings Catalog profile

`platform` and `roleScopeTagIds` are meaningful here and ignored in the OMA-URI
shape. All five setting `kind`s appear below; each is explained in
[Settings Catalog Profiles](Settings-Catalog-Profiles).

```yaml
displayName: "ExampleCatalogProfile"
identifier: "com.example.winadmins.ExampleCatalogProfile"
description: "Demonstrates every settingsCatalog kind."
category: System
version: "2026.01.01"
platform: "windows10"
roleScopeTagIds:
  - 0

settingsCatalog:
  - definitionId: "device_vendor_msft_policy_config_secureboot_enablesecurebootcertificateupdates"
    kind: "choice"
    value: "device_vendor_msft_policy_config_secureboot_enablesecurebootcertificateupdates_22852"

  - definitionId: "device_vendor_msft_policy_config_example_maxsize"
    kind: "simple"
    valueType: "integer"
    value: 4096

  - definitionId: "device_vendor_msft_policy_config_example_allowedhosts"
    kind: "collection"
    valueType: "string"
    values:
      - "host-a.example.com"
      - "host-b.example.com"

  - definitionId: "device_vendor_msft_policy_config_example~policy~grp_uploadbandwidthlimit"
    kind: "choiceWithChildren"
    value: "device_vendor_msft_policy_config_example~policy~grp_uploadbandwidthlimit_1"
    children:
      - definitionId: "device_vendor_msft_policy_config_example~policy~grp_uploadbandwidthlimit_uploadratevalue"
        kind: "simple"
        valueType: "integer"
        value: 2048

  - definitionId: "device_vendor_msft_passportforwork_{tenantid}"
    kind: "groupCollection"
    children:
      - definitionId: "device_vendor_msft_passportforwork_{tenantid}_policies_usepassportforwork"
        kind: "choice"
        value: "device_vendor_msft_passportforwork_{tenantid}_policies_usepassportforwork_true"
      - definitionId: "device_vendor_msft_passportforwork_{tenantid}_policies_pincomplexity_minimumpinlength"
        kind: "simple"
        valueType: "integer"
        value: 8
```

## Complete Windows Update profile

`windowsUpdate.type` is the discriminator that picks the Graph endpoint. Three values
are handled; anything else logs a warning and is skipped.

| `type` | Graph endpoint | Object |
|---|---|---|
| `updateRing` | `v1.0/deviceManagement/deviceConfigurations` | `windowsUpdateForBusinessConfiguration` |
| `featureUpdateProfile` | `beta/deviceManagement/windowsFeatureUpdateProfiles` | Feature update profile |
| `hotpatchPolicy` | `beta/deviceManagement/windowsQualityUpdatePolicies` | Hotpatch policy |

An update ring, with the fields the pipeline copies verbatim:

```yaml
displayName: "ExampleWindowsUpdateRing"
identifier: "com.example.winadmins.ExampleWindowsUpdateRing"
description: "Windows Update for Business ring for assigned endpoints."
version: 2026.05.15

windowsUpdate:
  type: updateRing
  automaticUpdateMode: autoInstallAndRebootAtScheduledTime
  microsoftUpdateServiceAllowed: true
  driversExcluded: false
  qualityUpdatesDeferralPeriodInDays: 0
  featureUpdatesDeferralPeriodInDays: 0
  businessReadyUpdatesOnly: userDefined
  updateWeeks: everyWeek
  featureUpdatesRollbackWindowInDays: 30
  userPauseAccess: enabled
  userWindowsUpdateScanAccess: enabled
  updateNotificationLevel: restartWarningsOnly
  allowWindows11Upgrade: false
  deliveryOptimizationMode: userDefined
  prereleaseFeatures: userDefined
  skipChecksBeforeRestart: false
  installationSchedule:
    scheduledInstallDay: wednesday
    scheduledInstallTime: "04:00:00"
```

`installationSchedule` is optional and is omitted from the request body when absent —
a ring using a notify-only `automaticUpdateMode` has nothing to schedule.

A feature update profile:

```yaml
displayName: "ExampleFeatureUpdateProfile"
description: "Pins the feature update version."
version: 2026.05.15

windowsUpdate:
  type: featureUpdateProfile
  featureUpdateVersion: "Windows 11, version 24H2"
  installLatestWindows10OnWindows11IneligibleDevice: true
  installFeatureUpdatesOptional: false
  rolloutSettings:
    offerStartDateTimeInUTC: "2026-06-01T00:00:00Z"
    offerEndDateTimeInUTC: "2026-08-31T00:00:00Z"
    offerIntervalInDays: 7
```

Only `offerStartDateTimeInUTC`, `offerEndDateTimeInUTC` and `offerIntervalInDays` are
forwarded from `rolloutSettings`; Graph rejects unknown keys, so anything else you add
there is dropped by the pipeline before the request is built. Omit `rolloutSettings`
entirely to offer immediately.

A hotpatch policy carries a single field:

```yaml
displayName: "ExampleHotpatchPolicy"
description: "Enables hotpatch quality updates."
version: 2026.05.15

windowsUpdate:
  type: hotpatchPolicy
  hotpatchEnabled: true
```

## Naming rules that are load-bearing

- `displayName` is the primary key everywhere: create-vs-update matching, deletion
  reconciliation, assignment lookup, and exclusion lookup all use it. Two profiles
  with the same `displayName` will fight. See
  [Pipelines](Pipelines#idempotency-and-the-display-name-hazard).
- Manifests reference profiles by `displayName`, not by file name or `identifier`.
  A file renamed without changing `displayName` keeps working; a `displayName`
  changed without updating manifests silently loses all its assignments and causes
  the old Intune object to be deleted as an orphan.
- Group references are by group **display name** too — the assignment code resolves
  `$filter=displayName eq '<name>'` against `/groups` and takes the first match.

## Values and types

YAML scalars are coerced before they reach Graph. In the OMA-URI shape every value
ends up a string: booleans become `"true"`/`"false"` lowercase, integers become their
decimal text. In the Settings Catalog shape the declared `valueType` drives a real
type cast — `boolean` to a JSON boolean, `integer` to a JSON number, everything else
to a string. Quote a value in YAML when you need it to stay a string; an unquoted
`04:00` or `2026.05.15` will be interpreted by the YAML parser before the pipeline
ever sees it.
