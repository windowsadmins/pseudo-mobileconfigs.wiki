# Graph Permissions

Both pipelines run as an Entra application identity and call Microsoft Graph directly.
No user is in the loop, so every permission is an **application** permission and each
one needs tenant admin consent.

## Required application permissions

| Permission | Type | Needed for |
|---|---|---|
| `DeviceManagementConfiguration.ReadWrite.All` | Application | Create, read, update and delete configuration profiles and policies |
| `DeviceManagementApps.ReadWrite.All` | Application | Create and assign Microsoft Store (WinGet) apps |
| `DeviceManagementServiceConfig.ReadWrite.All` | Application | Settings Catalog operations |
| `Group.Read.All` | Application | Resolve assignment target groups by display name |

These four are listed at the top of both pipeline files and are what the implemented
stages exercise.

`Group.Read.All` is read-only, and that is enough for the assignment stage, which only
looks groups up. The `syncGroupMembership` stage does more than read: it creates
groups that do not exist and adds and removes members. That requires write access to
groups — `Group.ReadWrite.All`, or a directory role such as Groups Administrator
scoped appropriately. If you adopt that stage, grant it deliberately; if you do not,
stay on `Group.Read.All` and keep group membership under something else's control.

## Least privilege

`ReadWrite.All` on device management is broad — it covers every configuration object
in the tenant, not just the ones this pipeline created. Graph has no narrower scope
for this work. Mitigate at other layers:

- **Scope tags.** Set `roleScopeTagIds` on Settings Catalog profiles and give the
  service principal an Intune role scoped to those tags, so its effective reach is
  smaller than its Graph scope.
- **Separate identities per environment.** A test tenant app and a production app,
  with the production federated credential bound to your protected branch only.
- **Protect the branch.** The pipeline's authority is whatever lands on `main`. Branch
  protection and required review are the real access control here.
- **Neuter the delete paths first.** Remember that
  `DeviceManagementConfiguration.ReadWrite.All` is what lets the orphan sweep delete
  policies this repo does not know about. See
  [Pipelines](Pipelines#deletion-the-repo-is-authoritative).

## Authentication: workload identity federation

Neither pipeline stores a client secret or certificate. Both use OIDC federation: the
CI system mints a short-lived token asserting the identity of the workflow, Entra
trusts that assertion via a federated credential, and issues a Graph token.

### GitHub Actions

Register an app, grant and consent the permissions, then add a federated credential
for the repository.

```text
Entra > App registrations > <your app> > Certificates & secrets > Federated credentials > Add
```

Use the GitHub Actions scenario and a subject matching the branch that is allowed to
deploy:

```text
repo:<org>/<repo>:ref:refs/heads/main
```

Store the identifiers as repository or environment **variables** — none of them is a
secret:

```text
AZURE_CLIENT_ID
AZURE_TENANT_ID
AZURE_SUBSCRIPTION_ID
```

The workflow needs the OIDC token permission:

```yaml
permissions:
  id-token: write
  contents: read
```

Login and token acquisition:

```yaml
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
```

```powershell
$token = az account get-access-token --resource https://graph.microsoft.com --query accessToken -o tsv
$headers = @{ Authorization = "Bearer $token"; 'Content-Type' = 'application/json' }
```

### Azure DevOps

The Azure DevOps sample authenticates through an Azure Resource Manager service
connection using workload identity federation. Create the service connection with the
workload identity federation credential type, then grant the Graph permissions to the
service principal it created.

Two task types appear, and they hand the token over differently.

`AzurePowerShell@5` runs `Connect-AzAccount` for you; the script asks Az for a Graph
token:

```powershell
$token = (Get-AzAccessToken -ResourceUrl "https://graph.microsoft.com").Token
if ($token -is [System.Security.SecureString]) {
    $token = [System.Net.NetworkCredential]::new('', $token).Password
}
```

The `SecureString` conversion is not optional on `Az.Accounts` 5.x. Sending the
`SecureString` object produces `InvalidAuthenticationToken` with `IDX14102`
("cannot decode header") from Graph, which reads like a broken app registration and
is not.

`AzureCLI@2` pre-authenticates `az`, and the inner Python picks that session up:

```python
from azure.identity import DefaultAzureCredential
credential = DefaultAzureCredential()
token = credential.get_token("https://graph.microsoft.com/.default")
```

The service connection name in the sample is a placeholder; change it to yours in
every task's `azureSubscription:` field. The sample also references a variable group
for pipeline secrets — the implemented Graph path does not read a client secret from
it, so you may not need one at all.

## Verifying the grant

Confirm the app can actually read Intune before you let it write. From a shell where
`az` is signed in as the pipeline identity:

```bash
az account get-access-token --resource https://graph.microsoft.com --query accessToken -o tsv
```

Use that token against a harmless endpoint:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://graph.microsoft.com/beta/deviceManagement/configurationPolicies?\$top=1"
```

| Response | Meaning |
|---|---|
| `200` with a `value` array | Permissions are consented and working |
| `403` `Forbidden` | Permission granted on the app but not admin-consented, or the wrong permission type (delegated instead of application) |
| `401` `InvalidAuthenticationToken` | Token is malformed — on Azure DevOps this is usually the `SecureString` problem above |
| `401` with a valid-looking token | Token acquired for the wrong audience; the resource must be `https://graph.microsoft.com` |

Consent takes effect on newly issued tokens. If you consent while a pipeline run is in
flight, the run keeps its old token and keeps failing; re-run it.

## Permission-to-endpoint map

Useful when a single stage 403s and you need to know which grant is missing.

| Endpoint | Permission |
|---|---|
| `deviceManagement/deviceConfigurations` | `DeviceManagementConfiguration.ReadWrite.All` |
| `deviceManagement/configurationPolicies` | `DeviceManagementConfiguration.ReadWrite.All` plus `DeviceManagementServiceConfig.ReadWrite.All` |
| `deviceManagement/configurationSettings` | `DeviceManagementConfiguration.Read.All` (covered by ReadWrite) |
| `deviceManagement/windowsFeatureUpdateProfiles` | `DeviceManagementConfiguration.ReadWrite.All` |
| `deviceManagement/windowsQualityUpdatePolicies` | `DeviceManagementConfiguration.ReadWrite.All` |
| `deviceAppManagement/mobileApps` | `DeviceManagementApps.ReadWrite.All` |
| `deviceManagement/managedDevices` | `DeviceManagementManagedDevices.Read.All` — needed only by the group membership stage |
| `groups` (read, filter by displayName) | `Group.Read.All` |
| `groups/{id}/members/$ref` (write) | `Group.ReadWrite.All` — group membership stage only |
| `devices` (read) | `Device.Read.All` or `Directory.Read.All` — group membership stage only |

The last four are outside the four-permission baseline because they belong to
`syncGroupMembership`, which is optional. The pipeline header lists the four that the
profile and assignment path needs.
