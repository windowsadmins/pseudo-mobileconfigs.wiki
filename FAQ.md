# FAQ

Written for someone who has kept `.mobileconfig` files in git and deployed them from
a pipeline, and is now doing the Windows equivalent.

### Is a "pseudo-mobileconfig" a real file format Windows understands?

No. It is a YAML description of an Intune object. Windows never sees the file. A
pipeline reads it and creates the corresponding object in Intune over Microsoft
Graph; the object is what reaches devices, over MDM. The name is an analogy to the
macOS practice, not a claim about a format.

### Why not just use `.mobileconfig`-style files on Windows?

Windows has no client-side profile file to hand a machine. Configuration lives
server-side in Intune and is delivered as CSP node operations over the MDM channel.
The nearest equivalent — a Provisioning Package (`.ppkg`) — applies at
provisioning time and is not a managed, revocable profile. So the pattern moves up a
level: keep the *desired object* in git, reconcile the tenant against it.

### Can I install one of these on a device to test, like `profiles install`?

No. There is no local install path. Testing means pushing to Intune and assigning to a
group of one, then forcing an MDM sync. The
[Validating A Profile](Validating-A-Profile) page is the closest thing to a fast
feedback loop this ecosystem offers, and it is slower than what you are used to.

### These profiles are not signed. Isn't that a downgrade?

It is a different trust model rather than a weaker one. A `.mobileconfig` is signed
because the file itself is the artifact and it travels. Here the file never leaves
your CI system — the trust boundary is the pipeline's federated identity and your
branch protection. What you lose is tamper-evidence on the artifact; what you keep is
a git history and an audited service principal.

### OMA-URI or Settings Catalog — which should I use?

Settings Catalog whenever the setting exists there. A wrong `definitionId` is rejected
at push time with a message; a wrong OMA-URI is accepted and fails silently on the
device. Use OMA-URI for what the catalog does not expose: certificates, AppLocker XML,
and vendor configuration written through `Policy/Config/Software/…`. Never model the
same setting in both — that is a guaranteed conflict.

### Why does my profile say Succeeded but nothing changed?

Almost always scope. `./Device/…` and `./User/…` are different CSP nodes, and pushing
a user-scope policy to the device node reports Success and does nothing. The Settings
Catalog has the same split as `device_…` and `user_…` definition id prefixes. Check
that first, every time. See
[Troubleshooting](Troubleshooting#the-profile-applies-to-nothing).

### Does re-running the pipeline create duplicates?

No — provided display names are unique. Every stage matches existing Intune objects by
display name and updates in place. But nothing matches by object id or by the YAML
`identifier`, so two objects with the same name make the match ambiguous: the pipeline
takes whichever Graph returned first. Both push stages contain de-duplication code
because this happens in practice. Keep display names unique and treat them as
immutable. See [Pipelines](Pipelines#idempotency-and-the-display-name-hazard).

### What happens if I delete a YAML file?

The next run deletes the corresponding profile from Intune. Both profile push stages
treat the repo as authoritative and sweep orphans. This is intentional and it is the
single most dangerous behaviour in the sample — the Settings Catalog stage runs its
sweep even when it finds zero local profiles, so a misconfigured path can delete every
catalog policy in the tenant that is not on the exclusion list. Neuter the delete loops
while you are evaluating.

### Is there a `--dry-run`?

Not globally. The only real dry-run is the `applyManagedExclusions` parameter, which
defaults to false and makes the assignment stage log every planned exclusion without
writing any. Everything else writes. There is also no schema validator, no linter and
no test suite in the repo — a malformed profile is discovered when a stage tries to
use it, and the stage logs a warning and exits zero.

### What is that `[cimian-sync-hash:...]` line in my profile's description?

The pipeline's change marker. Before writing, it hashes a canonical form of the
payload and compares it to the marker on the live object; identical means skip the
write. This is not just API politeness — every write bumps the object version and
forces every assigned device to re-evaluate, which strands devices that cannot
silently re-authenticate in a permanent "pending" state. Do not edit it by hand.

### How do assignments work? I don't see groups in the profile YAML.

Inclusions come from a manifest tree under `deployment/manifests/`, in a model
deliberately like Munki's: manifests include other manifests and list
`managed_profiles` by display name, and the group name is derived from the manifest's
path as `Devices-<path>-<segments>`. The only assignment key on a profile is
`assignmentExcludeGroups`, for carving a subtree out. See
[Assignments](Assignments).

### The manifest tree isn't in this repo. Where is it?

It is not shipped — this is a profile library, and the manifest tree and device
inventory CSV are environment-specific. [Assignments](Assignments) documents the
contract the pipeline expects of them so you can build your own.

### Which Graph permissions do I need, exactly?

Four application permissions, admin-consented:
`DeviceManagementConfiguration.ReadWrite.All`, `DeviceManagementApps.ReadWrite.All`,
`DeviceManagementServiceConfig.ReadWrite.All`, and `Group.Read.All`. The optional
group-membership stage needs more, because it writes groups and reads devices. Full
map on [Graph Permissions](Graph-Permissions).

### Do I need a client secret?

No, and you should not use one. Both samples use workload identity federation: the CI
system asserts its identity over OIDC, Entra trusts it via a federated credential, and
issues a short-lived token. Nothing is stored.

### What are `identifier`, `version`, `category` and `applicability` for, if the pipeline ignores them?

The reader. They are author metadata in the spirit of a tidy `PayloadIdentifier`.
Worth knowing: `applicability.osEditions` does **not** gate deployment. A profile
marked Enterprise-only is still pushed to Pro devices, where the CSP node does not
exist and the setting fails with an opaque code. Real edition gating needs an Intune
assignment filter, which neither sample configures.

### Can I run this against more than one tenant?

Nothing stops you — point a second pipeline with a second app registration at the same
repo. But display names are the primary key and they are per-tenant, so a profile that
must differ between tenants needs a different display name, which means a different
file. Overlaying environments is not a modelled concern here.

### Why does a Settings Catalog policy get a new object id every time I change it?

Because Settings Catalog settings cannot be updated in place through the API. The
stage deletes the policy and re-creates it with the same name. Anything referencing it
by id breaks; pipeline-managed assignments recover because they re-resolve by name on
the same run. The sync hash exists partly to make this happen as rarely as possible.
See [Settings Catalog Profiles](Settings-Catalog-Profiles#update-semantics).

### The GitHub Actions workflow looks incomplete.

It is, deliberately. It implements the OIDC login and the OMA-URI push end to end and
leaves annotated stubs for the Store apps and assignment stages, pointing at the Azure
DevOps file for the bodies. Read the Actions file to understand the shape and the
Azure DevOps file for the details.
