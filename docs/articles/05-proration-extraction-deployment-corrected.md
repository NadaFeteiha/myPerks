# What Happens After the Question: Proration, Human-Approved AI, and Deployment (Corrected)

MyPerks, Part 2 (revised) — the vacation proration service, the policy extraction pipeline, and the deployment bugs

Source: github.com/NadaFeteiha/myPerks

> This is a fact-checked rewrite of the original Part 2 article. Two claims in the original — the proration method and the rollover mechanism — did not match the code and are corrected below. The extraction pipeline and deployment sections held up against the source and are largely unchanged.

---

## What this part is about

Part 1 covered how MyPerks answers a question. This part covers how vacation balances get seeded and kept correct, how an AI reads a new policy document each year and proposes numbers a human must approve, and two deployment bugs on free-tier hosting. None of this puts an LLM in the hot path, on purpose.

## Vacation balance proration: by month, not by calendar day

The bug: an employee who joins mid-year was showing up with the full annual allotment, same as someone hired January 1st.

The fix lives in `backend/services/vacation.py`, in `seed_employee_vacation_balances()`. **Proration is monthly, counting the hire month as worked** — it is not calendar-day-precise. A June 25 hire and a June 1 hire get the identical prorated share, because both count as "7 of 12 months remaining":

```python
# backend/services/vacation.py
_LEAVE_TYPE_DEFAULTS: tuple[tuple[str, float, float], ...] = (
    ("vacation", 15.0, 5.0),   # (leave_type, default_days, default_carryover_cap)
    ("sick",     10.0, 0.0),   # sick days do not carry over
    ("pto",       5.0, 0.0),   # PTO does not carry over
)

def _months_remaining(joined_date, year):
    """Months of `year` worked, counting the hire month. Full 12 if hired earlier."""
    if joined_date is not None and joined_date.year == year:
        return 12 - joined_date.month + 1
    return 12

async def seed_employee_vacation_balances(session, employee_id, department, year, joined_date):
    policy = await _get_approved_policy(session, department)
    proration_method = policy.get("proration_method") or "monthly"
    months_remaining = _months_remaining(joined_date, year)
    cap_specified = "carryover_cap_days" in policy

    for leave_type, default_days, default_cap in _LEAVE_TYPE_DEFAULTS:
        policy_days = policy.get(f"{leave_type}_days")
        base = float(policy_days or default_days)
        if proration_method == "monthly":
            base = round(base * months_remaining / 12 * 2) / 2   # nearest half-day

        cap = policy.get("carryover_cap_days") if (leave_type == "vacation" and cap_specified) else default_cap
        prior_remaining = await _prior_year_remaining(session, employee_id, leave_type, year - 1)
        carry = 0.0
        if prior_remaining and prior_remaining > 0:
            carry = prior_remaining if cap is None else min(prior_remaining, cap)

        # ... VacationBalance(total_days=base + carry, used_days=0.0, year=year)
```

`_LEAVE_TYPE_DEFAULTS` bundles the day count and the carryover cap together per leave type, because the cap is part of the default alongside the day count, not a separate table. `proration_method` can also be overridden per department by an approved policy document ("none" grants new hires the full annual allotment regardless of start date) — the default is "monthly" when a department has no approved policy yet.

```mermaid
flowchart LR
    J1["Jan 1 hire<br/>12 of 12 months"] -->|"15 × 12/12"| D1["15.0 days"]
    J6["Jun 1 hire<br/>7 of 12 months"] -->|"15 × 7/12, rounded"| D2["8.5 days"]
    J6b["Jun 25 hire<br/>7 of 12 months"] -->|"15 × 7/12, rounded"| D3["8.5 days"]
    J12["Dec 1 hire<br/>1 of 12 months"] -->|"15 × 1/12, rounded"| D4["1.5 days"]
```
*Figure 1 — monthly proration for the default 15-day vacation allotment. Note the June 1 and June 25 hires land on the same value: the unit is whole months, not calendar days.*

**Carryover** runs in three steps: read the employee's unused days from the prior year's `VacationBalance` row, look up the department's approved `carryover_cap_days` (or fall back to the type default), and take `min(prior_remaining, cap)` — or the full amount if the cap is `None` (uncapped). Only vacation carries over by default; sick and PTO have a 0-day cap baked into `_LEAVE_TYPE_DEFAULTS`, so nothing rolls over for those types unless a department's policy explicitly raises the cap.

The function is idempotent by design — it skips any leave type that already has a row for the target year — which matters for the next section.

## The rollover job: a scheduled cron, not lazy seeding on read

Balances are **not** materialized lazily when someone happens to read them. There's an explicit `AsyncIOScheduler` job in `backend/services/rollover.py` that fires at 00:05 on January 1st every year and seeds every employee's new-year balances up front:

```python
# backend/services/rollover.py
def start_rollover_scheduler() -> AsyncIOScheduler:
    scheduler = AsyncIOScheduler()
    scheduler.add_job(
        run_year_rollover,
        CronTrigger(month=1, day=1, hour=0, minute=5),
        id="vacation_year_rollover",
        replace_existing=True,
    )
    scheduler.start()
    return scheduler

async def run_year_rollover(year=None):
    if year is None:
        year = datetime.date.today().year
    async with AsyncSessionLocal() as session:
        employees = (await session.scalars(select(Employee))).all()
        for employee in employees:
            await seed_employee_vacation_balances(
                session, employee.id, employee.department, year, employee.joined_date,
            )
        await session.commit()
```

The 00:05 offset avoids the exact midnight moment when other processes tend to hit the database hardest, and gives any year-end operations a few minutes to settle. The scheduler is wired into FastAPI's `lifespan` context manager, so it starts with the server and shuts down cleanly with it.

This matters specifically because of where MyPerks runs: Render's free tier spins instances down after inactivity, so the scheduler only fires while the dyno happens to be alive. Two things make that acceptable rather than risky: `seed_employee_vacation_balances()` is idempotent (skips leave types that already have a row for the year, so re-running it — or running it late — is harmless), and new employees get their first year's balances seeded immediately at creation time regardless of the cron job. A missed New Year's cron firing gets silently corrected the next time the process starts and the job re-registers for the following year; nothing depends on the exact minute it runs.

```mermaid
flowchart TD
    subgraph Eager["Seeded eagerly"]
        NEW[New employee created] -->|immediately| SEED1[seed_employee_vacation_balances]
    end
    subgraph Scheduled["Seeded on schedule"]
        CRON["APScheduler cron<br/>Jan 1, 00:05"] --> ALL[every existing employee]
        ALL --> SEED2[seed_employee_vacation_balances]
    end
    SEED1 --> ROW[(VacationBalance row<br/>idempotent: skips if year already seeded)]
    SEED2 --> ROW
```
*Figure 2 — two independent triggers write to the same idempotent seeding function, so neither a missed cron run nor a re-run causes duplicate or inconsistent rows.*

## The annual policy update: letting AI read a document, but not act on it alone

Every year HR uploads a new PDF per department, and the extracted values never touch `VacationBalance` rows until an admin reviews and explicitly approves them. The pipeline has three phases, tracked as a `status` column on `DocumentExtraction`: `pending → extracting → extracted` (or `failed`), then `approved` once HR signs off.

```mermaid
stateDiagram-v2
    [*] --> pending: PDF uploaded, chunked & embedded
    pending --> extracting: HR clicks "Review"
    extracting --> extracted: gpt-4o-mini returns valid JSON
    extracting --> failed: parse error or exception
    failed --> extracting: HR retries
    extracted --> approved: HR edits + clicks Approve\n(only this step writes VacationBalance)
    approved --> [*]
```
*Figure 3 — the extraction status machine. Nothing left of `approved` ever touches a real balance row.*

![Screenshot: admin extraction review screen, showing extracted vacation/sick/pto values with an editable field and an out-of-range warning note](images/05-admin-extraction-review.png)
*Figure 4 (screenshot — capture from the running app) — the HR review screen where extracted values can be edited before approval, including the "needs manual review" note for out-of-range fields.*

**Extraction** sends up to 8,000 characters of combined chunk text to `gpt-4o-mini` at `temperature=0`:

```python
# backend/rag/extract.py
_MAX_ANNUAL_DAYS = 365  # sanity bound for vacation/sick/pto day counts

async def extract_document_policy(document_id, session) -> DocumentExtraction:
    ...
    combined_text = "\n\n".join(c.content for c in chunks)[:8000]
    llm = ChatOpenAI(model="gpt-4o-mini", temperature=0, max_retries=2)
    response = await llm.ainvoke([
        {"role": "system", "content": _SYSTEM_PROMPT},
        {"role": "user", "content": f"HR Document: {doc.filename}\n\n{combined_text}"},
    ])
    raw = str(response.content).strip()

    try:
        parsed = json.loads(raw)
    except json.JSONDecodeError:
        # Fallback: the model sometimes wraps the JSON in a sentence
        start, end = raw.find("{"), raw.rfind("}") + 1
        parsed = json.loads(raw[start:end]) if start >= 0 and end > start else {}
```

Two details worth calling out. `temperature=0` means the same document produces the same extraction every time, which makes it auditable. And each numeric field is range-checked against `_MAX_ANNUAL_DAYS` before it ever reaches the review screen — a value outside `[0, 365]` gets dropped to `None` and the reason is appended to the `notes` field HR sees, rather than silently showing a blank or a hallucinated number as if it were real:

```python
def _days_or_none(field, v):
    value = float(v) if v is not None else None
    if value is not None and not (0 <= value <= _MAX_ANNUAL_DAYS):
        rejected_fields.append(field)
        return None
    return value
```

`carryover_cap_days` is treated differently from the day-count fields: `None` is a meaningful value there (uncapped or unspecified), so only out-of-range numbers get rejected, not missing ones.

**Approval** is the only step that writes to `VacationBalance` rows, and it's scoped by year and guards against a department having no employees yet — a legitimate case when a policy is uploaded ahead of a department's first hire, which returns a warning rather than erroring.

## Three bugs that only appeared during actual testing

- **Year scoping was missing.** An earlier version of the approval endpoint had no `WHERE year = current_year` filter, so re-approving a document mid-year silently overwrote balances from prior years. Fixed by scoping all reads and writes to the current year.
- **Approving for a zero-employee department crashed.** An earlier version assumed at least one employee row existed in the department being approved. Fixed to simply do nothing when the loop over employees is empty.
- **The extraction prompt had no null instruction.** Without an explicit "return null rather than guessing" instruction, the model occasionally filled in plausible-sounding numbers for fields the document didn't actually specify. Adding that instruction, plus the range check and fallback JSON parser above, closed this.

## Shipping on free hosting: two bugs that almost broke the demo

MyPerks runs on three free-tier services: Vercel for the Next.js frontend, Render for the FastAPI backend, and Neon for Postgres with pgvector.

```mermaid
flowchart LR
    Browser -->|"client fetch<br/>(bypasses proxy)"| FastAPI[FastAPI on Render]
    Browser --> NextServer["Next.js Server Components<br/>on Vercel"]
    NextServer -->|"via Vercel proxy<br/>❌ strips Authorization"| FastAPI
    NextServer -->|"BACKEND_URL, direct<br/>✅ header intact"| FastAPI
    FastAPI --> Neon[(Neon Postgres<br/>+ pgvector)]
```
*Figure 5 — browser requests and direct server-to-server requests both keep the auth header; only requests routed through Vercel's proxy layer lose it, which is why the `BACKEND_URL` split below was necessary.*

**Bug one: auth that worked in the browser but not on the server.** Pages using Next.js Server Components returned 401s while the same pages worked fine client-side. Vercel's proxy layer strips the `Authorization: Bearer` header from server-side outbound requests before they reach Render; browser requests bypass the proxy entirely. The fix routes server-side calls directly to the backend, skipping the proxy:

```ts
// frontend server/client API split
const BACKEND_URL =
  typeof window === "undefined"
    ? process.env.BACKEND_URL           // server: direct to Render, skips the proxy
    : process.env.NEXT_PUBLIC_API_URL;  // client: normal browser request
```

`typeof window === "undefined"` is the standard way to detect server-side vs. browser execution.

**Bug two: a migration that broke every deploy.** Render runs `alembic upgrade head` automatically on every deploy. A migration adding a column had been applied locally but the file was never committed; it was later regenerated under a new revision ID and committed. Render's database already had the column, but its `alembic_version` table had no record of the old revision, so every deploy tried to add a column that already existed and threw a `ProgrammingError`.

The fix had two parts: reconciling the Alembic history with `alembic stamp <revision>`, and rewriting the migration to be idempotent with `ADD COLUMN IF NOT EXISTS` / `CREATE UNIQUE INDEX IF NOT EXISTS`. When migrations run unattended on every deploy, idempotency is a hard requirement, not optional hygiene — any migration that only works against a pristine database will eventually meet one that isn't.

---

## What changed from the original draft

- **Proration math**: the original claimed the system "uses actual calendar dates... so leap years are handled correctly." The actual code (`_months_remaining`) counts whole months, not days — a June 1 and June 30 hire get identical proration, and there is no day-level or leap-year handling at all. Corrected above.
- **Rollover mechanism**: the original claimed there was deliberately *no* cron job, and that balances were seeded lazily "whenever an employee's balance is read." The actual code does the opposite — there's a scheduled `AsyncIOScheduler` job wired into FastAPI's lifespan, plus eager seeding at employee-creation time. Nothing seeds on read. Corrected above.
- **Function name**: the original referred to `ensure_balances_for_year()`; the actual function is `seed_employee_vacation_balances()`.
- Everything else — the extraction phase machine, the `MAX_ANNUAL_DAYS` bound, the three post-ship bug fixes, and both deployment bugs — checked out against the current code and is carried over with only minor wording changes.
