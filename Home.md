# pseudo-mobileconfigs

Sample Windows configuration profiles authored as YAML — "pseudo-mobileconfigs" —
and two reference pipelines that push them to Microsoft Intune over the Microsoft
Graph API and assign them to Entra ID groups.

If you have kept `.mobileconfig` files in git and deployed them from a pipeline on
macOS, this is the same practice on Windows. A `.mobileconfig` is a plist of payload
dictionaries that a Mac applies directly; Windows has no equivalent single file
format, because Intune stores configuration server-side and pushes it down over MDM.
The workaround this repo demonstrates is to keep the *desired* Intune object in git
as YAML, and let a pipeline reconcile Intune against it. The YAML is the source of
truth; the Intune object is the deployed artifact.

Two profile shapes are supported, matching the two ways Intune expresses Windows
policy:

| Shape | YAML key | Intune object | Graph resource |
|---|---|---|---|
| OMA-URI custom profile | `omaSettings` | Custom (OMA-URI) device configuration | `deviceConfigurations` / `windows10CustomConfiguration` |
| Settings Catalog profile | `settingsCatalog` | Settings Catalog policy | `configurationPolicies` / `deviceManagementConfigurationPolicy` |

A third shape, `windowsUpdate`, routes to the Windows Update for Business endpoints.
See [Profile Schema](Profile-Schema).

## What is in this repo

The repo is a library of sanitized examples, not a product. Nothing installs; there
is no CLI and no client agent. You read a sample, copy it, change the identifiers and
hostnames to your own, and wire the folder into a pipeline you control.

```text
Assigned/        profiles for individually-assigned (1:1) devices
Shared/          profiles for shared / lab / multi-user devices
System/          system-wide security, Defender, certificates, OS policy
Apps/            app-specific preference profiles
api-examples/
  azdevops/      Azure DevOps pipeline, all stages, ~3,900 lines
  github/        GitHub Actions workflow, OMA-URI stage complete, rest skeletal
```

Every sample uses the `com.example.winadmins.*` identifier namespace and
`example.com` hostnames. Fields that would carry a secret, a certificate, or a
tenant id are literal `REPLACE_WITH_…` strings.

## Quick start

Copy a sample into your own repo and open it.

```bash
git clone https://github.com/windowsadmins/pseudo-mobileconfigs.git
cp pseudo-mobileconfigs/Apps/CimianPrefs.yaml myrepo/profiles/
```

Change `identifier` to your own reverse-DNS namespace, replace `example.com` and
every `REPLACE_WITH_…` value, then confirm the file parses and shows the shape you
expect.

```powershell
Install-Module powershell-yaml -Scope CurrentUser
Import-Module powershell-yaml
$y = Get-Content -Raw .\myrepo\profiles\CimianPrefs.yaml | ConvertFrom-Yaml
$y.displayName; $y.omaSettings | Format-Table name, dataType, omaUri
```

Before you ship it, verify every OMA-URI path against the CSP reference for the
Windows edition you are targeting. A path that does not exist fails silently or with
an opaque hex code — [Validating A Profile](Validating-A-Profile) gives the
procedure.

## Contents

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Adapting a sample, repo layout, first end-to-end run |
| [Profile Schema](Profile-Schema) | Every YAML key, required vs optional, what the pipelines actually read |
| [OMA-URI Profiles](OMA-URI-Profiles) | CSP path format, data types, base64 and XML values, Graph mapping |
| [Settings Catalog Profiles](Settings-Catalog-Profiles) | The five setting `kind`s, `definitionId` format, nesting rules |
| [Assignments](Assignments) | Manifest inheritance, group naming, include vs exclude |
| [Pipelines](Pipelines) | Every stage in both samples, triggers, change detection, idempotency |
| [Graph Permissions](Graph-Permissions) | Exact application permissions, workload identity federation setup |
| [Validating A Profile](Validating-A-Profile) | Proving a CSP path or `definitionId` exists before you ship |
| [Troubleshooting](Troubleshooting) | Opaque error codes, profiles that apply to nothing, conflicts |
| [Contributing A Sample](Contributing-A-Sample) | Sanitization rules for a PR into this repo |
| [FAQ](FAQ) | Questions a Mac admin asks on the way in |

## Where this differs from `.mobileconfig`

| macOS | Here |
|---|---|
| The file is the artifact; the Mac reads it directly | The file is a description; Intune holds the artifact |
| Signed profile, tamper-evident | No signing; git history and the pipeline identity are the audit trail |
| `profiles install -path X` for an ad-hoc test | No local install path; you push to a test group and wait for an MDM sync |
| Payload keys documented per-payload-domain | Keys are CSP paths (OMA-URI) or catalog definition ids |
| Removing the file removes nothing until you remove the profile | Removing the file causes the pipeline to DELETE the Intune object |

That last row is the one that surprises people. Both push stages treat the repo as
authoritative and delete Intune objects that no longer have a matching YAML file. See
[Pipelines](Pipelines#deletion-the-repo-is-authoritative).
