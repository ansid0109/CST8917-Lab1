# CST8919 Lab 1: Auth0 Flask App

**Student Name**: Anoop Sidhu
**Student ID**: 040984994
**Course**: CST8917 Serverless Applications
**Semester**: Summer 2026

---
## Demo Video

🎥 [Watch Demo Video](https://youtu.be/yLiKxe5M_Ks)

---
**Project Overview**

This is a small Azure Functions (Python) project that provides a Text Analyzer API and stores analysis results in Cosmos DB.

**Prerequisites**
- Python 3.8+ installed
- Azure Functions Core Tools (`func`) installed
- Azurite (or an Azure Storage account) if running locally
- A Cosmos DB account (or connection details) if you want persistent storage

**Environment / Configuration**
- The project reads the following environment variables (used by `function_app.py`):
  - `COSMOS_ENDPOINT` — Cosmos DB endpoint URL
  - `COSMOS_KEY` — Cosmos DB primary key
  - `COSMOS_DATABASE_NAME` — Cosmos DB database name
  - `COSMOS_CONTAINER_NAME` — Cosmos DB container name

- For local development you can place values into `local.settings.json` under the `Values` section. Example values already present in `local.settings.json`:

```
{
  "IsEncrypted": false,
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "DATABASE_CONNECTION_STRING": "<optional>"
  }
}
```

Note: `local.settings.json` is not for production — use secure configuration in Azure for deployed apps.

**Run Locally**
1. Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Start Azurite (local storage emulator) if you don't have an Azure Storage account:

```bash
azurite --silent --location .azurite --debug .azurite/debug.log
```

4. Set Cosmos DB environment variables (export in your shell) or add them to `local.settings.json`:

```bash
export COSMOS_ENDPOINT="https://<your-account>.documents.azure.com:443/"
export COSMOS_KEY="<your-primary-key>"
export COSMOS_DATABASE_NAME="<database-name>"
export COSMOS_CONTAINER_NAME="<container-name>"
```

5. Start the Functions host:

```bash
func host start
```

**Example Requests**
- Analyze text (GET):

```bash
curl "http://localhost:7071/api/TextAnalyzer?text=Hello%20world"
```

- Analyze text (POST JSON):

```bash
curl -X POST http://localhost:7071/api/TextAnalyzer \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello world"}'
```

**Notes**
- The function uses Cosmos DB for storing analysis results. If Cosmos variables are not set the app will raise a KeyError on startup.
- For quick local testing without Cosmos DB you can stub or comment out the Cosmos client initialization in `function_app.py`.
