# Building HR Agent: LangGraph + RAG (Corrected)

MyPerks, Part 1 (revised) — the problem, the architecture, and a technical walkthrough of LangGraph + RAG

Source: github.com/NadaFeteiha/myPerks

> This is a fact-checked rewrite of the original Part 1 article. The corrections are called out inline; the section "What changed from the original draft" at the end summarizes them.

---

## The problem we kept running into

An employee wants to know how many vacation days they have left, or whether their insurance covers physiotherapy. Today, that usually means messaging HR and waiting, because the answer lives either in a database nobody else can query or buried in a 60-page PDF handbook that nobody reads end to end.

There's a second problem on the HR side: every year, benefits plans change, and HR has to manually retype new numbers into the system for every department. We built MyPerks to fix both halves of this. Employees can ask in plain English and get an answer grounded in real policy documents and real, live data. When the yearly plan changes, HR uploads a new policy document; the system reads it and proposes numbers, but nothing is applied to the database until HR reviews and approves them.

The hard part wasn't "add a chatbot." It was realizing this assistant has to answer two completely different kinds of questions, and treating them as the same problem is exactly how these projects go wrong.

```mermaid
flowchart LR
    E[Employee] -->|asks a question| A[MyPerks Agent]
    A -->|live numbers| DB[(PostgreSQL<br/>employee data)]
    A -->|policy text| RAG[(pgvector<br/>document chunks)]
    A -->|final answer| E
```
*Figure 1 — the two data sources every employee question ultimately draws from.*

## Two questions that look similar but aren't

"How many vacation days do I have left?" needs a live database lookup — it changes every time someone takes a day off. "What is our parental leave policy?" needs to read an actual PDF HR uploaded — static information that has nothing to do with the database.

A single-prompt design either gives the model uncontrolled database access, or crams an entire handbook into every prompt. We needed a system that looks at a question, figures out what kind it is, and routes it: a live database query, a document search, or both at once. That's RAG for the documents and LangGraph for routing and orchestration.

## What RAG actually does, in plain terms

A model like GPT-4o has never seen your internal PDFs. RAG (Retrieval-Augmented Generation) fixes this in three steps: break the document into small chunks, turn each chunk into an embedding (a list of numbers capturing its meaning), and at question time find the chunks whose embeddings are closest to the question's embedding, sending only those few chunks to the model.

## What LangGraph adds: routing as a graph

LangGraph builds stateful, multi-step AI workflows as directed graphs. Each step is a node (an async Python function); edges connect them, either fixed or decided at runtime. Every node reads a shared `AgentState` object and returns a partial update, which LangGraph merges automatically — nodes never call each other directly.

## How MyPerks puts it together: six nodes, one shared state

```python
# backend/agent/state.py
class AgentState(TypedDict):
    employee_id:            int
    department:             str
    messages:               Annotated[list[BaseMessage], add_messages]
    intent:                 list[str]
    rag_context:            str
    db_context:             str
    pending_request:        dict | None
    clarification_question: str | None
    cancelled_request:      dict | None
```

`messages` uses LangGraph's `add_messages` reducer: new messages are appended, never overwritten, so short follow-ups like "June 8" are correctly read as a continuation of an existing request rather than a new question.

The graph has six nodes: `router_node`, `rag_node`, `db_node`, `request_node`, `cancel_request_node`, `responder_node`. After the router writes `state["intent"]`, `_route_after_router()` decides which nodes activate next — returning multiple names causes them to run concurrently:

```python
# backend/agent/graph.py
def _route_after_router(state: AgentState) -> Sequence[Hashable]:
    intent = state.get("intent", [])
    nodes: list[str] = []

    if "rag" in intent or "email" in intent:
        nodes.append("rag_node")

    if "db" in intent or "email" in intent or "request" in intent:
        nodes.append("db_node")

    if "request" in intent:
        nodes.append("request_node")

    if "cancel_request" in intent:
        nodes.append("cancel_request_node")

    return nodes or ["responder_node"]
```

When `intent = ["email"]`, both `rag_node` and `db_node` activate simultaneously; LangGraph awaits both, merges their outputs into state, then `responder_node` runs with everything available. Every fetcher node (`rag_node`, `db_node`, `request_node`, `cancel_request_node`) feeds into `responder_node`, which is the graph's single exit point before `END`.

```mermaid
flowchart TD
    R[router_node<br/>classifies intent] -->|rag or email| RAG[rag_node]
    R -->|db, email, or request| DBN[db_node]
    R -->|request| REQ[request_node]
    R -->|cancel_request| CAN[cancel_request_node]
    R -.->|intent empty, fallback| RESP

    RAG --> RESP[responder_node<br/>generates final answer]
    DBN --> RESP
    REQ --> RESP
    CAN --> RESP
    RESP --> END([END])
```
*Figure 2 — the full six-node graph. Nodes reachable from the same router output (e.g. `rag_node` + `db_node` for an "email" intent) run concurrently, not in sequence.*

## Seeing it in action: which question goes where

- "How many vacation days do I have?" → only `db_node`. No AI model touches the lookup itself; it's a plain SQL query. The model only phrases the final response.
- "What's our parental leave policy?" → only `rag_node`.
- "Draft me an email about my balance and the carryover rules" → `rag_node` and `db_node` run in parallel, then combine into one email.
- "I want 5 days off starting June 25" → `request_node`, which checks completeness, balance, and date conflicts before preparing the request for submission.

## How many LLM calls does a turn actually cost?

This is worth being precise about, because it's easy to overstate. Every turn makes **exactly one** router call (`router_node`, GPT-4o with structured output) and **exactly one** responder call (`responder_node` — its four branches, cancellation-confirmation, request-clarification, request-acknowledgment, and the general RAG/DB-context branch, are mutually exclusive `if`/`elif` returns, so only one of them ever fires per turn).

That gives a floor of two calls for `rag`, `db`, `email`, and `cancel_request` intents. But **`request_node` also calls the LLM** — it runs `with_structured_output()` to extract a typed leave/reimbursement request from free text. So any turn where the router detects `"request"` intent costs **three** LLM calls: router → request extraction → responder. That's still bounded and still far cheaper than letting a model touch every step, but "never more than two calls, no matter how complex the question gets" isn't accurate for the request-submission flow specifically.

The throughline still holds, just phrased more carefully: classification and structured extraction are narrow, well-defined LLM tasks, and everything in between — searching documents, querying the database, checking for conflicts — is regular code. The model never has more than a handful of tightly scoped jobs per turn, and none of them is "remember a number."

## How the router decides what kind of question it's looking at

The router sends the full conversation history to GPT-4o using LangChain's `with_structured_output()`, which forces a validated Pydantic schema instead of a prose string:

```python
# backend/agent/nodes.py
class _RouterOutput(BaseModel):
    intent: list[Literal["rag", "db", "email", "request", "cancel_request"]]

_router_runnable = _llm.with_structured_output(_RouterOutput)
```

The router's system prompt explicitly guards against short continuation messages ("yes", "okay", a date) being misread as `cancel_request` — that intent only fires on an explicit cancellation verb aimed at an existing request.

## Building the document search: from PDF to searchable knowledge

Ingestion happens once on upload, retrieval on every question.

```mermaid
flowchart LR
    subgraph Ingestion["Ingestion — once per upload"]
        direction LR
        PDF[PDF upload] --> EXT[extract text<br/>pypdf, per page]
        EXT --> CHUNK[chunk<br/>500 tokens / 50 overlap]
        CHUNK --> EMBED[embed<br/>text-embedding-3-small]
        EMBED --> STORE[(pgvector<br/>document_chunks)]
    end

    subgraph Retrieval["Retrieval — every question"]
        direction LR
        Q[employee question] --> QEMBED[embed query]
        QEMBED --> SEARCH[cosine similarity<br/>top-5, dept-scoped]
        STORE -.-> SEARCH
        SEARCH --> CTX[chunks → responder context]
    end
```
*Figure 3 — ingestion builds the searchable index once; retrieval reuses it on every question.*

**Chunking.** Documents are split into 500-token windows with 50-token overlap using tiktoken's `cl100k_base` encoding:

```python
# backend/rag/ingest.py
MAX_TOKENS = 500
OVERLAP_TOKENS = 50
_ENCODING = "cl100k_base"

def _chunk_text(pages, max_tokens=MAX_TOKENS, overlap=OVERLAP_TOKENS):
    enc = tiktoken.get_encoding(_ENCODING)
    annotated: list[tuple[int, int]] = []
    for page_num, text in pages:
        for token in enc.encode(text):
            annotated.append((token, page_num))

    step = max_tokens - overlap
    result = []
    start = 0
    n = len(annotated)
    while start < n:
        end = min(start + max_tokens, n)
        window = annotated[start:end]
        result.append((
            enc.decode([t for t, _ in window]),
            window[0][1],
            window[-1][1],
        ))
        if end == n:
            break
        start += step
    return result
```

The overlap means a sentence at a chunk boundary ends up fully intact in at least one chunk.

**Embedding and storage.** Each chunk is embedded with `text-embedding-3-small` (1,536 dimensions) via `OpenAIEmbeddings`, in a single batched call for the whole document, and stored as a `Vector(1536)` column in Postgres via pgvector. A SHA-256 hash of the raw PDF bytes is stored on the `Document` row; re-uploading identical bytes returns the existing row without re-processing.

**Retrieval:**

```python
# backend/rag/search.py
async def search_chunks(query, session, department, top_k=5):
    query_vector = (await _embeddings.aembed_documents([query]))[0]

    stmt = (
        select(DocumentChunk)
        .join(DocumentChunk.document)
        .where(
            DocumentChunk.embedding.isnot(None),
            Document.department.in_([department, "all"]),
        )
        .order_by(DocumentChunk.embedding.cosine_distance(query_vector))
        .limit(top_k)
        .options(contains_eager(DocumentChunk.document))
    )
    return list(await session.scalars(stmt))
```

`Document.department.in_([department, "all"])` is access control baked directly into the SQL — an Engineering-only document never surfaces for someone in Marketing. `contains_eager` reuses the Document row already fetched by the JOIN, turning what would be up to 5 extra round-trips (one per chunk, to read `chunk.document.filename`) into zero.

## request_node and cancel_request_node

`request_node` extracts a typed request (`_RequestOutput`/`_RequestBody`) from the conversation via `with_structured_output()`, retries transient LLM errors (connection, timeout, rate limit) up to three times with capped exponential backoff, then runs sequential validation in plain Python: completeness, past-date rejection, remaining-balance check, and overlap against existing pending/approved requests. Only after all four pass does it build a day-by-day breakdown (work/weekend/holiday) that powers the confirmation card's calendar view.

`cancel_request_node` scans prior AI messages for ISO date strings (`\d{4}-\d{2}-\d{2}`) via regex — dates that appear there were written by the system in an earlier conflict warning, so the format is predictable — and matches them against the employee's pending requests to figure out which one "cancel it" refers to, falling back to the most recent pending request if no date matches.

## The typed SSE protocol and persist-after-stream

The stream from `run_agent()` carries typed events: `conversation_id` (always first, so a mid-stream refresh doesn't lose the session), `text` tokens from the responder, `request_confirmation` with the extracted request payload, and `error`. The chat endpoint buffers the full assistant response as it streams and writes both the user message and the complete response to the database in a single commit only after the stream ends — so a mid-stream failure never leaves a user message with no corresponding response.

```mermaid
sequenceDiagram
    participant U as Employee (browser)
    participant API as FastAPI /chat
    participant G as LangGraph agent

    U->>API: POST question
    API->>G: run_agent(employee_id, question)
    G-->>API: {"type": "conversation_id", "data": 42}
    API-->>U: conversation_id (store immediately)
    loop responder tokens
        G-->>API: {"type": "text", "data": "..."}
        API-->>U: text chunk (rendered live)
    end
    opt request_node extracted a request
        G-->>API: {"type": "request_confirmation", "data": {...}}
        API-->>U: render confirmation card
    end
    API-->>U: [DONE]
    API->>API: commit user msg + full response (single transaction)
```
*Figure 4 — `conversation_id` arrives before any text so a mid-stream refresh never loses the session; the database write happens only after the stream completes.*

![Screenshot: chat interface mid-stream, showing a text response and the request confirmation calendar card](images/04-chat-confirmation-card.png)
*Figure 5 (screenshot — capture from the running app) — the confirmation card rendered from a `request_confirmation` event, showing the day-by-day work/weekend/holiday breakdown.*

## Why this design choice mattered

The router classifies intent with GPT-4o. The RAG search is cosine distance in SQL. The balance check is a number comparison. The date validation is a calendar library. The cancellation match is a regex. The responder writes the final paragraph with GPT-4o. Most of the work per question never touches a language model at all, and the model only ever sees pre-fetched, pre-validated context — which is what keeps it from inventing a balance or a policy detail.

---

## What changed from the original draft

- **LLM call count**: the original claimed "never more than two calls." Verified against `nodes.py`, this holds for `rag`/`db`/`email`/`cancel_request` intents, but `request` intent costs three (router, request extraction, responder), because `request_node` makes its own `with_structured_output()` call. Corrected above.
- **Graph diagram**: the module docstring in `graph.py` itself only shows router → rag/db → responder and omits `request_node`/`cancel_request_node`. Worth fixing in the code, not just the article.
- **Not yet covered anywhere** (flagged for a follow-up piece, not fixed here): no test coverage exists for `agent/graph.py`, `agent/nodes.py`, or `rag/extract.py` — the entire LLM-dependent surface is untested; RAG chunks and DB context are interpolated into the responder prompt as raw text with no prompt-injection defense; employee PII (name, department, balances) flows to OpenAI as part of `db_context` with no redaction; there's no per-turn cost or rate-limit accounting despite call count being a stated design constraint; and there's no tracing/correlation ID across the six-node graph beyond basic `logger.exception` calls.
