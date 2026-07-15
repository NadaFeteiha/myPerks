# MyPerks

> AI-Powered Employee Benefits & HR Assistant
> Stack: Next.js 16 · FastAPI · LangGraph · RAG · PostgreSQL + pgvector · OpenAI

MyPerks answers two kinds of questions that most "AI assistant" projects lump together and shouldn't: **live questions** ("how many vacation days do I have left?") that only a database can answer, and **policy questions** ("what's our parental leave policy?") that only a document can answer. A LangGraph agent classifies each question and routes it to the right source — a live SQL query, a pgvector document search, or both in parallel — then a single LLM call writes the final answer grounded in whatever was actually retrieved. On the HR side, uploading a new benefits PDF each year triggers an AI extraction step, but nothing is ever written to an employee's real balance until an HR admin reviews and approves the extracted numbers by hand.

📖 **Read the full writeup:**
- [Building HR Agent: LangGraph + RAG — Part 1](https://medium.com/@nada.feteiha/building-an-hr-agent-langgraph-rag-07b563e9ed15) — the routing architecture, the six-node graph, and the RAG pipeline
- [What Happens After the Question — Part 2](https://medium.com/@nada.feteiha/3c3d53c19cd3) — vacation proration, the human-approved extraction pipeline, and the free-tier deployment bugs

---

## What it does

Employees ask questions in plain language and get instant, accurate answers grounded in actual HR policy documents and their own live data. HR admins upload policy PDFs, review AI-extracted policy data, and apply it to departments in one click.

**Employee features**
- Chat assistant answers benefits and policy questions from real uploaded PDFs (RAG)
- Live vacation / sick / PTO balance from PostgreSQL
- Generates HR request emails in one click
- Benefits dashboard with usage charts and request history

**HR Admin features**
- Upload PDF policy documents per department
- AI extracts structured policy data (vacation days, sick days, PTO, notes)
- Review and edit extracted values before applying
- Approve → automatically updates all employees in the department
- Document list with per-document extraction status badges

---

## Screenshots

| Employee chat + confirmation card | Employee dashboard |
|---|---|
| ![Chat assistant answering a policy question and showing a leave request confirmation card](docs/screenshots/chat-assistant.png) | ![Employee benefits dashboard with vacation balance and usage charts](docs/screenshots/employee-dashboard.png) |

| HR document upload & status | HR extraction review |
|---|---|
| ![HR document list showing per-document extraction status badges](docs/screenshots/hr-documents.png) | ![HR extraction review screen with editable AI-extracted values](docs/screenshots/hr-extraction-review.png) |

---

## Architecture

```mermaid
flowchart LR
    subgraph FE["Next.js 16 (App Router)"]
        Auth[Clerk auth]
        EmpDash[Employee dashboard]
        HRPanel[HR admin panel]
        Chat[Chat — SSE stream]
        Upload[Upload — UploadThing]
    end

    subgraph BE["FastAPI (Python)"]
        Agent[LangGraph agent<br/>router → rag/db/request/cancel → responder]
        Search[pgvector similarity search]
        Extract[Document extraction pipeline]
    end

    DB[(PostgreSQL<br/>employee data + document_chunks)]

    FE <-->|REST + SSE| BE
    Agent --> Search
    Agent --> DB
    Extract --> DB
    Search --> DB
```

**LangGraph agent — the six-node graph:**

```mermaid
flowchart TD
    R[router_node<br/>1 LLM call, classifies intent] -->|rag / email| RAG[rag_node<br/>pgvector search, no LLM]
    R -->|db / email / request| DBN[db_node<br/>SQL query, no LLM]
    R -->|request| REQ[request_node<br/>1 LLM call, structured extraction]
    R -->|cancel_request| CAN[cancel_request_node<br/>regex match, no LLM]

    RAG --> RESP[responder_node<br/>1 LLM call, final answer]
    DBN --> RESP
    REQ --> RESP
    CAN --> RESP
```

Every turn costs exactly **one router call**. Most intents (`rag`, `db`, `email`, `cancel_request`) cost exactly one more — the responder — for a floor of **two LLM calls**. The `request` intent (submitting a leave/reimbursement request) costs a third: `request_node` runs its own structured-extraction call before the responder writes the acknowledgment. Everything else — vector search, SQL lookups, balance/date validation, cancellation matching — is plain code, not model inference. Full breakdown in [Part 1](https://medium.com/@nada.feteiha/building-an-hr-agent-langgraph-rag-07b563e9ed15).

**Document extraction pipeline:**
1. HR uploads PDF → chunked + embedded by OpenAI `text-embedding-3-small`
2. HR clicks "Extract Policy" → `gpt-4o-mini` reads chunks, returns structured JSON
3. HR reviews / edits values in the UI → clicks Approve
4. Backend writes `VacationBalance` rows for every employee in the department

---

## Monorepo structure

```
myperks/
├── frontend/                  Next.js 16 app
│   └── src/
│       ├── app/(app)/admin/   HR dashboard, documents, review pages
│       ├── app/(app)/         Employee dashboard, assistant, history
│       ├── components/        Upload, chat, dashboard, layout components
│       └── lib/               API client, auth helpers, formatters
├── backend/                   FastAPI + LangGraph
│   ├── api/                   Endpoints (chat, upload, admin, employees)
│   ├── agent/                 LangGraph graph, nodes, state
│   ├── rag/                   Ingest, search, extract pipelines
│   ├── db/                    SQLAlchemy models, session, seed
│   └── migrations/            Alembic migration versions
└── docs/                      Architecture decisions
```

---

## Quick start

### Prerequisites

- Node 20+
- Python 3.12+
- PostgreSQL 17 with pgvector extension
- An [OpenAI API key](https://platform.openai.com/api-keys)

### 1. Clone and install

```bash
git clone <repo>

# Frontend
cd frontend && npm install

# Backend
cd ../backend
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Set up the database

```bash
# Enable pgvector (run once in psql)
psql -U postgres -c "CREATE EXTENSION IF NOT EXISTS vector;"

# Run all migrations
cd backend
alembic upgrade head

# Seed development data (optional)
python -m db.seed
```

### 3. Configure environment

Copy and fill in your values:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

Key backend variables:

```env
DATABASE_URL=postgresql+asyncpg://...
CLERK_ISSUER=https://...
CLERK_JWKS_URL=https://.../.well-known/jwks.json
OPENAI_API_KEY=sk-...
```

### 4. Run

```bash
# Terminal 1 — backend
cd backend
uvicorn main:app --reload --port 8000

# Terminal 2 — frontend
cd frontend
npm run dev
```

- Frontend: http://localhost:3000
- API docs: http://localhost:8000/docs

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 16 (App Router), Tailwind CSS, Recharts |
| Auth | Clerk |
| File upload | UploadThing |
| Streaming | Server-Sent Events (SSE) |
| Backend | FastAPI, Python 3.13 |
| AI orchestration | LangGraph + LangChain |
| LLM | OpenAI gpt-4o / gpt-4o-mini |
| Embeddings | OpenAI text-embedding-3-small (1536 dims) |
| Vector store | pgvector (PostgreSQL extension) |
| Database | PostgreSQL 17 |
| Migrations | Alembic |

---

## Database schema (key tables)

| Table | Purpose |
|-------|---------|
| `employees` | Users with role (`employee` \| `hr_admin`) and department |
| `documents` | Uploaded PDFs scoped to a department |
| `document_chunks` | PDF text chunks with 1536-dim embeddings |
| `document_extractions` | LLM-extracted HR policy data, review status, approved values |
| `vacation_balances` | Per-employee, per-year leave balances (vacation / sick / PTO) |
| `request_histories` | Leave requests with approval status |
| `conversations` + `messages` | Chat history |

---

## HR document review flow

```mermaid
stateDiagram-v2
    [*] --> pending: Upload PDF\ningest_pdf() chunks, embeds, stores in pgvector
    pending --> extracting: HR clicks "Review"\nPOST /admin/documents/{id}/extract
    extracting --> extracted: gpt-4o-mini returns\n{vacation_days, sick_days, pto_days, carryover_cap_days, notes}
    extracting --> failed: parse error or exception
    failed --> extracting: HR retries
    extracted --> approved: HR edits values, clicks Approve\nPOST /admin/documents/{id}/extraction/approve
    approved --> [*]: writes VacationBalance rows\nfor every employee in the department
```

Nothing left of `approved` ever touches a real `VacationBalance` row — see [Part 2](https://medium.com/@nada.feteiha/3c3d53c19cd3) for the full extraction pipeline, the edge cases that surfaced post-ship, and the free-tier deployment bugs.
