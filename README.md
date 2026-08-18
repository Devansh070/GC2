# AI-Powered Analytics Workspace

It is a full-stack analytics workspace that turns natural-language questions into useful answers, charts, and dashboards. It combines a conversational interface with an agent-based backend that can reason over data, generate SQL, execute analytical workflows, and persist reusable workspace artifacts.

> Built with React, TypeScript, FastAPI, LangGraph, Supabase, and configurable Groq/OpenAI models.

## Why It Stands Out

- **Ask questions in plain English** and receive conversational answers grounded in workspace data.
- **Generate charts and dashboards from prompts**, with chart configuration and dashboard composition handled by dedicated backend agents.
- **Keep analysis connected to context** by dragging charts or dashboard data into the chat conversation.
- **Persist the workflow** with chat sessions, message history, saved charts, dashboards, pinned items, and user preferences.
- **Use a provider-agnostic LLM layer** that can switch between Groq and OpenAI through configuration rather than application-code changes.
- **Separate product concerns cleanly** across UI components, API routers, orchestration, specialized agents, data access, and history services.

## Product Flow

```mermaid
flowchart LR
    User[User question] --> UI[React analytics workspace]
    UI --> API[FastAPI API]
    API --> Orchestrator[Agent orchestrator]
    Orchestrator --> Chat[Chat agent]
    Orchestrator --> SQL[Text-to-SQL agent]
    Orchestrator --> Chart[Chart agent]
    Orchestrator --> Dashboard[Dashboard planner, executor, composer]
    SQL --> Data[(Supabase analytics data)]
    Chat --> LLM[Groq or OpenAI]
    Chart --> LLM
    Dashboard --> LLM
    API --> History[(Supabase history data)]
    API --> UI
```

## Core Capabilities

### Conversational analytics
The chat experience supports multi-turn conversations, markdown responses, message history, cancellation, and contextual prompts. Existing charts and dashboard data can be supplied as structured context so follow-up questions remain connected to the current analysis.

### Text-to-SQL analysis
The backend includes a dedicated text-to-SQL agent for translating natural-language requests into executable analytical queries. Utility functions support query cleanup and result handling, while the data layer keeps database access behind a small Supabase client abstraction.

### AI-generated visualizations
The chart agent converts analytical results into chart-ready configurations. The React client renders dynamic visualizations and KPI cards, allowing users to move from an answer to an inspectable visual artifact.

### Dashboard generation
Dashboard creation is split into explicit stages:

1. **Planner** determines the structure and required components.
2. **Executor** runs the planned analytical work.
3. **Composer** assembles the final dashboard configuration.

This separation makes the workflow easier to extend and debug than a single monolithic prompt.

### Workspace persistence
The API supports saved charts and dashboards, deletion, pinning, session management, preferences, and message history. This turns one-off AI responses into a persistent analytical workspace.

## Repository Structure

```text
GC2/
├── Backend/
│   ├── src/
│   │   ├── core/                  # Settings, LLM factory, Supabase, logging
│   │   ├── routers/               # HTTP API boundaries
│   │   └── services/              # Orchestration and specialized agents
│   ├── pyproject.toml
│   └── Dockerfile
└── Frontend/
    ├── src/
    │   ├── components/            # Workspace, chat, dashboards, charts, layout
    │   ├── data/                  # Local development data
    │   └── lib/                   # Shared client utilities
    ├── package.json
    └── vite.config.ts
```

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Lucide, Motion |
| Visualization | Recharts, draggable dashboard layout |
| Backend | Python 3.12+, FastAPI, Uvicorn, Pydantic Settings |
| AI orchestration | LangChain, LangGraph, Groq, OpenAI |
| Data and persistence | Supabase, PostgreSQL client, Pandas |
| Quality tooling | Ruff, Pytest, TypeScript compiler |

## Getting Started

### Prerequisites

- Node.js and npm
- Python 3.12+
- A Supabase project for analytics data
- An LLM key for either Groq or OpenAI

### 1. Clone the repository

```bash
git clone https://github.com/Devansh070/GC2.git
cd GC2
```

### 2. Configure the backend

```bash
cd Backend
uv sync
```

Create `Backend/.env` with the values appropriate for your environment:

```dotenv
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-supabase-key
HISTORY_SUPABASE_URL=https://your-history-project.supabase.co
HISTORY_SUPABASE_KEY=your-history-key
GROQ_API_KEY=your-groq-key
GROQ_MODEL=llama-3.3-70b-versatile
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
USE_OPENAI=false
```

Start the API from the `Backend` directory:

```bash
uv run uvicorn src.main:app --reload --port 8000
```

The health check is available at `http://127.0.0.1:8000/health`, and FastAPI's interactive API documentation is available at `http://127.0.0.1:8000/docs`.

### 3. Configure the frontend

```bash
cd ../Frontend
npm install
```

Create `Frontend/.env.local`:

```dotenv
VITE_BACKEND_URL=http://127.0.0.1:8000
GEMINI_API_KEY=your-gemini-key
```

Start the Vite development server:

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

## API Surface

| Area | Endpoints |
| --- | --- |
| Health | `GET /health` |
| Chat | `POST /chat` |
| Dashboard data | `GET /dashboard/` |
| Sessions | `GET/POST /sessions/`, `GET/PATCH/DELETE /sessions/{session_id}` |
| Messages | `GET /sessions/{session_id}/messages` |
| Preferences | `GET/PATCH /preferences/` |
| Charts | `GET/POST /workspace/charts`, `DELETE /workspace/charts/{chart_id}`, pinning support |
| Dashboards | `GET/POST /workspace/dashboards`, `DELETE /workspace/dashboards/{dashboard_id}` |

## Development Commands

Frontend:

```bash
cd Frontend
npm run lint       # TypeScript check
npm run build      # Production build
npm run preview    # Preview the production build
```

Backend:

```bash
cd Backend
uv run ruff check .
uv run pytest
```

## Engineering Notes

- **Configuration is environment-driven:** secrets and provider selection stay outside the source code.
- **LLM access is centralized:** agents use a shared factory, making model changes explicit and low-friction.
- **The API is organized by responsibility:** routers handle transport, services handle business logic, and core modules handle infrastructure.
- **Agent workflows are composable:** chat, SQL, chart, and dashboard concerns can evolve independently.
- **The frontend is built around analysis flow:** chat, charts, KPIs, dashboards, themes, and workspace persistence are composed as first-class UI capabilities.

## Project Status

It is an actively developed portfolio project demonstrating how a modern AI-assisted analytics product can combine natural-language interaction, structured data workflows, persistent user state, and a polished dashboard experience in one application.
