# Storage Copy Service — Setup Guide

## Azure Resources Required

```
Resource Group
├── Function App (Consumption or Premium plan)
│   └── System-Assigned Managed Identity  ← ENABLED
├── Storage Account (for Function App internals + Table Storage)
│   ├── Table: CopyJobs          ← job status & governance
│   └── Table: CopyBlobAudit     ← per-blob audit trail
├── Application Insights
├── App Service Plan (if Premium — needed for VNet)
└── Azure AD App Registration    ← for UI auth
```

---

## Step 1 — Enable Managed Identity on Function App

```bash
az functionapp identity assign \
  --name <YOUR_FUNCTION_APP> \
  --resource-group <YOUR_RG>
```

Note the `principalId` from the output.

---

## Step 2 — Grant Managed Identity Access to Storage Accounts

Run for **each** storage account (source and destination):

```bash
# Storage Blob Data Reader on source
az role assignment create \
  --assignee <PRINCIPAL_ID> \
  --role "Storage Blob Data Reader" \
  --scope /subscriptions/<SUB_ID>/resourceGroups/<RG>/providers/Microsoft.Storage/storageAccounts/<SOURCE_ACCOUNT>

# Storage Blob Data Contributor on destination
az role assignment create \
  --assignee <PRINCIPAL_ID> \
  --role "Storage Blob Data Contributor" \
  --scope /subscriptions/<SUB_ID>/resourceGroups/<RG>/providers/Microsoft.Storage/storageAccounts/<DEST_ACCOUNT>

# Storage Table Data Contributor on the job-tracking storage account
az role assignment create \
  --assignee <PRINCIPAL_ID> \
  --role "Storage Table Data Contributor" \
  --scope /subscriptions/<SUB_ID>/resourceGroups/<RG>/providers/Microsoft.Storage/storageAccounts/<TRACKING_ACCOUNT>
```

> For **cross-subscription** copies: run the source role assignment in the source subscription.

---

## Step 3 — Azure AD App Registration (for UI JWT auth)

```bash
az ad app create --display-name "StorageCopyAPI" \
  --identifier-uris "api://<YOUR_APP_ID>"

# Grant the Function App app role
az ad app update --id <APP_ID> \
  --set "api.oauth2PermissionScopes=[{\"id\":\"...\",\"adminConsentDisplayName\":\"Copy Blobs\",\"value\":\"Blobs.Copy\",\"isEnabled\":true}]"
```

---

## Step 4 — Application Settings (Function App)

Set these in Azure Portal → Function App → Configuration → Application Settings:

| Setting | Value |
|---|---|
| `AzureAd__TenantId` | Your Azure AD tenant ID |
| `AzureAd__ClientId` | App registration client ID |
| `AzureAd__Audience` | `api://<YOUR_APP_ID>` |
| `JobTracking__StorageAccountUri` | `https://<account>.table.core.windows.net` |
| `JobTracking__TableName` | `CopyJobs` |
| `Email__SendGridApiKey` | SendGrid API key (from Key Vault reference) |
| `Email__FromAddress` | `noreply@yourcompany.com` |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | From App Insights |

> **Security tip**: Store `Email__SendGridApiKey` in Azure Key Vault and reference it as:
> `@Microsoft.KeyVault(SecretUri=https://<vault>.vault.azure.net/secrets/SendGridKey/)`

---

## Step 5 — GitHub Actions Secrets

| Secret | Description |
|---|---|
| `AZURE_FUNCTIONAPP_NAME` | Your Function App name |
| `AZURE_CLIENT_ID` | Service principal client ID (for OIDC deploy) |
| `AZURE_TENANT_ID` | Azure AD tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription ID |

---

## Local Development

```bash
# Install Azure Functions Core Tools v4
npm install -g azure-functions-core-tools@4

# Start Azurite (local Table + Blob storage emulator)
docker run -p 10000:10000 -p 10001:10001 -p 10002:10002 \
  mcr.microsoft.com/azure-storage/azurite

# Run the function locally
cd StorageCopy.FunctionApp
func start
```

Local `local.settings.json` uses `"AzureWebJobsStorage": "UseDevelopmentStorage=true"` to connect to Azurite.

For local auth testing, you can temporarily bypass JWT by setting:
```
"AzureAd__TenantId": "bypass-for-local-dev"
```
and commenting out the middleware in `Program.cs`.

---

## API Endpoints

| Method | URL | Description |
|---|---|---|
| POST | `/api/copy` | Start a copy job → returns `{ jobId, statusUrl }` |
| GET | `/api/copy/{jobId}` | Poll job status + progress |
| GET | `/api/copy/{jobId}/audit` | Per-blob audit trail |
| GET | `/api/copy` | List all jobs |
| GET | `/api/copy?mine=true` | List my jobs |
| DELETE | `/api/copy/{jobId}/cancel` | Cancel a running job |

---

## Monitoring

- **Application Insights**: Live Metrics, Exceptions, Custom Events
- **Table Storage Explorer**: Browse `CopyJobs` and `CopyBlobAudit` tables
- **Durable Dashboard** (optional): Install [Durable Functions Monitor](https://github.com/microsoft/DurableFunctionsMonitor) VS Code extension
