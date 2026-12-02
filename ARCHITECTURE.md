# Technical Architecture & Implementation Guide — Agent Identity Foundations (APEX013)

> Back to Executive Overview: **[`README.md`](./README.md)**

This document provides the deep-dive architectural design, runtime protocol flows, code refactoring analysis, IAM governance matrix, and end-to-end reproduction guide for migrating multi-runtime Google ADK agents from hardcoded `.env` credentials to **Agent Identity Auth Manager**.

---

## Table of Contents

1. [Core Architectural Concepts](#1-core-architectural-concepts)
2. [Detailed Runtime Workflows](#2-detailed-runtime-workflows)
   - [2.1 GitHub Specialist Agent (Agent Runtime + MCP + API-Key Provider)](#21-github-specialist-agent-agent-runtime--mcp--api-key-provider)
   - [2.2 Salesforce Specialist Agent (Cloud Run + Function Tool + 2LO Provider)](#22-salesforce-specialist-agent-cloud-run--function-tool--2lo-provider)
3. [Code Refactoring Deep Dive](#3-code-refactoring-deep-dive)
   - [3.1 GitHub Agent (`agents/github-agent/`)](#31-github-agent-agentsgithub-agent)
   - [3.2 Salesforce Agent (`agents/salesforce-agent/`)](#32-salesforce-agent-agentssalesforce-agent)
4. [IAM, APIs & Security Governance Matrix](#4-iam-apis--security-governance-matrix)
5. [Step-by-Step Implementation Guide](#5-step-by-step-implementation-guide)
   - [Task 1: Prepare Environment & Enable APIs](#task-1-prepare-environment--enable-apis)
   - [Task 2: Create the GitHub API-Key Auth Provider](#task-2-create-the-github-api-key-auth-provider)
   - [Task 3: Refactor, Deploy & Authorize the GitHub Agent](#task-3-refactor-deploy--authorize-the-github-agent)
   - [Task 4: Create the Salesforce 2-Legged OAuth (2LO) Auth Provider](#task-4-create-the-salesforce-2-legged-oauth-2lo-auth-provider)
   - [Task 5: Refactor, Redeploy & Authorize the Salesforce Agent](#task-5-refactor-redeploy--authorize-the-salesforce-agent)
   - [Appendix: Verify Supporting Grants & Troubleshooting](#appendix-verify-supporting-grants--troubleshooting)

---

## 1. Core Architectural Concepts

Securing enterprise AI agents requires separating two concerns that are often conflated when secrets are placed in `.env` files:

### 1.1 Agent Identity (*Who the Agent Is*)
Each deployed agent workload authenticates to Google Cloud using a non-exportable, platform-managed cryptographic identity rather than a static secret:

- **Vertex AI Agent Runtime (`github-agent`):** Enabling `identityType: AGENT_IDENTITY` on a `ReasoningEngine` provisions a dedicated federated **SPIFFE principal** scoped to that exact engine instance:
  ```text
  principal://agents.global.org-<ORGANIZATION_ID>.system.id.goog/resources/aiplatform/projects/<PROJECT_NUMBER>/locations/<REGION>/reasoningEngines/<ENGINE_ID>
  ```
  Unlike a shared project-wide service account, this SPIFFE principal cannot be reused by any other reasoning engine in the project.
- **Cloud Run (`salesforce-agent`):** A Cloud Run service authenticates through the metadata server via **Application Default Credentials (ADC)** as its attached Google Cloud service account:
  ```text
  serviceAccount:<SERVICE_ACCOUNT_EMAIL>
  ```

### 1.2 Auth Manager (*What the Agent Is Allowed to Read*)
**Agent Identity Auth Manager** (`agentidentity.googleapis.com`) acts as a Google-managed credentials vault and OAuth token broker:

- **Auth Providers:** Store external credentials once in regional `authProviders` resources:
  - **API-Key Auth Provider:** Stores static bearer/API tokens (used here for the hosted GitHub MCP server).
  - **2-Legged OAuth (2LO) Auth Provider:** Stores OAuth 2.0 `client_id`, `client_secret`, and `token_url` for machine-to-machine `client_credentials` grants (used here for Salesforce REST/SOSL APIs). Auth Manager performs the token exchange and refreshes tokens automatically.
  - **3-Legged OAuth (3LO) Auth Provider:** Supports user-delegated authorization code + PKCE flows when acting on behalf of an end user.
- **IAM-Enforced Access Control:** Every auth provider has its own IAM policy. Only principals granted **Agent Identity User** (`roles/agentidentity.user`) on a specific auth provider can resolve credentials from it. Revoking the IAM binding immediately cuts off access without redeploying the agent.

### 1.3 Identity & IAM Trust Boundary

```mermaid
flowchart LR
    subgraph Workloads["Compute Workloads (us-central1)"]
        RE["ReasoningEngine: github-agent-v2"]
        CR["Cloud Run: salesforce-agent"]
    end

    subgraph IdentityPlane["Google Cloud Workload Identity Plane"]
        SPIFFE["Federated SPIFFE Principal (agents.global.org-ORG_ID.system.id.goog)"]
        STS["Security Token Service (sts.googleapis.com)"]
        ADC["Cloud Run Metadata Server (serviceAccount:SF_SA)"]
        RE --> SPIFFE --> STS
        CR --> ADC
    end

    subgraph IAMPlane["Resource-Level IAM Policy"]
        IAM1["Binding: roles/agentidentity.user (github-mcp-auth-provider)"]
        IAM2["Binding: roles/agentidentity.user (salesforce-2lo-auth-provider)"]
        STS --> IAM1
        ADC --> IAM2
    end

    subgraph VaultPlane["Agent Identity Auth Manager"]
        P1["AuthProvider: github-mcp-auth-provider (Stored GitHub PAT)"]
        P2["AuthProvider: salesforce-2lo-auth-provider (Stored Client ID + Secret)"]
        IAM1 -->|"Authorized"| P1
        IAM2 -->|"Authorized"| P2
    end

    classDef workload fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef idplane fill:#FEFCE8,stroke:#CA8A04,stroke-width:2px,color:#713F12
    classDef iamplane fill:#FFF7ED,stroke:#EA580C,stroke-width:2px,color:#7C2D12
    classDef vaultplane fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B

    class RE,CR workload
    class SPIFFE,STS,ADC idplane
    class IAM1,IAM2 iamplane
    class P1,P2 vaultplane
```

---

## 2. Detailed Runtime Workflows

At runtime, **Google ADK** (`google-adk[gcp,agent-identity]`) bridges the agent's platform identity with Auth Manager. Depending on whether the external tool is a **remote MCP server** or a **native Python function tool**, ADK delivers the resolved credential in one of two ways:

| Tool Architecture | ADK Wrapper | How the Resolved Token Reaches Outbound Calls |
| :--- | :--- | :--- |
| **Remote MCP Server** (`github-agent`) | `McpToolset(..., auth_scheme=GcpAuthProviderScheme(...), header_provider=...)` | MCP tool schemas are remote, so ADK cannot inject a Python parameter. Instead, `header_provider(readonly_ctx)` reads the resolved `AuthCredential` before each HTTP request and returns `{"Authorization": "Bearer <token>"}`. |
| **Python Function Tool** (`salesforce-agent`) | `AuthenticatedFunctionTool(func=..., auth_config=AuthConfig(...))` | ADK intercepts the model's tool call, resolves the 2LO provider, and injects `credential: AuthCredential` directly as a Python function argument (invisible to the LLM). |

---

### 2.1 GitHub Specialist Agent (Agent Runtime + MCP + API-Key Provider)

```mermaid
sequenceDiagram
    autonumber
    participant Client as "A2A Client / Root Agent"
    participant Agent as "github_agent (Agent Runtime)"
    participant ADK as "ADK CredentialManager & McpToolset"
    participant AM as "Auth Manager (github-mcp-auth-provider)"
    participant MCP as "GitHub MCP Server (api.githubcopilot.com)"

    rect rgb(239, 246, 255)
        Note over Agent,ADK: Module Import: CredentialManager.register_auth_provider(GcpAuthProvider())
        Note over Agent,ADK: Scheme: GcpAuthProviderScheme(name=GITHUB_AUTH_PROVIDER_URI)
    end

    Client->>Agent: POST /a2a/agent (JSON-RPC: "List all my open GitHub issues")
    Agent->>ADK: Gemini selects MCP tool (search_issues / list_issues)

    rect rgb(236, 253, 245)
        ADK->>AM: Resolve github-mcp-auth-provider (SPIFFE Workload Identity + STS)
        AM->>AM: Check IAM: roles/agentidentity.user on SPIFFE principal
        AM-->>ADK: AuthCredential (API key in http.credentials / additional_headers)
    end

    rect rgb(245, 243, 255)
        ADK->>Agent: Call github_header_provider(readonly_ctx)
        Agent-->>ADK: Return {"Authorization": "Bearer <token>"}
        ADK->>MCP: Streamable HTTP POST + Authorization Bearer Header
        MCP-->>ADK: JSON MCP Tool Result (Repositories & Issues)
    end

    ADK-->>Agent: Structured tool output
    Agent-->>Client: Synthesized A2A Artifact Response
```

---

### 2.2 Salesforce Specialist Agent (Cloud Run + Function Tool + 2LO Provider)

```mermaid
sequenceDiagram
    autonumber
    participant Client as "A2A Client / Root Agent"
    participant Agent as "salesforce_agent (Cloud Run)"
    participant Tool as "ADK AuthenticatedFunctionTool"
    participant AM as "Auth Manager (salesforce-2lo-auth-provider)"
    participant SFOAuth as "Salesforce Token Endpoint (/services/oauth2/token)"
    participant Fn as "search_salesforce(query, credential)"
    participant SFAPI as "Salesforce REST / SOSL API"

    rect rgb(239, 246, 255)
        Note over Agent,Tool: Module Import: CredentialManager.register_auth_provider(GcpAuthProvider())
        Note over Agent,Tool: AuthConfig(auth_scheme=GcpAuthProviderScheme(name=SALESFORCE_AUTH_PROVIDER_URI))
    end

    Client->>Agent: POST /a2a/app (JSON-RPC: "Search for ADRs about timeouts")
    Agent->>Tool: Gemini invokes search_salesforce(query="timeouts ADR")

    rect rgb(236, 253, 245)
        Tool->>AM: Resolve salesforce-2lo-auth-provider (Cloud Run SA via ADC)
        AM->>AM: Check IAM: roles/agentidentity.user on Service Account
        AM->>SFOAuth: POST grant_type=client_credentials (client_id + client_secret)
        SFOAuth-->>AM: OAuth2 access_token (cached & auto-refreshed by Auth Manager)
        AM-->>Tool: AuthCredential (oauth2.access_token)
    end

    rect rgb(245, 243, 255)
        Note over Tool,Fn: Function Tool Pattern: ADK injects AuthCredential as hidden Python argument
        Tool->>Fn: Call search_salesforce(query, credential=AuthCredential)
        Fn->>SFAPI: GET /services/data/v62.0/search?q=FIND {...} (Bearer <access_token>)
        SFAPI-->>Fn: Matching ContentVersion records
        Fn->>SFAPI: GET /sobjects/ContentVersion/{id}/VersionData (top 5 hits)
        SFAPI-->>Fn: File bytes (.docx / .pdf / .md) -> 1500-char text excerpt
    end

    Fn-->>Agent: {"status": "success", "data": [{"name", "url", "snippet"}]}
    Agent-->>Client: Synthesized A2A Response citing Salesforce Files & snippets
```

---

## 3. Code Refactoring Deep Dive

### 3.1 GitHub Agent (`agents/github-agent/`)

| File | Before (Hardcoded Secret) | After (Auth Manager Integration) |
| :--- | :--- | :--- |
| `agents/github-agent/.env` | Stored `GITHUB_PERSONAL_ACCESS_TOKEN=ghp_...` | Stores only `GITHUB_AUTH_PROVIDER_URI=projects/<PROJECT_ID>/locations/<LOCATION>/authProviders/github-mcp-auth-provider` |
| `agents/github-agent/agent/agent.py` | Read `os.environ["GITHUB_PERSONAL_ACCESS_TOKEN"]` and hardcoded `headers={"Authorization": f"Bearer {GITHUB_TOKEN}"}` inside `StreamableHTTPConnectionParams`. | Registers `CredentialManager.register_auth_provider(GcpAuthProvider())`, binds `GcpAuthProviderScheme(name=GITHUB_AUTH_PROVIDER_URI)`, and attaches `header_provider=github_header_provider` on `McpToolset`. |
| `agents/github-agent/agent/main.py` | Plain FastAPI server building A2A routes dynamically. | Unchanged: uses ADK's `AgentCardBuilder` at `@app.on_event("startup")` to register `/a2a/agent` dynamically. |
| `agents/github-agent/deploy_with_identity.sh` | Single-step `agents-cli deploy` without workload identity. | Two-phase REST deployment: provisions `ReasoningEngine` with `identityType: AGENT_IDENTITY` first, grants baseline IAM roles to the SPIFFE principal, then `PATCH`es source code without touching `identityType`. |

#### Two-Phase Agent Runtime Provisioning Flow (`deploy_with_identity.sh`)

```mermaid
flowchart LR
    S1["Phase 1: POST /reasoningEngines (spec.identityType = AGENT_IDENTITY only)"]
    S2["Phase 2: Bind Baseline Project IAM Roles to Provisioned SPIFFE Principal"]
    S3["Phase 3: PATCH /reasoningEngines/{id} (Upload Source Archive, Exclude identityType)"]
    S4["Phase 4: Bind roles/agentidentity.user on github-mcp-auth-provider"]

    S1 -->|"Provisions SPIFFE ID"| S2 -->|"IAM Ready"| S3 -->|"Container Healthy"| S4

    classDef step fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef final fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B
    class S1,S2,S3 step
    class S4 final
```

**Key Engineering Details (`github-agent`):**
1. **Closure Binding in `github_mcp_toolset()`:** Inside `agent/agent.py`, `github_header_provider` inspects `toolset.get_auth_config()` to retrieve the credential resolved by ADK. Assigning `toolset = McpToolset(...)` to the enclosing scope variable before returning ensures `toolset` is non-`None` when `github_header_provider` executes at request time.
2. **Dynamic A2A Card Construction (`main.py`):** Rather than using `adk api_server --a2a` (whose static-agent-card loader path can raise an `UnboundLocalError` and skip A2A route registration), `main.py` invokes `AgentCardBuilder` dynamically during FastAPI startup—matching `agents-cli`'s internal pattern.
3. **Why Two-Phase Deployment (`deploy_with_identity.sh`):** Combining `identityType: "AGENT_IDENTITY"` creation and inline source deployment in a single `ReasoningEngine` API call causes Vertex AI Agent Runtime to fail startup (`failed to start and cannot serve traffic`). Splitting provisioning (Phase 1) from code upload (Phase 3, with `updateMask` excluding `identityType`) allows the SPIFFE identity pool and baseline IAM bindings to propagate cleanly before container startup.

---

### 3.2 Salesforce Agent (`agents/salesforce-agent/`)

| File | Before (Self-Managed OAuth + Secret Env Vars) | After (Auth Manager 2LO Integration) |
| :--- | :--- | :--- |
| `agents/salesforce-agent/.env` | Stored `SALESFORCE_CLIENT_ID` and `SALESFORCE_CLIENT_SECRET` alongside `SALESFORCE_DOMAIN`. | Removes client ID & secret completely; retains `SALESFORCE_DOMAIN` and adds `SALESFORCE_AUTH_PROVIDER_URI`. |
| `agents/salesforce-agent/app/tools.py` | Maintained manual `_authenticate_and_cache()`, session-state TTL cache (`salesforce_app_token`), and HTTP `401` retry logic. | Registers `GcpAuthProvider()`, defines `AuthConfig(auth_scheme=GcpAuthProviderScheme(...))`, accepts `credential: AuthCredential` in `search_salesforce()`, extracts the token via `_extract_token(credential)`, and returns `AuthenticatedFunctionTool`. |
| `agents/salesforce-agent/app/salesforce_client.py` | Accepted `client_id` & `client_secret` in `__init__()`, implemented `authenticate()` against `/services/oauth2/token`, and passed `instance_url` per call. | Deletes `authenticate()`, `client_id`, and `client_secret`; derives `self.instance_url = f"https://{self.domain}"` from `SALESFORCE_DOMAIN` in `__init__()`. |
| `agents/salesforce-agent/app/agent.py` | Read `SALESFORCE_CLIENT_ID` and `SALESFORCE_CLIENT_SECRET` from `os.environ` at startup. | Instantiates credential-free `SalesforceClient(domain=SALESFORCE_DOMAIN)` and passes it to `build_search_salesforce()`. |
| `agents/salesforce-agent/pyproject.toml` | Depended on `google-adk[gcp]>=2.0.0,<3.0.0`. | Adds the `agent-identity` extra: `google-adk[gcp,agent-identity]>=2.0.0,<3.0.0` (installing `google-cloud-agentidentitycredentials`). |

**Key Engineering Details (`salesforce-agent`):**
1. **Why `SALESFORCE_DOMAIN` Remains in `.env`:** Raw Salesforce OAuth token responses include a custom `instance_url` property alongside `access_token`. Because Auth Manager normalizes OAuth responses into standard `AuthCredential` objects (exposing `access_token` without vendor-specific fields), `SalesforceClient` derives `self.instance_url = f"https://{self.domain}"` directly from the org's Enhanced My Domain host (`SALESFORCE_DOMAIN`), which is non-secret configuration.
2. **Import-Order Resilience:** Calling `load_dotenv()` in `app/tools.py` prior to `os.environ["SALESFORCE_AUTH_PROVIDER_URI"]` guarantees local test/CLI imports succeed even when `app.tools` is imported before `app.agent` runs `load_dotenv()`.

---

## 4. IAM, APIs & Security Governance Matrix

### 4.1 Required Google Cloud APIs

| Service Endpoint | Purpose |
| :--- | :--- |
| `agentidentity.googleapis.com` | Core Agent Identity & Auth Manager control plane (`authProviders`). |
| `agentidentitycredentials.googleapis.com` | Data-plane credential resolution API called by `GcpAuthProvider` at tool-call time. |
| `sts.googleapis.com` | Security Token Service for SPIFFE federated workload identity token exchange. |
| `iam.googleapis.com` & `iamcredentials.googleapis.com` | IAM policy evaluation and service account credential minting. |
| `aiplatform.googleapis.com` | Vertex AI Gemini model inference and Agent Runtime (`ReasoningEngine`) hosting. |
| `run.googleapis.com`, `cloudbuild.googleapis.com`, `artifactregistry.googleapis.com` | Building and serving the containerized `salesforce-agent` on Cloud Run. |
| `logging.googleapis.com` & `cloudtrace.googleapis.com` | Cloud Logging and OpenTelemetry distributed trace export. |

### 4.2 Least-Privilege IAM Bindings

| Target Resource | Principal (`--member`) | Role (`--role`) | Purpose |
| :--- | :--- | :--- | :--- |
| Auth Provider: `github-mcp-auth-provider` | `principal://agents.global.org-<ORGANIZATION_ID>.system.id.goog/resources/aiplatform/projects/<PROJECT_NUMBER>/locations/<REGION>/reasoningEngines/<ENGINE_ID>` | `roles/agentidentity.user` | Allows `github-agent-v2` to read the GitHub MCP API key at tool-call time. |
| Auth Provider: `salesforce-2lo-auth-provider` | `serviceAccount:<SF_CLOUD_RUN_SA>` | `roles/agentidentity.user` | Allows `salesforce-agent` on Cloud Run to fetch 2LO Salesforce access tokens. |
| Both Auth Providers *(dev/test only)* | `user:<USER_EMAIL>` | `roles/agentidentity.user` | Permits local developer testing with user ADC credentials. |
| Project: `<PROJECT_ID>` | Both Agent Identities (`principal://...` and `serviceAccount:...`) | `roles/serviceusage.serviceUsageConsumer` | Required to invoke the `agentidentitycredentials.googleapis.com` API. |
| Project: `<PROJECT_ID>` | Both Agent Identities (`principal://...` and `serviceAccount:...`) | `roles/aiplatform.user`, `roles/logging.logWriter`, `roles/cloudtrace.agent` | Permits Gemini model calls and OpenTelemetry log/trace export. |

---

## 5. Step-by-Step Implementation Guide

### Prerequisites
Before starting, have the following ready:
- A Google Cloud project with `roles/agentidentity.admin` and `roles/resourcemanager.projectIamAdmin` (or `Owner`).
- **GitHub Personal Access Token (classic)** with `repo` and `read:org` scopes.
- **Salesforce Connected App** configured for the **OAuth 2.0 Client Credentials Flow** (with a Run-As user granted read access to Salesforce Files):
  - **My Domain Host** (e.g., `<YOUR_ORG>.develop.my.salesforce.com`, without `https://`)
  - **Consumer Key** (`client_id`)
  - **Consumer Secret** (`client_secret`)
- Python 3.11+, [`uv`](https://docs.astral.sh/uv/), `gcloud` (with `alpha` components), and `google-agents-cli` (`>=1.0.0`).

---

### Task 1: Prepare Environment & Enable APIs

1. Authenticate with `gcloud`, configure project/region variables, and resolve your project number and organization ID:
   ```bash
   gcloud auth login
   gcloud auth application-default login

   export PROJECT_ID="<PROJECT_ID>"
   export LOCATION="us-central1"
   export REGION="us-central1"

   gcloud config set project "${PROJECT_ID}"
   export PROJECT_NUMBER=$(gcloud projects describe "${PROJECT_ID}" --format='value(projectNumber)')
   export ORGANIZATION_ID=$(gcloud projects get-ancestors "${PROJECT_ID}" --format=json | jq -r '.[] | select(.type=="organization") | .id')

   echo "Project: ${PROJECT_ID} (${PROJECT_NUMBER}), Org: ${ORGANIZATION_ID}, Location: ${LOCATION}"
   ```

2. Clone this repository and verify `agents-cli` is on your `PATH`:
   ```bash
   git clone https://github.com/aishwariyakk/gcp-agent-identity-foundations.git
   cd gcp-agent-identity-foundations
   export PATH="$HOME/.local/bin:$PATH"
   agents-cli info
   ```

3. Enable all required Agent Identity, STS, IAM, and Vertex AI APIs:
   ```bash
   gcloud services enable \
     iam.googleapis.com \
     agentidentity.googleapis.com \
     aiplatform.googleapis.com \
     agentidentitycredentials.googleapis.com \
     iamcredentials.googleapis.com \
     sts.googleapis.com \
     --project="${PROJECT_ID}"
   ```

---

### Task 2: Create the GitHub API-Key Auth Provider

1. Read your GitHub Personal Access Token into a shell variable without recording it in shell history:
   ```bash
   read -rs GITHUB_PAT && echo
   ```

2. Create the `github-mcp-auth-provider` API-key resource in Agent Identity Auth Manager:
   ```bash
   gcloud alpha agent-identity auth-providers create github-mcp-auth-provider \
     --project="${PROJECT_ID}" \
     --location="${LOCATION}" \
     --api-key="${GITHUB_PAT}"
   unset GITHUB_PAT
   ```

3. Confirm the auth provider state is `ENABLED` and export its URI:
   ```bash
   gcloud alpha agent-identity auth-providers list \
     --project="${PROJECT_ID}" \
     --location="${LOCATION}"

   export GITHUB_AUTH_PROVIDER_URI="projects/${PROJECT_ID}/locations/${LOCATION}/authProviders/github-mcp-auth-provider"
   ```

---

### Task 3: Refactor, Deploy & Authorize the GitHub Agent

1. Populate `agents/github-agent/.env` from `.env.example` (containing **no** PAT):
   ```bash
   cd agents/github-agent
   cat << EOF > .env
   GOOGLE_CLOUD_PROJECT=${PROJECT_ID}
   GOOGLE_CLOUD_LOCATION=global
   GOOGLE_GENAI_USE_VERTEXAI=True
   MODEL=gemini-3.5-flash
   GITHUB_MCP_URL=https://api.githubcopilot.com/mcp/
   GITHUB_AUTH_PROVIDER_URI=${GITHUB_AUTH_PROVIDER_URI}
   EOF
   ```

2. Review `agents/github-agent/agent/agent.py`, which registers `GcpAuthProvider`, binds `GcpAuthProviderScheme(name=GITHUB_AUTH_PROVIDER_URI)`, and configures `McpToolset` with `github_header_provider`.

3. Deploy `github-agent-v2` to Vertex AI Agent Runtime with Agent Identity enabled:
   ```bash
   chmod +x ./deploy_with_identity.sh
   REGION="${REGION}" \
     A2A_APP_NAME="agent" \
     AUTH_PROVIDER_NAME="github-mcp-auth-provider" \
     DISPLAY_NAME="github-agent-v2" \
     ./deploy_with_identity.sh
   ```

4. Capture the `Effective identity` and `Reasoning Engine ID` printed by the script:
   ```bash
   export GITHUB_AGENT_IDENTITY="principal://<EFFECTIVE_IDENTITY_FROM_OUTPUT>"
   export GITHUB_ENGINE_ID="<REASONING_ENGINE_ID_FROM_OUTPUT>"
   export GITHUB_AGENT_URL="https://${REGION}-aiplatform.googleapis.com/v1/projects/${PROJECT_NUMBER}/locations/${REGION}/reasoningEngines/${GITHUB_ENGINE_ID}"
   ```

5. Grant the agent's SPIFFE principal (and optionally your developer user account) `roles/agentidentity.user` on `github-mcp-auth-provider`:
   ```bash
   gcloud alpha agent-identity auth-providers add-iam-policy-binding github-mcp-auth-provider \
     --project="${PROJECT_ID}" \
     --location="${LOCATION}" \
     --role="roles/agentidentity.user" \
     --member="${GITHUB_AGENT_IDENTITY}"

   # Optional: allow local testing with your user identity
   gcloud alpha agent-identity auth-providers add-iam-policy-binding github-mcp-auth-provider \
     --project="${PROJECT_ID}" \
     --location="${LOCATION}" \
     --role="roles/agentidentity.user" \
     --member="user:<USER_EMAIL>"
   ```

6. Test the deployed agent over the A2A protocol:
   ```bash
   agents-cli run \
     --url "${GITHUB_AGENT_URL}" \
     --mode a2a \
     --app-name agent \
     "List all my open GitHub issues"
   ```
   *(Note: `--app-name agent` matches `APP_NAME = "agent"` in `agent/main.py` and bypasses local manifest lookup.)*

---

### Task 4: Create the Salesforce 2-Legged OAuth (2LO) Auth Provider

1. Set your Salesforce Connected App parameters safely in your shell:
   ```bash
   export SF_DOMAIN="<SALESFORCE_DOMAIN>"   # e.g., your-org.develop.my.salesforce.com
   export SF_CLIENT_ID="<SALESFORCE_CONSUMER_KEY>"
   read -rs SF_CLIENT_SECRET && echo
   ```

2. Create the 2-legged OAuth provider (`salesforce-2lo-auth-provider`) in Auth Manager:
   ```bash
   gcloud alpha agent-identity auth-providers create salesforce-2lo-auth-provider \
     --project="${PROJECT_ID}" \
     --location="${LOCATION}" \
     --two-legged-oauth-client-id="${SF_CLIENT_ID}" \
     --two-legged-oauth-client-secret="${SF_CLIENT_SECRET}" \
     --two-legged-oauth-token-url="https://${SF_DOMAIN}/services/oauth2/token"
   unset SF_CLIENT_ID SF_CLIENT_SECRET
   ```

3. Confirm both auth providers report `state: ENABLED`:
   ```bash
   gcloud alpha agent-identity auth-providers list \
     --project="${PROJECT_ID}" \
     --location="${LOCATION}"

   export SALESFORCE_AUTH_PROVIDER_URI="projects/${PROJECT_ID}/locations/${LOCATION}/authProviders/salesforce-2lo-auth-provider"
   ```

---

### Task 5: Refactor, Redeploy & Authorize the Salesforce Agent

1. Configure `agents/salesforce-agent/.env` with **no** consumer key or secret:
   ```bash
   cd ../salesforce-agent
   cat << EOF > .env
   GOOGLE_CLOUD_PROJECT=${PROJECT_ID}
   GOOGLE_CLOUD_LOCATION=global
   GOOGLE_GENAI_USE_VERTEXAI=True
   MODEL=gemini-3.5-flash
   SALESFORCE_DOMAIN=${SF_DOMAIN}
   SALESFORCE_AUTH_PROVIDER_URI=${SALESFORCE_AUTH_PROVIDER_URI}
   EOF
   ```

2. Refresh the `uv` lockfile (ensuring `google-adk[gcp,agent-identity]` is locked) and deploy to Cloud Run:
   ```bash
   uv lock

   agents-cli deploy \
     --project "${PROJECT_ID}" \
     --region "${REGION}" \
     --no-confirm-project \
     --max-instances 4 \
     --update-env-vars "$(grep -v '^#' .env | grep -v '^$' | grep -v '^GOOGLE_CLOUD_PROJECT' | paste -sd,)"
   ```
   *(Tip: `--max-instances 4` bounds peak regional memory allocation to `16Gi` at `4Gi`/instance, staying comfortably within standard `32Gi` regional Cloud Run quotas.)*

3. Remove any legacy secret environment variables from earlier revisions and disable IAP if testing directly via CLI identity tokens:
   ```bash
   gcloud run services update salesforce-agent \
     --region="${REGION}" \
     --no-iap \
     --remove-env-vars=SALESFORCE_CLIENT_ID,SALESFORCE_CLIENT_SECRET
   ```

4. Resolve the Cloud Run service account and grant it `roles/agentidentity.user` on `salesforce-2lo-auth-provider` (plus `roles/serviceusage.serviceUsageConsumer` on the project):
   ```bash
   export SF_SA=$(gcloud run services describe salesforce-agent \
     --region "${REGION}" \
     --format='value(spec.template.spec.serviceAccountName)')

   gcloud alpha agent-identity auth-providers add-iam-policy-binding salesforce-2lo-auth-provider \
     --project="${PROJECT_ID}" \
     --location="${LOCATION}" \
     --role="roles/agentidentity.user" \
     --member="serviceAccount:${SF_SA}"

   gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
     --member="serviceAccount:${SF_SA}" \
     --role="roles/serviceusage.serviceUsageConsumer" \
     --condition=None

   # Optional: allow local testing with your user identity
   gcloud alpha agent-identity auth-providers add-iam-policy-binding salesforce-2lo-auth-provider \
     --project="${PROJECT_ID}" \
     --location="${LOCATION}" \
     --role="roles/agentidentity.user" \
     --member="user:<USER_EMAIL>"
   ```

5. Test the Cloud Run Salesforce specialist agent end-to-end over A2A:
   ```bash
   export SF_URL=$(gcloud run services describe salesforce-agent \
     --region "${REGION}" \
     --format='value(status.url)')

   agents-cli run \
     --url "${SF_URL}" \
     --mode a2a \
     "Search for any architecture decision records about timeouts."
   ```
   The agent resolves a fresh 2LO token from Auth Manager using `SF_SA`, queries Salesforce Files via SOSL, downloads the top `.docx`/`.pdf` versions, and cites matching documents (e.g., `ADR-014: Async I/O & Timeout Standards` and `Policy: Database Connection Pooling & Limits`).

---

### Appendix: Verify Supporting Grants & Troubleshooting

#### Verify Model & Telemetry IAM Roles
Confirm both agent identities hold `roles/aiplatform.user`, `roles/logging.logWriter`, and `roles/cloudtrace.agent`:

```bash
# GitHub Agent Runtime SPIFFE Principal
gcloud projects get-iam-policy "${PROJECT_ID}" \
  --flatten="bindings[].members" \
  --filter="bindings.members:${GITHUB_AGENT_IDENTITY}" \
  --format="value(bindings.role)"

# Salesforce Cloud Run Service Account
gcloud projects get-iam-policy "${PROJECT_ID}" \
  --flatten="bindings[].members" \
  --filter="bindings.members:serviceAccount:${SF_SA}" \
  --format="value(bindings.role)"
```

#### Common Troubleshooting Scenarios
- **IAM Propagation Delay (`403 PERMISSION_DENIED` on first call):** Newly added bindings on `authProviders` take 60–120 seconds to propagate globally. Wait 1–2 minutes and retry `agents-cli run`.
- **Empty Answer or `CONNECTOR_AUTH_TOKEN_EXCHANGE_ERROR` (`salesforce-agent`):** Auth Manager exchanges the 2LO credential *before* `search_salesforce()` executes. Inspect Cloud Run logs for `CONNECTOR_AUTH_TOKEN_EXCHANGE_ERROR` and verify:
  1. `--two-legged-oauth-token-url` uses `https://<SALESFORCE_DOMAIN>/services/oauth2/token` (no double `https://`).
  2. The Connected App has **Enable Client Credentials Flow** checked and a valid **Run-As User** assigned with **Query All Files** permission.
- **Service Usage Error Calling Auth Manager:** Ensure the calling identity (`GITHUB_AGENT_IDENTITY` or `serviceAccount:${SF_SA}`) has `roles/serviceusage.serviceUsageConsumer` on `<PROJECT_ID>`.
- **Identity-Aware Proxy (IAP) Blocking CLI Calls:** IAP intercepts bearer identity tokens sent by `agents-cli run`. Use `--no-iap` for CLI A2A testing; in production browser-facing deployments, re-enable `--iap` and route callers through an IAP-authorized OAuth client.
