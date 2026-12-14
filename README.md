```markdown
# AI Invoice Processing Agent System

![CI](https://github.com/nishitmanjrekar/invoice-agents/actions/workflows/ci.yml/badge.svg)

An AI-powered invoice processing and accounts payable automation system that extracts structured invoice data, validates business rules, detects fraud and prompt-injection anomalies, and manages human-in-the-loop approval workflows.

Built with Python, Google Gemini, LangGraph, FastAPI, Streamlit, and PostgreSQL, the application combines LLM extraction with deterministic rule validation, JWT/RBAC security, persistent workflow checkpoints, and full auditability.

---

## Live Application & Demo

- **Live App:** https://invoice-agents.streamlit.app/
- **Admin Demo Video:** [Watch the Admin Walkthrough](https://drive.google.com/file/d/1xNYOqdNzZYZi15yvatubXnt5weukkOCB/view?usp=sharing)
- **Deployment Stack:** Streamlit Community Cloud, Render, Neon PostgreSQL, and Supabase Storage.

### Public Demo Credentials

A dedicated uploader account is available for recruiters and developers to explore the live system:

| Field    | Value           |
| :------- | :-------------- |
| Username | `demo_uploader` |
| Password | `uploader@2405` |
| Role     | `Uploader`      |

**What you can do with `demo_uploader`:**
- Access the dashboard, upload synthetic `.txt` invoices, and watch live Gemini extraction and validation.
- Track your submitted workflows, view invoice statuses, and inspect validation reports.

**Restrictions:** Scoped strictly to its own submissions; cannot access admin pages, approve/reject invoices, or view organization-wide review cases and audit logs. Administrative credentials are private (see the [Admin Demo Video](https://drive.google.com/file/d/1xNYOqdNzZYZi15yvatubXnt5weukkOCB/view?usp=sharing) for the full admin interface).

> **Note:** This is a shared public demo environment. Use synthetic sample invoices only—never upload real or confidential financial documents.

---

## Live Gemini Evaluation Benchmarks

Evaluated end-to-end (live `gemini-3.5-flash-lite` structured extraction + deterministic rules engine) across a stratified 30-invoice sample covering clean invoices, amount mismatches, duplicates, unknown vendors, and prompt-injection attacks (`tools/run_live_eval.py`):

| Metric                                    | Result                           |
| :---------------------------------------- | :------------------------------- |
| Model                                     | `gemini-3.5-flash-lite`          |
| Invoices Evaluated                        | 30 / 30                          |
| End-to-End Routing Accuracy               | 100.0%                           |
| Vendor / Invoice # / Total / PO Match     | 100.0% / 100.0% / 100.0% / 100.0% |
| Prompt-Injection Block F1                 | 100.0%                           |
| Avg / p95 Latency                         | 2740.7 ms / 5324.3 ms            |

Additionally, the deterministic rules engine is regression-tested offline across all 150 synthetic invoices (`90` clean, `20` amount mismatches, `15` duplicates, `15` unknown vendors, `10` prompt-injection cases) in CI (`tools/record_baseline.py --check`).

---

## System Architecture

```text
                 Streamlit Frontend
                         |
                    FastAPI Backend
                         |
                JWT Auth & RBAC Layer
                         |
                  LangGraph Workflow
                         |
          +--------------+--------------+
          |              |              |
       Gemini AI     Validation     Risk & Prompt-
       Extraction     Engine       Injection Checks
          |              |              |
          +--------------+--------------+
                         |
                   Workflow Routing
                         |
              +----------+----------+
              |                     |
        Auto Processing        Human Decision
                                    |
                           Approval / Rejection
                                    |
                              Audit Logging
                         |
            PostgreSQL + LangGraph Checkpoints
                         |
                  Supabase Storage

```

---

## Key Features

1. **Structured AI Extraction:** Extracts vendor details, invoice numbers, dates, currencies, purchase orders, and line items using Google Gemini with strict Pydantic schema enforcement and automatic retry handling.
2. **Multi-Stage Validation Engine:** Checks approved vendors, PO existence, PO amount mismatches, line-item math, duplicate invoices, and prompt-injection attempts.
3. **Stateful LangGraph Workflows:** Persists workflow checkpoints in PostgreSQL (`PostgresSaver`), enabling human-in-the-loop pause/resume, idempotent submissions, and startup recovery.
4. **Approval Center & Review Cases:** Separates standard approval decisions from high-risk review cases (unknown vendors, duplicates, suspicious content) with full audit logging. (Records approval decisions; does not initiate payments.)

---

## Role-Based Access Control (RBAC)

The live deployment operates with two active roles—Admin and Uploader (`demo_uploader`):

| Feature | Admin | Uploader (`demo_uploader`) |
| --- | --- | --- |
| Dashboard | Yes | Yes |
| Upload Invoices | Yes | Yes |
| View Own Invoices & Workflows | Yes | Yes |
| View All Organization Invoices | Yes | No |
| Approval Center (Approve / Reject) | Yes | No |
| Review Cases | Yes | No |
| Audit Logs | Yes | No |

Note: The underlying database schema also supports `finance_manager` and `reviewer` staff roles for multi-tier finance teams.

**Security Controls:** JWT authentication, database-backed role verification, strict uploader ownership isolation, account lockout after failed login attempts, and self-approval prevention (users cannot approve their own submissions).

---

## Technology Stack

| Category | Technologies |
| --- | --- |
| Language | Python 3.12 |
| AI & Orchestration | Google Gemini API, LangGraph, Pydantic |
| Backend & Frontend | FastAPI, Uvicorn, Streamlit, Plotly, Pandas |
| Database & Storage | PostgreSQL (Neon), SQLite (local/test), SQLAlchemy, Supabase S3 Storage |
| Auth & Security | PyJWT, Role-Based Access Control (RBAC) |
| DevOps & Quality | Docker, GitHub Actions CI, Pytest (452 tests), Ruff |
| Hosting | Render (Backend), Streamlit Community Cloud (Frontend) |

---

## Testing & Code Quality

Every push to `main` runs automated linting and the full 452-test suite on Linux via GitHub Actions:

```bash
# Run all 452 automated tests (including offline eval regression check)
python -m pytest -q

# Run linter
ruff check .

# Run live Gemini end-to-end benchmark (requires GEMINI_API_KEY in .env)
python tools/run_live_eval.py --delay 4.5

```

---

## Local Development

### Option 1: Python Virtual Environment

```bash
git clone [https://github.com/nishitmanjrekar/invoice-agents.git](https://github.com/nishitmanjrekar/invoice-agents.git)
cd invoice-agents
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

```

Create a `.env` file (see `.env.example`):

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
DATABASE_URL=your_database_connection_string
INVOICE_AUTH=enforce
INVOICE_AUTH_SECRET=your_authentication_secret

```

Start the backend and frontend in separate terminals:

```bash
uvicorn src.api:app --reload
streamlit run frontend/app.py

```

### Option 2: Docker (Backend API)

```bash
docker build -t invoice-agents-api .
docker run -p 8000:8000 --env-file .env invoice-agents-api

```

---

## Author

**Nishit Manjrekar** — B.E. Electronics and Computer Science Engineering

[GitHub](https://github.com/nishitmanjrekar) · [LinkedIn](https://www.google.com/search?q=https://www.linkedin.com/in/nishit-manjrekar/)

```

```
