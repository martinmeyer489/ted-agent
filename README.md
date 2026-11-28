<div align="center">

# 🇪🇺 TED Procurement Agent

**Agentic search & structured analysis workspace over European Union public tenders (*Tenders Electronic Daily*) — combining FastAPI, Agno tool-calling, EU TED Search & SPARQL endpoints, and a live Next.js 15 + shadcn/ui table.**

[![Python 3.11+](https://img.shields.io/badge/Backend-FastAPI_%2B_Agno-10b981?style=for-the-badge&logo=fastapi&logoColor=white)](#architecture)
[![Next.js 15](https://img.shields.io/badge/Frontend-Next.js_15_%2B_shadcn%2Fui-0f172a?style=for-the-badge&logo=nextdotjs&logoColor=white)](#architecture)
[![Data: EU TED + SPARQL](https://img.shields.io/badge/Data-EU_TED_API_v3_%2B_SPARQL-2563eb?style=for-the-badge)](#tool-calling--query-pipeline)
[![License: MIT](https://img.shields.io/badge/License-MIT-94a3b8?style=for-the-badge)](LICENSE)

</div>

---

## Overview & Use Case

Navigating European public procurement (**TED — Tenders Electronic Daily**) requires translating natural-language commercial intent (*"Find cloud infrastructure or data-engineering tenders in Germany published in the last 30 days"*) into strict expert-search syntax, CPV classification codes, and semantic **SPARQL** queries across multilingual notices.

**TED Procurement Agent** pairs a conversational **Agno + FastAPI** backend with a split-pane **Next.js 15** workspace: as the agent executes search, SPARQL, and notice-inspection tools over Server-Sent Events (SSE), it dynamically populates, filters, and mutates the interactive tender table alongside grounded natural-language summaries.

---

## Architecture

```mermaid
flowchart LR
  User["Procurement Analyst"] <-->|"SSE Stream + Table State"| UI["Next.js 15 + shadcn/ui<br/>Chat + Resizable Tender Table"]
  UI <-->|"REST / SSE (/agents, /api/v1/chat)"| API["FastAPI Backend<br/>Agno Agent Orchestrator"]

  subgraph Tools["Structured Agent Toolset"]
    T1["search_ted_tenders<br/>Expert Query Builder"]
    T2["query_ted_sparql<br/>EU Knowledge Graph SPARQL"]
    T3["get_ted_notice_details<br/>Full Notice & Lot Parser"]
    T4["update_workspace_table<br/>Deterministic UI State Sync"]
  end

  API --> T1 & T2 & T3 & T4
  T1 & T3 --> TED["EU TED API v3<br/>(api.ted.europa.eu)"]
  T2 --> SPARQL["EU Publications Office<br/>SPARQL Endpoint"]
  API <-->|"LLM Inference"| LLM["Ollama / OpenAI-Compatible<br/>Model Provider"]
  API <-->|"Optional Session & Saved Items"| DB[("Supabase PostgreSQL")]
```

---

## Key Engineering Highlights

- **Hybrid REST + SPARQL Tool Routing (`backend/app/agents/`, `backend/app/services/`):** Combines a structured TED v3 Expert Search query builder (`query_builder.py`) for fast keyword/country/CPV filtering with direct **SPARQL** execution for cross-notice aggregations and semantic procurement queries.
- **Bidirectional Generative Workspace (`frontend/src/components/workspace/`):** Rather than dumping raw markdown lists into chat, the agent invokes `update_workspace_table` over SSE (`useAIResponseStream.tsx`) to project structured tender rows (notice ID, contracting authority, country, deadline, estimated value) into a sortable, filterable Next.js + shadcn/ui data grid with saved-tender persistence (`/saved`).
- **Model- & Storage-Agnostic Deployment:** Runs fully air-gapped/locally with **Ollama** (`llama3.1`) and in-memory session state, or scales to cloud inference endpoints and **Supabase PostgreSQL** session/bookmark persistence via Docker Compose.

---

## Quick Start

### Option A — Docker Compose
```bash
cp .env.example .env   # configure TED_API_KEY and LLM endpoint (or local Ollama)
docker compose up --build
```

### Option B — Local Development

**1. Backend (`FastAPI + Agno`):**
```bash
cd backend
poetry install
poetry run uvicorn app.main:app --reload --port 8000
```

**2. Frontend (`Next.js 15 + TypeScript + shadcn/ui`):**
```bash
cd frontend
pnpm install
pnpm dev
# Open http://localhost:3000
```

---

## Documentation (`docs/`)

- [`docs/architecture.md`](docs/architecture.md) — End-to-end system design, SSE streaming protocol, and component boundaries
- [`docs/agent-design.md`](docs/agent-design.md) — Agno orchestrator hierarchy, tool schemas, and prompt specifications
- [`docs/query-builder.md`](docs/query-builder.md) & [`docs/ted-api-integration.md`](docs/ted-api-integration.md) — EU TED API v3 query translation & error handling
- [`docs/saved-items-feature.md`](docs/saved-items-feature.md) — Supabase PostgreSQL persistence schema

---

## License

MIT — see [LICENSE](LICENSE).
