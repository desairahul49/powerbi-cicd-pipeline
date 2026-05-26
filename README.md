# ⚡ Power BI CI/CD Pipeline

> **Deploy Power BI reports automatically from Azure DevOps to Power BI Premium workspaces — no manual uploads, no pbi-tools, no Power BI Desktop on the build agent.**

[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-Pipeline-0078D7?logo=azure-devops&logoColor=white)](https://azure.microsoft.com/en-us/products/devops)
[![Power BI](https://img.shields.io/badge/Power%20BI-Premium-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![Microsoft Fabric](https://img.shields.io/badge/Microsoft-Fabric%20API-742774?logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/fabric/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 🤔 Why This Exists

If you work with Power BI in a team, you've probably lived this story:

- Reports saved as `.pbix` — a binary file that git can't diff
- Deployments done manually — someone screen-sharing and clicking through workspaces
- "Which version is in production?" — nobody knows for sure
- A wrong report published to prod — because there was no approval gate

This pipeline solves all of that. Reports are stored as `.pbip` (Power BI Project format) — a folder of human-readable JSON files that git can track, diff, and review like any other code. Deployments are fully automated via the **Microsoft FabricPS-PBIP** module using the Fabric REST API.

---

## 🏗️ How It Works

![Pipeline Flow](docs/images/pipeline_flow.png)

| Branch | Deploys To | Approval |
|---|---|---|
| `develop` | Dev workspace | ❌ Automatic |
| `main` | Production workspace | ✅ Manual gate |

**Flow:**
```
Commit .pbip files → Push to branch → Pipeline triggers →
FabricPS-PBIP authenticates → Reports deployed to workspace →
(Production: waits for manual approval first)
```

---

## ✅ Prerequisites

Before you begin, make sure you have:

- [ ] Power BI **Premium or Fabric capacity** workspace (Free/Pro not supported by Fabric API)
- [ ] Azure AD **Service Principal** with client secret
- [ ] **Azure DevOps** project with Pipelines enabled
- [ ] Power BI reports saved in **`.pbip` format** (not `.pbix`)

---

## 🚀 Quick Start

### Step 1 — Fork & Clone this repo

```bash
git clone https://github.com/desairahul49/powerbi-cicd-pipeline.git
cd powerbi-cicd-pipeline
```

### Step 2 — Set up your Service Principal

1. Register an app in **Azure AD (Entra ID)** and create a client secret
2. In **Fabric/Power BI Admin portal** enable both:
   ```
   Tenant settings → Allow service principals to use Power BI APIs → Enabled
   Tenant settings → Allow service principals to use Fabric APIs  → Enabled
   ```
3. Create an **Entra ID Security Group**, add your SP as a member, and assign the group in the settings above
4. Add the SP as **Member** in your Dev and Prod Power BI workspaces

### Step 3 — Create ADO Variable Groups

Go to **Pipelines → Library → + Variable group** and create two groups:

**`powerbi-dev`**
| Variable | Value |
|---|---|
| `DEV_APPLICATION_ID` | Your SP App (Client) ID |
| `DEV_CLIENT_SECRET` | Your SP Client Secret ⚠️ mark as secret |
| `TENANT_ID` | Your Azure AD Tenant ID |

**`powerbi-prod`**
| Variable | Value |
|---|---|
| `PROD_APPLICATION_ID` | Your SP App (Client) ID |
| `PROD_CLIENT_SECRET` | Your SP Client Secret ⚠️ mark as secret |
| `TENANT_ID` | Your Azure AD Tenant ID |

### Step 4 — Create ADO Environment with Approval Gate

1. Go to **Pipelines → Environments → New environment**
2. Name it: `PROD`
3. Click into it → **Approvals & checks → + → Approvals** → add your approvers

### Step 5 — Configure your workspace IDs

Update `pipelines/powerbi-pipeline.yml` with your workspace IDs:

```yaml
# In Deploy_Dev stage
$result = Import-FabricItems `
  -workspaceId "YOUR-DEV-WORKSPACE-ID" `   # ← update this
  -path        $sourcePath

# In Deploy_Prod stage
$result = Import-FabricItems `
  -workspaceId "YOUR-PROD-WORKSPACE-ID" `  # ← update this
  -path        $sourcePath
```

> 💡 **Find your workspace ID:** Open your workspace in Power BI → the GUID in the URL is your workspace ID:
> `app.powerbi.com/groups/{workspace-id}/...`

### Step 6 — Configure datasets and parameters (optional)

If you need to update dataset parameters after deployment, edit the config CSVs:

**`pipelines/config/datasets.csv`** — one row per dataset per environment:
```csv
environment,datasetName,workspaceId
dev,My Sales Report Dataset,your-dev-workspace-id
prod,My Sales Report Dataset,your-prod-workspace-id
```

**`pipelines/config/parameters.csv`** — one row per parameter per dataset:
```csv
environment,datasetName,paramName,paramValue
dev,My Sales Report Dataset,p_Server,dev-server.azuredatabricks.net
dev,My Sales Report Dataset,p_Database,my_dev_db
prod,My Sales Report Dataset,p_Server,prod-server.azuredatabricks.net
prod,My Sales Report Dataset,p_Database,my_prod_db
```

> Each dataset can have a different number of parameters — just add as many rows as needed.

### Step 7 — Add your Power BI reports

Save your reports from Power BI Desktop in `.pbip` format and place them in the `powerbi/` folder:

```
powerbi/
  SalesReport/
    SalesReport.pbip
    SalesReport.Report/
    SalesReport.Dataset/
```

> ⚠️ Each report must be in its own subfolder. Do not place `.pbip` files directly in the `powerbi/` root.

### Step 8 — Register the pipeline in ADO

1. Go to **Pipelines → New pipeline → Azure Repos Git**
2. Select your repository
3. Choose **Existing Azure Pipelines YAML file**
4. Path: `/pipelines/powerbi-pipeline.yml`
5. On first run, **authorize** the variable groups when prompted

### Step 9 — Commit and push

```bash
git checkout -b develop
git add .
git commit -m "feat: add Power BI reports and pipeline config"
git push origin develop
```

The pipeline will trigger automatically and deploy to Dev. 🎉

---

## 📁 Repository Structure

![Repo Structure](docs/images/repo_structure.png)

```
powerbi-cicd-pipeline/
  pipelines/
    powerbi-pipeline.yml          ← main pipeline (configure this)
    templates/
      powerbi-deploy.yml          ← reusable template (do not modify)
    config/
      datasets.csv                ← dataset names and workspace IDs
      parameters.csv              ← dataset parameters per environment
  powerbi/
    <YourReport>/                 ← one folder per .pbip report
  docs/
    images/                       ← pipeline diagrams
  .gitignore                      ← excludes .abf cache and .pbix files
```

---

## 🔧 How the Config CSVs Work

The pipeline reads both CSVs at runtime using PowerShell's `Import-Csv`. No pipeline changes needed when you add new datasets or parameters — just add rows to the CSV.

```powershell
# Pipeline reads CSV and loops through each dataset
$envDatasets = Import-Csv "pipelines/config/datasets.csv" |
  Where-Object { $_.environment -eq $environment }

foreach ($ds in $envDatasets) {
  # Takes ownership → updates parameters
  # Each dataset gets its own parameter set from parameters.csv
}
```

---

## 🛠️ Troubleshooting

| Error | Fix |
|---|---|
| `401 Unauthorized` | Check all three: Fabric API tenant setting enabled, SP in security group, SP is Member (not Contributor) in workspace |
| `Variable group could not be found` | Go to Pipelines → Library → authorize the variable group |
| `Stage skipped due to condition` | Use `refs/heads/develop` not just `develop` in branch conditions |
| `No .pbip items found` | Ensure `.pbip` files are in subfolders under `powerbi/` and committed |
| `Multiple items have the same name` | Rename the `.Dataset` folder to `ReportName - Dataset.Dataset` to distinguish report from dataset |
| `Token generation failed` | Verify `TENANT_ID`, `APPLICATION_ID` and `CLIENT_SECRET` in your variable group |

---

## 🧱 Built With

| Tool | Purpose |
|---|---|
| [FabricPS-PBIP](https://github.com/microsoft/Analysis-Services/tree/master/pbidevmode/fabricps-pbip) | Microsoft's official module for deploying .pbip via Fabric REST API |
| [Az.Accounts](https://learn.microsoft.com/en-us/powershell/module/az.accounts) | Azure authentication PowerShell module |
| [Power BI REST API](https://learn.microsoft.com/en-us/rest/api/power-bi/) | Dataset takeover and parameter updates |
| Azure DevOps Pipelines | CI/CD orchestration |

---

## 🤝 Contributing

Found a bug or have an improvement? PRs are welcome!

1. Fork the repo
2. Create a branch: `git checkout -b feat/your-feature`
3. Commit your changes
4. Open a Pull Request

---

## 📄 License

MIT — free to use, modify, and share.

---

<p align="center">If this saved you time, give it a ⭐ — it helps others find it!</p>
