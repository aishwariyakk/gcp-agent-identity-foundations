# [FDE] Agent Identity Foundations (APEX013)

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Vertex AI Agent Engine](https://img.shields.io/badge/Vertex_AI-Agent_Runtime-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud_Run-Serverless-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Google ADK](https://img.shields.io/badge/Google_ADK-2.x-34A853?style=for-the-badge&logo=google&logoColor=white)
![Agent Identity](https://img.shields.io/badge/Agent_Identity-SPIFFE_%26_Auth_Manager-FBBC04?style=for-the-badge&logo=securityscorecard&logoColor=black)
![MCP](https://img.shields.io/badge/Protocol-MCP-8A2BE2?style=for-the-badge)
![A2A](https://img.shields.io/badge/Protocol-A2A-00ACC1?style=for-the-badge)

> **Enterprise Zero-Secret Multi-Agent Authentication on Google Cloud** — Migrating specialist ADK agents across Vertex AI Agent Runtime and Cloud Run from hardcoded `.env` credentials to **Agent Identity Auth Manager** using SPIFFE workload principals, Cloud Run service accounts, API-key providers, and 2-legged OAuth (2LO).

📘 **Looking for deep technical design, sequence diagrams, code diffs, and step-by-step reproduction commands?** Jump straight to **[`ARCHITECTURE.md`](./ARCHITECTURE.md)**.

---

## Executive Summary

### The Problem: Hardcoded Tool Secrets
In early-stage multi-agent systems, external tool credentials—such as personal access tokens (PATs) or OAuth client keys and secrets—are frequently injected via `.env` files or deployment environment variables. Every secret baked into an agent configuration expands the blast radius: anyone with config read access can inspect raw credentials, and rotating a compromised key requires updating and redeploying every agent that consumes it.

### The Solution: Agent Identity + Auth Manager
**Agent Identity Auth Manager** eliminates embedded tool secrets by separating *who the agent is* from *what external credentials it may use*:

- **Strong Workload Identity:** Each deployed agent authenticates to Google Cloud as itself—either via a platform-provisioned **SPIFFE principal** on Vertex AI Agent Runtime or via its **Google Cloud Service Account** (Application Default Credentials) on Cloud Run.
- **Centralized, IAM-Governed Vault:** Third-party API keys and OAuth client credentials live exclusively inside **Auth Providers** managed by Auth Manager. Access to each provider is enforced by Google Cloud IAM (`roles/agentidentity.user`).
- **Just-in-Time Resolution & Token Refresh:** At tool-call time, the **Google Agent Development Kit (ADK)** exchanges the agent's identity for a resolved credential (automatically performing OAuth 2.0 client-credentials grants and token refreshes) and injects it directly into the outbound MCP header or Python tool call. Credentials can be rotated or revoked centrally with **zero code changes and zero redeployments**.

<p align="center">
  <img src="assets/before-after-auth-manager.png" alt="Before and After: Hardcoded Secrets in Agent vs. Centralized Credentials in Agent Identity Auth Manager" width="850" />
  <br />
  <em>Figure 1 — Architectural shift from per-agent hardcoded <code>.env</code> secrets to identity-based, just-in-time credential resolution via Agent Identity Auth Manager.</em>
</p>

---

## High-Level Architecture

```mermaid
flowchart LR
    Caller["A2A Caller / Code Assist Root Agent"]

    subgraph GCP["Google Cloud Project"]
        subgraph AR["Vertex AI Agent Runtime (us-central1)"]
            GH["github-agent-v2<br/>(ADK + McpToolset)"]
            SPIFFE["SPIFFE Workload Identity<br/>(principal://agents.global.org-.../reasoningEngines/ID)"]
            GH --- SPIFFE
        end

        subgraph CR["Cloud Run (us-central1)"]
            SF["salesforce-agent<br/>(ADK + AuthenticatedFunctionTool)"]
            SA["Cloud Run Service Account<br/>(ADC Identity)"]
            SF --- SA
        end

        subgraph AM["Agent Identity Auth Manager (us-central1)"]
            GHProv["github-mcp-auth-provider<br/>(API-Key Provider)"]
            SFProv["salesforce-2lo-auth-provider<br/>(2-Legged OAuth Provider)"]
        end
    end

    subgraph External["External SaaS & Tool Endpoints"]
        GHMCP["GitHub Copilot MCP Server<br/>(api.githubcopilot.com/mcp)"]
        SFOAuth["Salesforce OAuth2 Token Endpoint<br/>(/services/oauth2/token)"]
        SFAPI["Salesforce REST / SOSL Files API<br/>(ContentVersion Search & Download)"]
    end

    Caller -->|"A2A JSON-RPC"| GH
    Caller -->|"A2A JSON-RPC"| SF

    SPIFFE -->|"roles/agentidentity.user"| GHProv
    SA -->|"roles/agentidentity.user"| SFProv

    GHProv -.->|"Resolves API Key"| GH
    GH -->|"header_provider:<br/>Authorization: Bearer"| GHMCP

    SFProv -->|"Client-Credentials Grant<br/>& Auto-Refresh"| SFOAuth
    SFProv -.->|"Injects AuthCredential"| SF
    SF -->|"Bearer Token + SOSL Query"| SFAPI
```

---

## Two Runtimes, Two Identities

Because the two specialist agents run on different serverless compute platforms, they present different Google-managed identities to Auth Manager and use distinct ADK credential delivery mechanisms suited to their tool protocols:

| Dimension | `github-agent` (GitHub Specialist) | `salesforce-agent` (Salesforce Specialist) |
| :--- | :--- | :--- |
| **Compute Runtime** | **Vertex AI Agent Runtime** (`ReasoningEngine`) | **Cloud Run** (Container Service) |
| **Agent Identity** | **SPIFFE Principal** (`principal://agents.global.org-<ORG_ID>.system.id.goog/...`) | **Cloud Run Service Account** (`serviceAccount:<SA_EMAIL>`) via ADC |
| **Auth Provider Type** | **API-Key** (`github-mcp-auth-provider`) | **2-Legged OAuth / Client Credentials** (`salesforce-2lo-auth-provider`) |
| **External Tool Surface** | Hosted **GitHub MCP Server** (`StreamableHTTPConnectionParams`) | **Salesforce REST / SOSL Files API** (`ContentVersion` search & excerpt) |
| **ADK Integration Pattern** | `McpToolset` + `GcpAuthProviderScheme` + custom `header_provider` | `AuthenticatedFunctionTool` + `AuthConfig` (injected `AuthCredential` arg) |
| **Governing IAM Role** | `roles/agentidentity.user` on `github-mcp-auth-provider` | `roles/agentidentity.user` on `salesforce-2lo-auth-provider` |
| **Secrets in `.env` / Image** | **None** (only `GITHUB_AUTH_PROVIDER_URI` & `GITHUB_MCP_URL`) | **None** (only `SALESFORCE_AUTH_PROVIDER_URI` & `SALESFORCE_DOMAIN`) |

<p align="center">
  <img src="assets/two-runtimes-two-identities.png" alt="Agent Runtime SPIFFE Principal and Cloud Run Service Account Granted Access to Auth Manager Providers" width="850" />
  <br />
  <em>Figure 2 — Both runtimes enforce the same least-privilege IAM boundary on Auth Manager while authenticating with their native platform identities (SPIFFE principal on Agent Runtime vs. Service Account on Cloud Run).</em>
</p>

---

## Repository Structure & Navigation

```text
gcp-agent-identity-foundations/
├── README.md                                    # Executive summary, high-level architecture & visual overview
├── ARCHITECTURE.md                              # Deep-dive design, sequence flows, refactoring & lab guide
├── assets/                                      # Architecture & runtime sequence diagrams
│   ├── before-after-auth-manager.png
│   ├── two-runtimes-two-identities.png
│   └── salesforce-2lo-auth-flow.png
└── agents/
    ├── github-agent/                            # Vertex AI Agent Runtime A2A specialist (GitHub MCP)
    │   ├── .env.example                         # Sanitized configuration template (zero secrets)
    │   ├── Dockerfile                           # Container definition
    │   ├── deploy_with_identity.sh              # Two-phase Agent Identity provisioning & code deploy script
    │   └── agent/
    │       ├── agent.py                         # ADK Agent + McpToolset + GcpAuthProvider + header_provider
    │       ├── main.py                          # FastAPI A2A server using dynamic AgentCardBuilder
    │       └── requirements.txt                 # google-adk[gcp,agent-identity,a2a,mcp] dependencies
    └── salesforce-agent/                        # Cloud Run A2A specialist (Salesforce Files REST/SOSL)
        ├── .env.example                         # Sanitized configuration template (zero secrets)
        ├── Dockerfile                           # Cloud Run container definition
        ├── agents-cli-manifest.yaml             # agents-cli deployment manifest
        ├── pyproject.toml                       # Project dependencies with google-adk[gcp,agent-identity]
        ├── uv.lock                              # Locked deterministic dependency graph
        ├── app/
        │   ├── agent.py                         # ADK Agent + PreloadMemoryTool + Memory Bank callback
        │   ├── tools.py                         # AuthenticatedFunctionTool + GcpAuthProviderScheme
        │   ├── salesforce_client.py             # Credential-free SOSL search & .docx/.pdf text extractor
        │   ├── fast_api_app.py                  # A2A FastAPI entrypoint
        │   └── app_utils/                       # A2A, telemetry, and service helpers
        ├── deployment/                          # Terraform IaC templates
        ├── scripts/                             # Vertex AI Memory Bank provisioning utility
        └── tests/                               # Unit, integration, and evaluation suites
```

### Dive Deeper in [`ARCHITECTURE.md`](./ARCHITECTURE.md)
- **[Core Architectural Concepts](./ARCHITECTURE.md#1-core-architectural-concepts)** — Separating workload identity (SPIFFE vs. ADC) from IAM-governed credential storage.
- **[Detailed Runtime Workflows](./ARCHITECTURE.md#2-detailed-runtime-workflows)** — End-to-end sequence diagrams for both MCP header injection and `AuthenticatedFunctionTool` OAuth token delivery.
- **[Code Refactoring Deep Dive](./ARCHITECTURE.md#3-code-refactoring-deep-dive)** — Exact Python & dependency changes removing hardcoded credentials and token-caching boilerplate.
- **[IAM, APIs & Governance Matrix](./ARCHITECTURE.md#4-iam-apis--security-governance-matrix)** — Required Google Cloud APIs, SPIFFE/SA member strings, and least-privilege role bindings.
- **[Step-by-Step Implementation Guide](./ARCHITECTURE.md#5-step-by-step-implementation-guide)** — Reproducible CLI instructions (Tasks 1–5), verification checks, and troubleshooting.
