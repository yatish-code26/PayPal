# FreightGuard

[![pytest](https://img.shields.io/badge/tests-pytest-6366F1?style=flat-square&logo=pytest&logoColor=white)](tests)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](requirements.txt)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=flat-square&logo=fastapi&logoColor=white)](backend/main.py)
[![PayPal](https://img.shields.io/badge/PayPal-Payouts%20API%20Sandbox-003087?style=flat-square&logo=paypal&logoColor=white)](backend/paypal_adapter.py)
[![License: MIT](https://img.shields.io/badge/License-MIT-22D3EE?style=flat-square)](LICENSE)

Evidence-driven freight invoice audit and settlement control tower: extracts line-item charges, ranks Master Service Agreement (MSA) clauses with BM25, isolates overbilling in exact integer cents, and executes "pay undisputed now, hold the rest" disbursements through PayPal Payouts.

<p align="center">
  <img src="./docs/social-preview.svg" alt="FreightGuard — Freight Invoice Audit and PayPal Settlement" width="100%" />
</p>

> **Demo Walkthrough:** See [`docs/demo-video-script.md`](docs/demo-video-script.md) or generate the narrated demo video locally with `python generate_demo_video.py`.

---

## Key Features

- **Invoice Extraction & PDF Parsing** (`backend/pdf_utils.py`): Extracts linehaul, fuel surcharge, detention, and accessorial line items from PDFs and raw invoice text.
- **BM25 Contract & Tariff Intelligence** (`backend/tariff_engine.py`): Ranks relevant MSA clauses, lane tariffs, and DOE fuel peg rules against each billed line item.
- **Deterministic Exact-Cents Policy Engine** (`backend/policy_engine.py`): Evaluates charges using integer cents arithmetic (zero floating-point drift) to separate payable balances from disputed charges.
- **AI Dispute Letter Drafting** (`backend/dispute_generator.py`, `backend/ai_service.py`): Generates formal dispute letters citing matched contract clauses, with deterministic local fallback when LLM keys are not configured.
- **Controlled PayPal Payouts & Webhook Reconciliation** (`backend/paypal_adapter.py`, `backend/webhook_service.py`): Enforces two-person segregation of duties (`backend/auth.py`), dispatches PayPal Sandbox payouts (`POST /v1/payments/payouts`), deduplicates replayed webhooks, and records events in a SHA-256 hash-chained audit log (`backend/database.py`).

---

## Architecture

```mermaid
flowchart LR
    A[Invoice PDF / Text] --> B[PDF & Line-Item Extractor]
    B --> C[BM25 Tariff & MSA Engine]
    C --> D[Exact-Cents Policy Engine]
    D -->|Undisputed Balance| E[Two-Person Auth & PayPal Payouts]
    D -->|Disputed Variance| F[Dispute Letter Generator]
    E --> G[Webhook Reconciliation & Replay Guard]
    G --> H[SHA-256 Hash-Chained Audit Log]
    F --> H
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2, `pypdf`, `itsdangerous`, `httpx` |
| **Frontend** | Vanilla HTML/CSS/JS Control Tower (`frontend/index.html`, `frontend/js/`) |
| **Payments & Security** | PayPal Payouts API Sandbox, RBAC & session signing, rate limiting, SHA-256 audit chain |
| **Testing & Deployment** | `pytest`, `pytest-asyncio`, Docker, `docker-compose.yml`, Render / Railway configs |

---

## Setup & Run

### Prerequisites
- Python 3.11+

### Installation & Local Development

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure environment variables (optional for sandbox/LLM features)
cp .env.example .env

# 4. Run the test suite
pytest

# 5. Start the application server
python run_server.py
```

---

## What I Learned & Design Decisions

- **Exact integer cents over floats:** Financial audit logic breaks down quickly under IEEE-754 rounding. Performing all tariff comparisons, split-payout calculations, and variance totals in integer cents eliminated rounding discrepancies across multi-line invoices.
- **Segregation of duties and append-only auditing:** Separating invoice approval from payout execution and chaining audit entries with SHA-256 hashes makes every disbursement and webhook state transition traceable.
