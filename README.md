# Backlink OS Agent

An experimental end-to-end SEO opportunity discovery and content-generation system. It models website research, opportunity qualification, candidate outreach drafts and guest-content generation as a multi-step workflow. It is a technical MVP, not a production outreach service.

## Architecture

```mermaid
flowchart LR
 A[Next.js dashboard] --> B[FastAPI API]
 B --> C[LangGraph workflow]
 C --> D[Research and opportunity discovery]
 D --> E[Qualification]
 E --> F[Outreach / article drafts]
 C --> G[MongoDB campaign state]
 C --> H[ChromaDB retrieval]
 B --> I[SSE progress events]
 I --> A
```

- `backend/app/workflows/graph.py` defines conditional routing among crawling, business analysis, strategy, keyword and competitor discovery, opportunity discovery, qualification and drafting nodes.
- `backend/app/api/routes.py` exposes campaign creation, listing, progress streaming/replay and provider-health routes.
- `backend/app/providers/` abstracts LLM, search, crawler and mail integrations.
- `frontend/` is a Next.js/React dashboard for campaigns and progress.
- `engineering_decisions.md` records design and implementation decisions.

Stack: FastAPI, Python, LangGraph, MongoDB, ChromaDB, Next.js, TypeScript, Tailwind CSS and Docker Compose.

## Setup

Copy `.env.example` to an untracked local environment file and configure approved provider credentials and a development MongoDB instance. The example lists configuration names such as `MONGODB_URI`, LLM/search/crawler provider keys, SMTP settings, and `USE_MOCK_SEARCH` / `USE_MOCK_CRAWLER`.

```bash
docker compose up --build backend
cd frontend
npm install
npm run dev
```

Use mock/test mode where possible. Backend tests are in `backend/tests/`; frontend scripts include development, build and lint.

## What is and is not implemented

The graph and campaign API are implemented in the source, including streamed state updates and a mock article-publication node. Provider-dependent search, crawling, verification and delivery require actual authorized services and may have mock/fallback behavior. Do not infer that a generated draft was delivered or that an article was published.

## Data and responsible outreach

Review and approve all externally addressed outreach before sending. Only use authorized content/contact information, respect opt-outs and applicable rules, and keep private campaign records, logs, API credentials and vector-store data out of public repositories. Do not reuse historic demonstration records. This README does not assert current hosted service availability or production-security certification.
