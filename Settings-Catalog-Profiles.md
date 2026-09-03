# Settings Catalog Profiles

The Settings Catalog is Intune's typed, discoverable policy surface. Instead of a raw
CSP path you reference a `settingDefinitionId` that Microsoft publishes, and Graph
validates the value against the definition. Prefer it over OMA-URI whenever the
setting you want exists there: a wrong `definitionId` is rejected at push time with a
message, whereas a wrong OMA-URI is accepted and fails on the device.

## YAML shape

```yaml
displayName: "SecureBootCertUpdate"
identifier: "com.example.winadmins.SecureBootCertUpdate"
description: "Enables Secure Boot 2023 CA certificate deployment."
category: System
version: 2026.03.31
platform: "windows10"
roleScopeTagIds:
  - 0

settingsCatalog:
  - kind: "choice"
    definitionId: "device_vendor_msft_policy_config_secureboot_enablesecurebootcertificateupdates"
    value: "device_vendor_msft_policy_config_secureboot_enablesecurebootcertificateupdates_22852"
```

| Key | Required | Notes |
|---|---|---|
| `definitionId` | yes | Hard error if missing: `definitionId is required.` |
| `kind` | yes | One of the five below. Anything else is a hard error naming the supported kinds. |
| `value` | depends on kind | See table. |
| `values` | `collection` only | List of scalars. |
| `valueType` | `simple` and `collection` | `boolean`, `integer`, or anything else meaning string. |
| `children` | `choiceWithChildren` and `groupCollection` | List of child settings. |

## Graph mapping

| | |
|---|---|
| Create | `POST https://graph.microsoft.com/beta/deviceManagement/configurationPolicies` |
| Update settings | delete and re-create the policy (see [Update semantics](#update-semantics)) |
| Body `@odata.type` | `#microsoft.graph.deviceManagementConfigurationPolicy` |
| `name` | from YAML `displayName` — note Graph calls it `name`, not `displayName` |
| `platforms` | from YAML `platform`, default `windows10` |
| `technologies` | always `mdm` |
| `roleScopeTagIds` | from YAML, stringified |
| `settings[]` | one entry per `settingsCatalog` item |

Every setting is wrapped in a `#microsoft.graph.deviceManagementConfigurationSetting`
whose `settingInstance` type depends on `kind`.

## The five kinds

| `kind` | Required keys | `settingInstance` `@odata.type` |
|---|---|---|
| `simple` | `definitionId`, `valueType`, `value` | `deviceManagementConfigurationSimpleSettingInstance` |
| `choice` | `definitionId`, `value` | `deviceManagementConfigurationChoiceSettingInstance` |
| `choiceWithChildren` | `definitionId`, `value`, `children` | `deviceManagementConfigurationChoiceSettingInstance` with a populated `children` array |
| `collection` | `definitionId`, `valueType`, `values` | `deviceManagementConfigurationSimpleSettingCollectionInstance` |
| `groupCollection` | `definitionId`, `children` | `deviceManagementConfigurationGroupSettingCollectionInstance` |

`valueType` maps to the value's odata type:

| `valueType` | Value odata type | Cast |
|---|---|---|
| `boolean` | `deviceManagementConfigurationBooleanSettingValue` | JSON boolean |
| `integer` | `deviceManagementConfigurationIntegerSettingValue` | JSON number |
| anything else | `deviceManagementConfigurationStringSettingValue` | JSON string |

### simple

A single typed value.

```yaml
settingsCatalog:
  - definitionId: "device_vendor_msft_policy_config_storage_allowdiskhealthmodelupdates"
    kind: "simple"
    valueType: "integer"
    value: 1
```

Produces:

```json
{
  "@odata.type": "#microsoft.graph.deviceManagementConfigurationSetting",
  "settingInstance": {
    "@odata.type": "#microsoft.graph.deviceManagementConfigurationSimpleSettingInstance",
    "settingDefinitionId": "device_vendor_msft_policy_config_storage_allowdiskhealthmodelupdates",
    "simpleSettingValue": {
      "@odata.type": "#microsoft.graph.deviceManagementConfigurationIntegerSettingValue",
      "value": 1
    }
  }
}
```

### choice

One option from an enumerated set. The `value` is itself a definition id — the option
id, which is almost always the parent `definitionId` plus a suffix.

```yaml
settingsCatalog:
  - definitionId: "device_vendor_msft_passportforwork_biometrics_usebiometrics"
    kind: "choice"
    value: "device_vendor_msft_passportforwork_biometrics_usebiometrics_true"
```

The suffix is not always `_true`/`_false` or `_0`/`_1`. Some options carry an opaque
numeric id, as in `..._enablesecurebootcertificateupdates_22852`. Do not guess it —
read it from the setting definition, as described in
[Validating A Profile](Validating-A-Profile#settings-catalog-definitions).

### choiceWithChildren

An option that unlocks dependent settings. This is how ADMX-backed settings with a
text box or spinner are modelled: the choice enables the policy, the child carries the
number.

```yaml
settingsCatalog:
  - definitionId: "user_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_uploadbandwidthlimit"
    kind: "choiceWithChildren"
    value: "user_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_uploadbandwidthlimit_1"
    children:
      - definitionId: "user_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_uploadbandwidthlimit_uploadratevalue"
        kind: "simple"
        valueType: "integer"
        value: 2048
```

### collection

A list of values on one setting.

```yaml
settingsCatalog:
  - definitionId: "device_vendor_msft_policy_config_example_allowedhosts"
    kind: "collection"
    valueType: "string"
    values:
      - "host-a.example.com"
      - "host-b.example.com"
```

### groupCollection

A container definition whose children are the real settings. The Windows Hello
`{tenantid}` container is the canonical case — the child policies cannot be sent
standalone, they must be nested under the parent.

```yaml
settingsCatalog:
  - definitionId: "device_vendor_msft_passportforwork_{tenantid}"
    kind: "groupCollection"
    children:
      - definitionId: "device_vendor_msft_passportforwork_{tenantid}_policies_usepassportforwork"
        kind: "choice"
        value: "device_vendor_msft_passportforwork_{tenantid}_policies_usepassportforwork_true"
      - definitionId: "device_vendor_msft_passportforwork_{tenantid}_policies_enablepinrecovery"
        kind: "choice"
        value: "device_vendor_msft_passportforwork_{tenantid}_policies_enablepinrecovery_true"
      - definitionId: "device_vendor_msft_passportforwork_{tenantid}_policies_pincomplexity_minimumpinlength"
        kind: "simple"
        valueType: "integer"
        value: 8
```

`{tenantid}` is written literally, braces and all. It is a placeholder segment in the
definition id itself, not something you substitute your tenant id into. Doing the
substitution produces a definition id that does not exist.

## Child settings are a restricted subset

Children — in both `choiceWithChildren` and `groupCollection` — support only three
kinds: `simple`, `choice`, and `collection`. A `groupCollection` nested inside a
`groupCollection`, or a `choiceWithChildren` as a child, throws
`Unsupported child setting kind`. Grandchildren are not supported: a child `choice`
is always emitted with an empty `children` array.

One inconsistency to watch, because it is easy to trip over: a **top-level**
`collection` reads its list from `values`, but a **child** `collection` reads its list
from `value`.

```yaml
settingsCatalog:
  - definitionId: "device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_allowtenantlist"
    kind: "choiceWithChildren"
    value: "device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_allowtenantlist_1"
    children:
      - definitionId: "device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_allowtenantlist_allowtenantlistbox"
        kind: "collection"
        value:
          - "00000000-0000-0000-0000-000000000000"
```

Child collections are always emitted as string values; `valueType` on a child
collection is ignored.

## Definition id format

Definition ids are lowercase and structured, and reading them tells you a lot.

```text
device_vendor_msft_policy_config_secureboot_enablesecurebootcertificateupdates
user_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_disablepersonalsync
```

| Part | Meaning |
|---|---|
| `device_` / `user_` | Scope. The same setting often exists in both, with different ids. |
| `vendor_msft_` | Vendor namespace, matching the OMA-URI `Vendor/MSFT`. |
| `policy_config_` | The Policy CSP. Other CSPs appear directly, e.g. `passportforwork_`. |
| `<area>_<setting>` | The policy area and name. |
| `~policy~<category>_` | ADMX-backed settings, using `~` to separate the ADMX category path. |
| trailing `_<option>` | On a `value`, the option id within a choice. |

The `device_` / `user_` split is the same hazard as `./Device/` versus `./User/` in
OMA-URI: choosing the wrong one gives you a policy that deploys successfully and has
no effect, or one that applies to whoever happens to be signed in rather than the
machine. The OneDrive sample deliberately splits its settings into a device-scope
block and a user-scope block for this reason.

## Update semantics

Settings Catalog settings **cannot be updated in place** through the API in the way a
custom profile can. The push stage handles an existing policy by deleting the whole
policy and re-creating it with the same name, settings included in the `POST` body.
Consequences you need to plan around:

- The policy gets a **new object id** on every content change. Anything referencing
  it by id — a saved report, an external tool, a hand-made assignment — breaks. The
  assignment stage re-resolves by name on the same run, so pipeline-managed
  assignments recover automatically.
- There is a short window in which the policy does not exist. Devices syncing at that
  instant see no policy.
- Because delete-and-recreate resets every device's evaluation state, the pipeline
  guards it with a content hash stored in the description, and skips the whole
  operation when nothing changed. See [Pipelines](Pipelines#the-sync-hash).

The pipeline also proactively de-duplicates: before processing, it groups every
existing Settings Catalog policy by `name`, keeps the most recently modified, and
deletes the rest.

## Choosing between the two shapes

| Use Settings Catalog when | Use OMA-URI when |
|---|---|
| The setting exists in the catalog | The setting is not in the catalog yet |
| You want push-time validation | You are writing a vendor's own registry-backed config |
| The setting has dependent child settings | You need a CSP node the catalog does not expose (certificates, AppLocker XML) |
| You want the portal UI to render it properly | You are pushing an XML blob to an ADMX policy the catalog models awkwardly |
