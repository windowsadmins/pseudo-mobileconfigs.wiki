# OMA-URI Profiles

An OMA-URI custom profile is the Windows escape hatch: a list of CSP node paths and
the values to write to them. It is the closest thing Intune has to a raw payload
dictionary in a `.mobileconfig` — and it has the same property that a typo produces
a profile that looks fine in the console and does nothing on the device.

## YAML shape

```yaml
omaSettings:
  - name: "Cimian Software Repository URL"
    description: "Where the client fetches its catalog"
    dataType: "String"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/Software/Cimian/Config/SoftwareRepoURL"
    value: "https://cimian.example.com/deployment"
```

| Key | Required | Notes |
|---|---|---|
| `name` | effectively yes | Becomes the setting's `displayName` in Intune. Defaults to `Untitled OMA Setting` if omitted. |
| `omaUri` | yes | The CSP node path. See [Path format](#path-format). |
| `dataType` | yes in practice | Selects the Graph `@odata.type`. An unrecognized value falls back to String. |
| `value` | yes | Scalar. Always serialized as a string. |
| `description` | no | Passed through to Intune. |
| `fileName` | no | Only meaningful for `Base64`. Auto-derived when omitted. |

## Graph mapping

The whole file becomes one Graph object:

| | |
|---|---|
| Endpoint | `POST https://graph.microsoft.com/v1.0/deviceManagement/deviceConfigurations` |
| Update | `PATCH https://graph.microsoft.com/v1.0/deviceManagement/deviceConfigurations/{id}` |
| Body `@odata.type` | `#microsoft.graph.windows10CustomConfiguration` |
| `displayName` | from YAML `displayName` |
| `description` | from YAML `description`, with a sync-hash marker appended |
| `omaSettings[]` | one entry per YAML `omaSettings` item |

Each setting entry becomes:

```json
{
  "@odata.type": "#microsoft.graph.omaSettingString",
  "displayName": "Cimian Software Repository URL",
  "description": "Where the client fetches its catalog",
  "omaUri": "./Device/Vendor/MSFT/Policy/Config/Software/Cimian/Config/SoftwareRepoURL",
  "value": "https://cimian.example.com/deployment"
}
```

## Data types

`dataType` is matched case-insensitively against a small set of patterns.

| `dataType` in YAML | Graph `@odata.type` | Value handling |
|---|---|---|
| `Boolean` | `#microsoft.graph.omaSettingBoolean` | `true` / `false` lowercased to a string |
| `Integer` | `#microsoft.graph.omaSettingInteger` | Stringified decimal |
| `String` | `#microsoft.graph.omaSettingString` | As-is |
| `String (XML file)` | `#microsoft.graph.omaSettingString` | As-is; the value is an XML fragment |
| `XML` | `#microsoft.graph.omaSettingString` | As-is |
| `Base64` | `#microsoft.graph.omaSettingBase64` | Encoded if not already base64; gets a `fileName` |
| anything else | `#microsoft.graph.omaSettingString` | Silently treated as String |

The fallback is the trap: a misspelled `dataType: Interger` does not error. It
produces a String setting whose value happens to be `"1"`, and the CSP that expected
an integer node rejects it on the device.

### String (XML file)

ADMX-backed policies take an XML fragment as their value, and Intune calls this
"String (XML file)" in the portal. Both spellings map to the same String odata type;
what matters is the fragment itself.

```yaml
omaSettings:
  - name: "DnsSearchList"
    description: "DNS Search List"
    dataType: "String (XML file)"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/ADMX_DnsClient/DNS_SearchList"
    value: |-
      <enabled/><data id="DNS_SearchListLabel" value="example.com,corp.example.com"/>
```

Use `|-` so the block keeps its internal newlines and drops the trailing one. The
`id` inside `<data>` is not free-form — it is the element id from the ADMX policy
definition, and getting it wrong yields a profile that reports success and changes
nothing. `<enabled/>` and `<disabled/>` are the on/off markers; a `<disabled/>`
fragment carries no `<data>` elements.

### Base64

Certificates and AppLocker XML are pushed as base64. If your `value` is not already
base64 (it does not match `^[A-Za-z0-9+/]+=*$`) the pipeline UTF-8 encodes it for
you, which is what you want for XML and *not* what you want for a DER certificate —
supply DER certificates already base64-encoded.

```yaml
omaSettings:
  - name: "CodeSign Root"
    dataType: Base64
    fileName: "codesign-root.cer"
    omaUri: "./Device/Vendor/MSFT/RootCATrustedCertificates/Root/0000000000000000000000000000000000000000/EncodedCertificate"
    value: "REPLACE_WITH_BASE64_DER_OF_YOUR_CERT"
```

`fileName` is sent only for Base64 settings — Graph rejects the property on other
types. When you omit it the pipeline derives one: `<name>.cer` if `name` contains
"cert" or `omaUri` contains "certificate", otherwise `<name>.xml`, falling back to
`certificate.cer` or `Policy.xml` when there is no `name` either.

## Path format

An OMA-URI is a slash-separated path into the device's CSP tree, always starting with
`./`.

```text
./<scope>/Vendor/MSFT/<CSP name>/<node path>
```

| Segment | Values | Meaning |
|---|---|---|
| scope | `Device` or `User` | Which hive the CSP writes. `Device` applies machine-wide. |
| `Vendor/MSFT` | fixed | Microsoft-defined CSPs live here. |
| CSP name | e.g. `Policy`, `RootCATrustedCertificates`, `PassportForWork` | The configuration service provider. |
| node path | CSP-specific | For the Policy CSP: `Config/<Area>/<PolicyName>`. |

Real examples from the samples, in the two most common forms:

```text
./Device/Vendor/MSFT/Policy/Config/Defender/AttackSurfaceReductionRules
./Device/Vendor/MSFT/Policy/Config/ADMX_DnsClient/DNS_SearchList
./Device/Vendor/MSFT/RootCATrustedCertificates/Root/<thumbprint>/EncodedCertificate
```

Rules worth internalising:

- **Case is significant.** `./device/vendor/msft/...` is not the same node.
- **`Device` and `User` are different nodes**, not a scope hint. A user-scope policy
  written as `./Device/...` reports Success and does nothing. This is the single most
  common silent failure. Some policies exist in one scope only.
- **The path must terminate at a leaf that accepts a value.** Stopping one segment
  short is a common cause of an opaque add failure — the certificate samples note
  that a path missing its trailing `/EncodedCertificate` is rejected with
  `0x86000011` and silently drops the entry.
- **ADMX-backed policy areas are prefixed `ADMX_`** and their node name is the ADMX
  policy name, not the friendly name in Group Policy Editor.
- Some CSPs contain a `{tenantid}` placeholder segment; in the Settings Catalog shape
  this appears literally in the `definitionId`.

### Vendor CSP paths

Paths under `Policy/Config/Software/<Vendor>/...` in the samples are third-party
configuration read by an agent on the device, not Microsoft CSP nodes. They work
because the Policy CSP writes the value into the registry where the agent looks for
it. Do not assume such a path is documented on Microsoft Learn — it will not be, and
[Validating A Profile](Validating-A-Profile) explains how to verify it landed by
reading the registry on a test device instead.

## Multiple settings in one profile

One file, many settings, and they all live or die together — a single rejected node
does not stop the others from applying, but it does put the whole profile into an
error state in the console. Group settings that belong to the same subsystem; do not
build one giant profile for the whole fleet.

```yaml
displayName: "CimianPrefs"
identifier: "com.example.winadmins.CimianPrefs"
description: "Sets Cimian fallback CSP OMA-URI values."
version: "2025.08.18"

omaSettings:
  - name: "Cimian Software Repository URL"
    dataType: "String"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/Software/Cimian/Config/SoftwareRepoURL"
    value: "https://cimian.example.com/deployment"

  - name: "Cimian Client Identifier"
    dataType: "String"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/Software/Cimian/Config/ClientIdentifier"
    value: "EnrollClient"
```

## Values that encode a list

Several CSPs take a delimited string rather than a real collection. Defender's ASR
rules are the standard example — GUID/action pairs joined with `|`, where the action
is `0` off, `1` block, `2` audit, `6` warn.

```yaml
omaSettings:
  - name: "Attack Surface Reduction Rules"
    dataType: "String"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/Defender/AttackSurfaceReductionRules"
    value: >-
      75668c1f-73b5-4cf0-bb93-3ecf5cb7cc84=1|3b576869-a4ec-4529-8536-b80a7769e899=1|d4f940ab-401b-4efc-aadc-ad5f3c50688a=1
```

`>-` folds the wrapped YAML lines into one line with no trailing newline, which is
what a delimited-string CSP needs. Using `|-` here would embed real newlines into the
value and break it.

## Update semantics

Existing profiles are updated with a `PATCH` that carries the whole `omaSettings`
array — the array is replaced, not merged. Removing a setting from the YAML removes
it from Intune on the next run. Before the `PATCH` fires the pipeline compares a hash
of the payload against a marker in the profile's description and skips the call if
nothing changed; see [Pipelines](Pipelines#the-sync-hash).
