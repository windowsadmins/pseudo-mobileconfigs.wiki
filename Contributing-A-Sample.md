# Contributing A Sample

This is a public repo of sanitized examples. A contribution is useful when someone can
read it, understand what the setting does, and adapt it — and it is only acceptable
when nothing in it identifies a real tenant, network, person, or device.

## Sanitization rules

These are not stylistic. A PR that breaks any of them will be asked to change before
merge.

| Never | Use instead |
|---|---|
| A real tenant id | `00000000-0000-0000-0000-000000000000` |
| A real Entra group name | `Devices-Assigned-Marketing`, `Devices-Shared-Labs` |
| A real object id, device id, or serial | A zeroed GUID, or `ABC1234567` |
| A real hostname, domain, or URL | `example.com`, `https://repo.example.com/…` |
| A real certificate, thumbprint, key, or password | `REPLACE_WITH_…`, or a zeroed thumbprint |
| A real UNC path or file share | `\\fileserver\share` |
| A staff, student, or customer name | Omit, or a role word — `the site admin` |
| A real internal pipeline, repo, or storage account name | Omit, or a generic description |
| Your organization's name, in any field or comment | `Example Organization`, or omit |
| A room, building, or campus code | `Floor2`, `SiteA` |

Check the diff itself, not just the file: comments and commit messages are published
too.

```bash
git diff --cached
```

A quick sweep for the usual leaks:

```bash
git diff --cached | grep -inE '\.(local|corp|internal|edu|com)|[0-9]{1,3}(\.[0-9]{1,3}){3}|thumbprint|secret|password|[0-9a-f]{8}-[0-9a-f]{4}'
```

Read every hit. Zeroed placeholders and `example.com` are fine; anything else is not.

## What makes a good sample

- **It solves a real problem.** A setting someone actually needed, not a tour of the
  catalog.
- **It is verified.** You applied it to a device and confirmed the effect, not just the
  Intune status. [Validating A Profile](Validating-A-Profile) is the procedure.
- **It carries its reference.** A comment at the top linking the Microsoft CSP or
  catalog documentation for the setting.
- **It explains the non-obvious.** Why this value and not the neighbouring one; which
  scope and why; what breaks if you get it wrong. The most valuable comments in this
  repo are the ones recording a trap someone hit.
- **It is one concern per file.** A profile for OneDrive, a profile for Defender. Not
  a profile called `MiscSettings`.

## File conventions

Place the file in the directory matching its audience:

| Directory | For |
|---|---|
| `Assigned/` | Individually-assigned 1:1 devices |
| `Shared/` | Shared, lab, kiosk, multi-user devices |
| `System/` | Security, Defender, certificates, OS-wide policy |
| `Apps/` | Preferences for a specific application |

Name the file after the `displayName`, in PascalCase, with a `.yaml` extension.

Open with a reference comment, then the metadata block, then the body:

```yaml
# Reference: https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-<area>

displayName: "ExampleProfile"
identifier: "com.example.winadmins.ExampleProfile"
description: "One sentence saying what this profile does and why."
category: System
version: 2026.01.01

applicability:
  osEditions:
    - "Windows 11 Enterprise"
  minVersion: "22H2"

omaSettings:
  - name: "Example Setting"
    dataType: "String"
    omaUri: "./Device/Vendor/MSFT/Policy/Config/Example/ExampleSetting"
    value: "example"
```

`identifier` stays in the `com.example.winadmins.*` namespace so the whole library
reads consistently. `version` is a date stamp — bump it when you change the file.
Neither is read by the pipelines; both are for the reader.

## Before you open the PR

- [ ] The file parses:
      `Get-Content -Raw <file> | ConvertFrom-Yaml` returns the shape you expect.
- [ ] `displayName` does not collide with an existing sample:
      `grep -h '^displayName:' */*.yaml | sort | uniq -d` is empty.
- [ ] Exactly one body shape — `omaSettings`, `settingsCatalog`, or `windowsUpdate` —
      is present.
- [ ] Every OMA-URI scope segment matches the CSP's documented scope.
- [ ] Every `dataType` matches the documented type.
- [ ] Every Settings Catalog `definitionId` and choice option came from a Graph lookup
      or a portal round trip.
- [ ] Every sanitization rule above holds, in the file **and** in the commit message.
- [ ] The setting was verified on a real device.

A pre-commit hook that catches the parse and duplicate cases:

```bash
#!/bin/sh
set -e
for f in $(git diff --cached --name-only --diff-filter=ACM | grep '\.yaml$'); do
  python -c "import sys,yaml;yaml.safe_load(open(sys.argv[1]))" "$f"
done
git diff --cached --name-only --diff-filter=ACM | grep '\.yaml$' | xargs -r grep -h '^displayName:' | sort | uniq -d | grep . && exit 1
exit 0
```

Save it as `.git/hooks/pre-commit` and make it executable. It exits non-zero on a
parse failure or a duplicate display name in the staged set.

## Improving an existing sample

Corrections are more valuable than additions. If a sample has a wrong scope, a
misspelled `dataType`, an ADMX element id that does not exist, or a
`definitionId` Microsoft has since retired, fix it and say in the PR how you
verified. Bump `version`. Leave a comment recording what was wrong, so the next
person does not re-introduce it.
