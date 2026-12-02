# salesforce-agent

Salesforce specialist **A2A sub-agent**. It searches an organization's **document
library** — other teams' architecture decision records (ADRs) and org-wide
engineering policies uploaded as **Salesforce Files** — via the **Salesforce
REST/SOSL Search API**, authenticating with an app-only **2-legged OAuth
(client-credentials)** flow (no interactive user consent). Salesforce full-text
indexes uploaded `.docx`/`.pdf`/`.pptx` content; the agent downloads the top hits
and extracts a text excerpt around the query. Deployed to **Cloud Run** and
consumed by the root Code Assist agent over A2A.

Generated with `agents-cli` version `0.6.1`.

## Configuration

Copy `.env.example` to `.env` and fill in:

| Variable | Purpose |
| --- | --- |
| `GOOGLE_CLOUD_PROJECT` | GCP project for Vertex AI / logging. |
| `MODEL` | Gemini model id (e.g. `gemini-3.5-flash`). |
| `GOOGLE_CLOUD_LOCATION` | Vertex location for model calls. Use `global` — these Gemini models are served from the global endpoint. |
| `SALESFORCE_DOMAIN` | Org My Domain host, no scheme (e.g. `<YOUR_ORG>.my.salesforce.com`). Used to derive the REST API base URL. |
| `SALESFORCE_AUTH_PROVIDER_URI` | Full resource name of the Agent Identity Auth Manager 2LO auth provider (`projects/<PROJECT_ID>/locations/<LOCATION>/authProviders/salesforce-2lo-auth-provider`). |
| `SALESFORCE_API_VERSION` | *(Optional)* REST API version for `/services/data/vXX.X/` (default `v62.0`). |

> **Zero-secret authentication:** The Connected App Consumer Key and Secret are stored centrally in **Agent Identity Auth Manager** (`salesforce-2lo-auth-provider`), never in `.env` or container configuration. At runtime, the Cloud Run service account resolves a fresh 2-legged OAuth access token via `AuthenticatedFunctionTool`. Enable the OAuth **client-credentials** flow on the Salesforce Connected App with a **Run-As user** granted **Query All Files** + **View All Data** (or access to the target Library).

At deploy time, pass only non-secret configuration variables:

```bash
agents-cli deploy --update-env-vars \
  SALESFORCE_DOMAIN=<SALESFORCE_DOMAIN>,SALESFORCE_AUTH_PROVIDER_URI=projects/<PROJECT_ID>/locations/<LOCATION>/authProviders/salesforce-2lo-auth-provider
```

## Populating the document library

The agent searches **Salesforce Files**, so upload the corpus (the ADR/policy
documents) to the org: App Launcher > **Files** > **Upload Files** (drag-and-drop
the `.docx`). The Run-As user must be able to read them (grant **Query All Files**,
or add the user to the files' Library).

Salesforce's file search index lags **~15 minutes** before uploads are findable via
SOSL (a `SELECT COUNT() FROM ContentVersion` SOQL query confirms they exist
immediately).

## Result snippets

SOSL returns matching files but no content snippet, so the top hits are enriched:
the agent downloads each file's `VersionData` and builds a **~1500-char excerpt**
around the matched query term. `.docx`/`.pdf`/`.txt`/`.md` are supported (via
`python-docx` / `pypdf`); other types return an empty snippet (the title still
helps).

## Long-term memory (Vertex AI Memory Bank)

The agent ships with long-term-memory code (`PreloadMemoryTool` +
`add_session_to_memory`). Provision a Memory Bank and set `MEMORY_BANK_ID`:

```bash
uv run python scripts/create_memory_bank.py   # prints MEMORY_BANK_ID
```

Without `MEMORY_BANK_ID` it runs as a standalone search agent (in-memory service,
no recall across conversations). Memory Bank uses a regional endpoint, so keep
`MEMORY_BANK_LOCATION=us-central1` even though the model stays on `global`.

## A2A integration (consumed by code-assistant)

This agent's A2A card is served at:

```
{CLOUD_RUN_BASE_URL}/a2a/app/.well-known/agent-card.json
```

The root **code-assistant** agent connects to it exactly like its other ADK
sub-agents (see `agents/code-assistant/app/agent.py`). Set a
`SALESFORCE_AGENT_URL` env var on code-assistant and add:

```python
SALESFORCE_AGENT_URL = os.environ["SALESFORCE_AGENT_URL"]  # {base}/a2a/app/.well-known/agent-card.json

salesforce_agent = RemoteA2aAgent(
    name="salesforce_agent",
    description="Searches other teams' ADRs and org-wide engineering policies in the Salesforce document library.",
    agent_card=SALESFORCE_AGENT_URL,
    use_legacy=False,  # ADK A2A extension, same as github_agent
)
```

Then include `salesforce_agent` among the root agent's sub-agents / tools.

## Project Structure

```
salesforce-agent/
├── app/         # Core agent code
│   ├── agent.py               # Main agent logic
│   ├── salesforce_client.py   # Credential-free SOSL Files search + text extract
│   ├── tools.py               # search_salesforce AuthenticatedFunctionTool (2LO via Auth Manager)
│   ├── fast_api_app.py        # FastAPI Backend server
│   └── app_utils/             # App utilities and helpers
├── scripts/
│   └── create_memory_bank.py  # Provision the Vertex AI Memory Bank
├── tests/                     # Unit and integration tests
└── pyproject.toml             # Project dependencies
```
