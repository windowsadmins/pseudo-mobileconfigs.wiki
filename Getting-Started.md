# Getting Started

This repo is a library, not an installable tool. There is nothing to build and nothing
to run against your machine. You take a sample, adapt it, and wire it into a pipeline
in a repo you control.

## What you need

| | |
|---|---|
| An Intune tenant | With permission to create an Entra app registration and admin-consent application permissions |
| A CI system | Azure DevOps or GitHub Actions; both samples use workload identity federation |
| A test group | One or two devices, so a bad profile does not reach the fleet |
| Locally | `git`, and PowerShell 7 with `powershell-yaml` for parse checks |

## Repo layout

```text
Assigned/        profiles for individually-assigned (1:1) devices
Shared/          profiles for shared / lab / multi-user devices
System/          system-wide security, Defender, certificates, OS policy
Apps/            app-specific preference profiles
api-examples/
  azdevops/microsoft-graph-intune-entra.yml    the reference pipeline
  github/microsoft-graph-intune-entra.yml      the porting skeleton
```

The four profile directories are for human navigation only. Neither pipeline attaches
meaning to the folder a file sits in — both recurse a configured root and branch on
the YAML's body keys. The Azure DevOps sample reads from `profiles/`, so adopting it
verbatim means either moving your YAML under `profiles/` or changing `$ProfilesPath`
and `$ProfilesCatalogPath`.

## Adapting a sample

Pick one close to what you want. `Apps/CimianPrefs.yaml` is the smallest OMA-URI
example; `System/SecureBootCertUpdate.yaml` is the smallest Settings Catalog one.

```bash
git clone https://github.com/windowsadmins/pseudo-mobileconfigs.git
cp pseudo-mobileconfigs/Apps/CimianPrefs.yaml myrepo/profiles/AppPrefs.yaml
```

Then, in order:

1. **`displayName`** — this is the Intune object name and the key everything matches
   on. Make it unique across your tenant and treat it as immutable.
2. **`identifier`** — your own reverse-DNS namespace. Documentation only, but keep it
   consistent.
3. **`example.com` hostnames** — replace all of them.
4. **`REPLACE_WITH_…` values** — secrets, certificates, tenant ids. Nothing ships
   until every one is gone.
5. **The OMA-URI paths or `definitionId`s** — verify each one against the CSP or
   catalog reference for the Windows edition you target. Do not skip this;
   [Validating A Profile](Validating-A-Profile) is the procedure.

Confirm it parses and shows the shape you expect:

```powershell
Import-Module powershell-yaml
$y = Get-Content -Raw .\myrepo\profiles\AppPrefs.yaml | ConvertFrom-Yaml
$y.displayName
$y.omaSettings | Format-Table name, dataType, omaUri
```

## First end-to-end run

Do this against a test group, and neuter the destructive path first.

**1. Register the app.** Create an Entra app registration, add the four application
permissions from [Graph Permissions](Graph-Permissions), and admin-consent them.

**2. Set up federation.** Add a federated credential for your repository and branch —
no client secret. The exact steps for both CI systems are on
[Graph Permissions](Graph-Permissions#authentication-workload-identity-federation).

**3. Disable the orphan sweep.** Before the first run, comment out the delete loops in
the push stages, or add every existing profile name in your tenant to
`$ExcludeFromDeletion`. Both push stages treat the repo as authoritative and will
delete Intune objects that have no matching YAML — including everything that predates
your adoption of this pattern. Turn deletion back on once your repo genuinely
describes your tenant.

**4. Point the pipeline at your profiles.** Set `$ProfilesPath` and
`$ProfilesCatalogPath`, and set the trigger paths to match.

**5. Push one profile.** Commit a single file and let the run fire, or trigger
manually with `forceFullRun`. Read the log; a green run is not proof that the profile
shipped. Look for:

```text
Created new profile: <displayName>
Patched existing profile: <displayName>
Skipping PATCH (no change): <displayName>
Skipping invalid YAML file: <path>
Failed to sync profile '<displayName>'
```

**6. Confirm the object exists.**

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/v1.0/deviceManagement/deviceConfigurations?\$filter=displayName eq 'AppPrefs'"
```

**7. Assign it.** Either build the manifest tree the assignment stage expects — see
[Assignments](Assignments) — or, for a first test, assign by hand in the console. Note
that the assignment stage *clears* assignments on any profile no manifest references,
so a hand-made assignment will be removed once you enable that stage.

**8. Prove it on a device.** Force an MDM sync and verify the effect, not the status.
[Validating A Profile](Validating-A-Profile#level-3--prove-it-on-a-real-device) covers
`mdmdiagnosticstool.exe`, the MDM event log, and the policy manager registry tree.

## A safe adoption order

Bringing an existing tenant under this pattern all at once means the first run
deletes everything you have not yet described in YAML. Stage it:

| Step | State |
|---|---|
| 1 | Pipeline runs with deletion disabled and no assignment stage. Profiles are created and updated only. |
| 2 | Every existing profile you intend to keep is exported to YAML — the portal round trip in [Validating A Profile](Validating-A-Profile#level-2--build-it-once-in-the-portal-and-read-it-back) is the way to get them accurately. |
| 3 | A run with deletion still disabled reports no unexpected differences. |
| 4 | Deletion enabled, with an exclusion list covering anything owned by another pipeline or by hand. |
| 5 | Assignment stage enabled, after you have confirmed the manifest tree produces the group names you expect — run it once with `applyManagedExclusions` off and read the plan. |

## What this practice buys you

The same things keeping `.mobileconfig` files in git buys on macOS: review before a
change reaches devices, a diff explaining what changed and why, a revert path, and a
tenant you can rebuild from a repo. The costs are real too — an extra indirection
between you and the console, display-name coupling, and a pipeline that will happily
delete anything you forget to describe.
