# Pipelines

Two reference pipelines ship in `api-examples/`. Both do the same job — read profile
YAML, reconcile Intune against it over Microsoft Graph, then reconcile assignments —
and both authenticate with workload identity federation, so neither stores a client
secret.

| | Azure DevOps | GitHub Actions |
|---|---|---|
| File | `api-examples/azdevops/microsoft-graph-intune-entra.yml` | `api-examples/github/microsoft-graph-intune-entra.yml` |
| Size | ~3,900 lines | ~200 lines |
| Completeness | All stages implemented | OMA-URI push implemented end to end; Store apps and assignments are annotated skeletons |
| Auth | `AzurePowerShell@5` / `AzureCLI@2` against an Azure service connection | `azure/login@v2` with an OIDC federated credential |
| Token | `Get-AzAccessToken -ResourceUrl https://graph.microsoft.com` or `DefaultAzureCredential` | `az account get-access-token --resource https://graph.microsoft.com` |
| Runner | `windows-latest` | `ubuntu-latest` |

Treat the Azure DevOps file as the reference implementation and the Actions file as
the porting guide. The Actions file's own comments point back at it for the bodies it
does not build.

## Azure DevOps stages

```text
detectManifestChanges
        │
        ├──────────────┬─────────────────────┬──────────────────────┬────────────────────┐
        ▼              ▼                     ▼                      ▼                    ▼
  pushProfiles   pushSettingsCatalog   pushWindowsUpdate   manageMicrosoftStoreApps  syncGroupMembership
   (OMA-URI)         Profiles              Profiles             (WinGet apps)         (Entra membership)
        │              │                     │                      │                    │
        └──────────────┴─────────────────────┴──────────────────────┴────────────────────┘
                                             ▼
                                     manageAssignments
```

| Stage | Job | What it does |
|---|---|---|
| `detectManifestChanges` | `detectChanges` | Works out whether manifests changed, or whether a manual run targeted specific devices or a manifest path. Sets `ManifestsChanged`, `ChangedManifestPaths`, `TargetedMode`, `TargetSerials`. |
| `pushProfiles` | `syncProfiles` | Loads every YAML with `omaSettings` and no `settingsCatalog`; deletes orphaned custom profiles; creates or patches the rest. |
| `pushSettingsCatalogProfiles` | `syncSettingsCatalogProfiles` | Loads every YAML with `settingsCatalog`; de-duplicates by name; deletes orphans; creates or delete-and-recreates the rest. |
| `pushWindowsUpdateProfiles` | `syncWindowsUpdateProfiles` | Loads every YAML with `windowsUpdate.type`; upserts a ring, feature update profile, or hotpatch policy. No deletion. |
| `manageMicrosoftStoreApps` | `syncStoreApps` | Resolves app names from manifests through an in-pipeline WinGet mapping table; de-duplicates; creates missing `winGetApp` objects. Never updates an existing one. |
| `syncGroupMembership` | `syncGroups` | Reconciles Entra device group membership from a device inventory CSV. Only runs when manifests changed. |
| `manageAssignments` | `assignmentMgmt` | Python. Resolves manifests to group names, then reconciles assignments on profiles, catalog policies, apps, feature update profiles and hotpatch policies. |

`manageAssignments` depends on all five preceding stages and runs when none of them
*failed* — a skipped stage does not block it.

Each push stage runs its own change detection and its own token acquisition; the
stages share no state beyond the pipeline variables set in `detectManifestChanges`.
Helper functions are duplicated in each stage's inline script because each
PowerShell task is a separate scope.

## Triggers

The Azure DevOps pipeline triggers on pushes to `main` touching:

```text
profiles/**
deployment/manifests/**
```

The GitHub Actions workflow triggers on pushes to `main` touching:

```text
Assigned/**
Shared/**
System/**
Apps/**
deployment/manifests/**
```

Note the difference. The Azure DevOps sample reads profiles from a single `profiles/`
directory (`$(Build.SourcesDirectory)\profiles`, recursively), while this repo lays
its samples out as `Assigned/`, `Shared/`, `System/` and `Apps/`. If you adopt the
Azure DevOps pipeline verbatim, either move your YAML under `profiles/` or change
`$ProfilesPath` and `$ProfilesCatalogPath` — otherwise the stage finds no local
profiles. The directory structure is otherwise irrelevant: both loaders recurse and
the folder a file sits in carries no meaning to the pipeline.

`deployment/manifests/` and `deployment/enroll/computers.csv` are inputs the pipeline
expects but which this samples repo does not ship — assignments and group membership
are driven from them. See [Assignments](Assignments).

### Manual runs

The Azure DevOps pipeline exposes four parameters:

| Parameter | Type | Default | Effect |
|---|---|---|---|
| `forceFullRun` | boolean | false | Skip change detection; process every profile and manifest. |
| `targetSerials` | string | blank | Comma-separated device serials. Looked up in `computers.csv` to derive the manifests, and the group sync queries Graph for fresh object ids rather than trusting the inventory CSV. |
| `targetManifest` | string | blank | A single manifest path, e.g. `Assigned/Staff/IT`. |
| `applyManagedExclusions` | boolean | false | Actually write `managed_uninstalls`-derived exclusions. Off means log the plan only. |

The GitHub workflow exposes `workflow_dispatch` with a single `forceFullRun` boolean.

## Change detection

Both push stages try three ways to find a comparison base, in order:

1. Query the Azure DevOps build API for the last **successful** build of this
   definition, and diff against its `sourceVersion` — but only if that commit exists
   in the shallow clone.
2. `git diff --name-only HEAD~10 HEAD`, which catches batched pushes.
3. `git diff --name-only HEAD~1 HEAD`.

If all three fail, the stage processes **all** profiles. Changed files are filtered to
`profiles/*.yaml`, excluding `profiles/Apps/*`, then matched to loaded profiles by
**base file name** — not by path. Two files with the same base name in different
directories are indistinguishable to this matcher and both will be processed when
either changes.

The Windows Update stage has no change detection at all; it processes every matching
YAML on every run.

The GitHub workflow uses a plain `git diff --name-only HEAD~1 HEAD` with
`fetch-depth: 2`, filtered to the four profile directories.

## Idempotency and the display-name hazard

**Re-running updates in place. It does not create duplicates** — provided your
`displayName` values are unique.

Matching is by display name, everywhere, in every stage:

| Stage | How it finds the existing object |
|---|---|
| OMA-URI push | Lists all `deviceConfigurations` plus all `configurationPolicies`, then matches where `displayName` **or** `name` equals the YAML `displayName`; takes the first. |
| Settings Catalog push | `GET configurationPolicies?$filter=name eq '<displayName>'`, takes the first. |
| Windows Update push | Lists the endpoint's objects, filters client-side on `displayName`, takes the first. |
| Store apps | Matches `packageIdentifier` first, falls back to `displayName`. The only stage that prefers a stable key. |
| Assignments | Builds a name → object map and looks up by profile display name; resolves groups with `GET /groups?$filter=displayName eq '<name>'`, first match. |

Nothing is matched by Graph object id, and nothing is matched by the YAML
`identifier`. The consequences:

- **Duplicate display names are ambiguous.** "Takes the first" is whatever order
  Graph returned. Two objects with the same name means the pipeline updates one at
  random and leaves the other stale — or, in the OMA-URI stage, deletes it as an
  orphan on a later run. Both push stages contain de-duplication code precisely
  because this happens: the Settings Catalog stage keeps the most recently modified
  policy of each name and deletes the rest, and the app stage does the same by
  `createdDateTime`.
- **Renaming a profile is a delete plus a create.** Change `displayName` and the old
  Intune object no longer matches any YAML file, so the orphan sweep deletes it,
  while a new object is created under the new name with no assignments until the
  assignment stage runs and the manifests name it.
- **The OMA-URI matcher matches across both object types.** It checks the combined
  list of custom profiles and catalog policies, so a custom profile named the same as
  a Settings Catalog policy can be matched against the wrong one.
- **Group names must be unique too.** Group resolution takes the first result of a
  `displayName` filter with no tie-break.

Keep display names unique across the tenant, treat them as immutable, and — if you
must rename — rename the YAML and the manifests in the same commit and expect a brief
window with no policy applied.

### The sync hash

Both push stages avoid pointless writes. Before a `PATCH` (custom profile) or a
delete-and-recreate (catalog policy), the stage:

1. Builds a canonical, key-sorted JSON representation of what it would send —
   normalized settings, arrays sorted by `omaUri` or `definitionId` so ordering does
   not matter.
2. SHA-256 hashes it.
3. `GET`s the live object and looks for a `[cimian-sync-hash:<hex>]` marker in its
   description.
4. Skips the write entirely if the markers match.
5. Otherwise writes, stamping the new marker into the description.

The marker is appended to your `description` on a new line, so the description you see
in the Intune console is your text plus a hash line. Do not edit it by hand; editing
it forces a rewrite on the next run.

The reason this exists is not API politeness. Every write bumps the object's version,
which invalidates each assigned device's last evaluation and forces a re-check on the
next MDM poll. For user-scope policies that re-check needs a live sign-in, so devices
that cannot do one silently — expired MDM certificates, Entra-registered rather than
joined — get stuck reporting "pending" indefinitely. Rewriting unchanged policies on
every run keeps that cohort permanently pending.

## Deletion: the repo is authoritative

Both profile push stages delete Intune objects that have no matching YAML.

| Stage | What it deletes | Protection |
|---|---|---|
| OMA-URI | Any `windows10CustomConfiguration` whose display name is not the `displayName` of a repo YAML with `omaSettings` | An exact-match `$ExcludeFromDeletion` array in the stage script |
| Settings Catalog | Any `configurationPolicy` whose name is not the `displayName` of a repo YAML with `settingsCatalog` | `$ExcludeFromDeletion`, supporting exact names and trailing-wildcard patterns such as `Local Admins -*` |

The Settings Catalog stage runs its orphan sweep **even when it finds no local YAML
at all**. Point it at the wrong directory and it will delete every Settings Catalog
policy in the tenant that is not on the exclusion list. This is the single most
destructive behaviour in the sample, and the first thing to neuter while you are
still evaluating: comment out the delete loops, or add your existing policy names to
`$ExcludeFromDeletion`, until you trust the path configuration.

Two stages do **not** delete. The Windows Update stage only upserts. The assignment
stage deliberately leaves Feature Update and Hotpatch profiles it does not recognise
alone — its comment is explicit that portal-created profiles should be removed by a
human, not silently de-assigned.

The assignment stage does clear assignments: a profile or app that exists in Intune
but is referenced by no manifest has its assignments emptied. That is not a delete,
but it does stop the policy applying anywhere.

## Validation and dry-run support

Be clear about what exists:

- **There is no schema validator in this repo.** No JSON Schema, no linter, no test
  suite, no pre-commit hook. A malformed profile is caught when a pipeline stage
  tries to use it.
- **There is no global dry-run switch.** Neither pipeline has a `--whatif` mode. A
  run writes to your tenant.
- **The one real dry-run is `applyManagedExclusions`.** With it false (the default),
  the assignment stage computes every `managed_uninstalls`-derived exclusion, logs
  `EXCLUDE <group> from profile '<name>'` for each, and writes none of them. Turn it
  on only after reading that plan.
- **Bad YAML is skipped, not failed.** Both loaders wrap the parse in a try/catch and
  emit `Skipping invalid YAML file: <path>`. The pipeline goes green. Watch for that
  warning — a profile that silently vanishes from the load set is also a profile the
  orphan sweep will delete from Intune.
- **Settings Catalog conversion does throw.** Missing `definitionId`, a missing
  `valueType` on `simple`/`collection`, a missing `value` on `choice`, missing
  `children`, or an unknown `kind` all raise — but the exception is caught per profile
  and logged as `Failed to process Settings Catalog profile '<name>'`, and the loop
  continues. The stage still exits zero.
- **The OMA-URI stage swallows sync errors the same way**, logging
  `Failed to sync profile '<name>'` and continuing.

The practical consequence: a green run does not mean every profile shipped. Read the
log. [Validating A Profile](Validating-A-Profile) covers the pre-flight checks worth
doing locally, and the [Contributing A Sample](Contributing-A-Sample) page has a
parse-check snippet you can run as a pre-commit hook.

## Reliability details worth copying

- **Throttling.** The PowerShell `Do-HttpRequest` helper retries `429`, `503` and
  `504`, honouring `Retry-After` and otherwise backing off exponentially, capped at
  60 seconds.
- **Paging.** Every list call follows `@odata.nextLink` to exhaustion. Do not copy a
  single-page `GET` into your own port.
- **SecureString tokens.** `Az.Accounts` 5.x returns `Get-AzAccessToken -Token` as a
  `SecureString`. Sent as-is it produces `InvalidAuthenticationToken` / `IDX14102`
  from Graph. The sample converts it back to plaintext before building the header.
- **Directory replication lag.** A just-created group can 404 on read for a few
  seconds; the group sync retries once after a 3-second wait before treating the
  group as empty.
- **Re-fetch after write.** Both push stages re-list all objects after each profile so
  newly created objects have ids on the next iteration. Correct, but O(n) list calls
  — expect slow runs on a large tenant.

## Porting to another CI system

The pieces you need are small. Everything else in the Azure DevOps file is plumbing.

1. A workload-identity login that yields a Graph bearer token for an app with the
   four permissions on [Graph Permissions](Graph-Permissions).
2. A YAML parser (`powershell-yaml` in PowerShell, `pyyaml` in Python).
3. The body builders: `windows10CustomConfiguration` for `omaSettings`,
   `deviceManagementConfigurationPolicy` plus setting instances for
   `settingsCatalog`.
4. Create-or-update by display name, ideally with the sync-hash skip.
5. Assignment reconciliation through the `/assign` action.

The GitHub Actions sample is exactly that skeleton for step 1 through 4 in the
OMA-URI case, and is the shortest thing to read if you are porting.
