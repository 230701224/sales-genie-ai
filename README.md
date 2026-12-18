# SalesGenie AI

**AI-Powered B2B Lead Intelligence, Outreach, CRM Sync & Revenue Analytics**

SalesGenie AI is a local-first, human-in-the-loop B2B sales workspace built with **FastAPI**, **Streamlit**, **PostgreSQL 16**, **LangGraph**, and a multi-provider AI cascade (**Google Gemini 3.5 Flash Lite** primary with **local Ollama `llama3.2`** fallback).

![SalesGenie AI Dashboard](tests/qa_final/screenshots/workflows/header_kpi_dark.png)

---

## Key Features

| Module | Capabilities |
| :--- | :--- |
| **Auth & Access Control** | Argon2id password hashing, admin approval workflow, RBAC (`admin` / `member`), and 12-hour revocable bearer sessions. |
| **Dashboard & Analytics** | 4 live KPI cards, `2x2` interactive Altair charts, 5-stage Kanban Pipeline Board, follow-up recommendations, and saved analytics snapshots. |
| **Leads** | Directory search/filtering, status counts, inline lead editing, and LangGraph AI company intelligence briefs. |
| **Add Lead & Import CSV** | Single prospect intake with deal value, plus atomic all-or-nothing bulk CSV validation and import. |
| **Outreach** | Explainable `0–100` Readiness Score (`Fit`, `Engagement`, `Intent`, `Decision Readiness` `0–25` each), activity logging, and human-reviewed AI email/LinkedIn drafts. |
| **Conversations & CRM Sync** | Call/meeting transcript summarization (**zero raw-transcript retention**) and audited sync to **Salesforce** & **HubSpot**. |

---

## Tech Stack

- **Frontend:** Streamlit (`127.0.0.1:8501`) with synchronized Light & Dark themes
- **Backend API:** FastAPI + Pydantic v2 (`127.0.0.1:8001`, Swagger UI at `/docs`)
- **Database:** PostgreSQL 16 (`postgres:16-alpine`) + Alembic migrations (`0001`–`0005`)
- **AI Cascade:** `AI_PROVIDER_ORDER=google,xai,ollama` (`gemini-3.5-flash-lite` → `llama3.2:latest`)
- **Infrastructure & CI:** Docker Compose (`uid=10001` non-root containers, healthchecks) + GitHub Actions CI

---

## Quick Start (Docker Compose)

1. **Configure environment variables:**
   ```powershell
   Copy-Item .env.example .env
   ```
   Set `POSTGRES_PASSWORD` (and optional `GOOGLE_API_KEY`, `SALESFORCE_*`, `HUBSPOT_ACCESS_TOKEN`) in `.env`.

2. **Build and start the stack:**
   ```powershell
   docker compose up -d --build
   ```

3. **Open the workspace:**
   - **Web UI:** `http://127.0.0.1:8501`
   - **API Docs:** `http://127.0.0.1:8001/docs`
   - **Health Check:** `http://127.0.0.1:8001/health`

---

## Reference

- **Authentication & RBAC Setup:** [`docs/authentication.md`](docs/authentication.md)
