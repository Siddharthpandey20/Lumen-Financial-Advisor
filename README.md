<p align="center">
  <img src="docs/assets/banner.svg" alt="Lumen" width="100%">
</p>

<p align="center">
  A personal and small-business finance tracker that reads receipts with an LLM, categorises every transaction, and answers questions about your spending through retrieval over your own records.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/React_18-TypeScript-3178C6?logo=react&logoColor=white" alt="React and TypeScript">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?logo=googlegemini&logoColor=white" alt="Google Gemini">
</p>

---

## Contents

- [Problem](#problem)
- [What it does](#what-it-does)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Engineering decisions](#engineering-decisions)
- [Feature status](#feature-status)
- [Local setup](#local-setup)
- [Limitations and next steps](#limitations-and-next-steps)

## Problem

Spending records are scattered across paper receipts, PDF invoices, bank emails and UPI messages. Budgeting apps either need everything typed in by hand or only see one bank's feed, and their search is limited to filters. Answering a simple question ("how much did I spend on cabs last month?") means exporting and filtering by hand.

Lumen collects transactions from several sources into one store, uses an LLM for the messy parts (reading a photographed receipt, deciding a category), and keeps an embedding index of every transaction so questions can be answered from the user's own data.

## What it does

- **Accounts for consumers and businesses.** JWT authentication with separate consumer and business profiles. Business transactions carry fields such as GSTIN and invoice numbers.
- **Receipt and invoice upload.** Images and PDFs are transcribed (Tesseract when installed, otherwise Gemini's multimodal model), parsed into structured fields (merchant, total, date, invoice number, tax, line items, payment method) by Gemini with a regex fallback, and saved as a transaction.
- **Manual entry** through consumer and business forms.
- **Automatic categorisation.** Gemini assigns a category with a confidence and a one-line reason. A keyword classifier takes over when the model is unavailable.
- **Questions in plain language.** Each transaction is embedded (`all-MiniLM-L6-v2`, 384 dimensions) into a per-user FAISS index. A chat endpoint retrieves the relevant transactions and asks Gemini to answer from them. Messages are stored per chat session, and the previous query and intent are passed along as short-term context. An exact-lookup endpoint handles direct queries by merchant, amount or date.
- **Analytics.** Spending over time, by category and by merchant.
- **Ingestion from Gmail and SMS.** A Gmail monitor polls the Gmail API every 30 seconds for payment emails, and an n8n webhook accepts forwarded bank SMS messages. Both need external setup; see [feature status](#feature-status).

## Screenshots

All screenshots come from a local run with a demo account; the receipt is a generated sample.

| Dashboard | Receipt upload |
|---|---|
| ![Dashboard with categorised transactions and rupee totals](docs/assets/screenshots/dashboard.jpg) | ![Upload dialog with a PDF receipt selected](docs/assets/screenshots/receipt-upload.jpg) |
| **Assistant answering from transaction history** | **Spending by category** |
| ![Assistant answering questions about FreshMart and Uber spending](docs/assets/screenshots/assistant.jpg) | ![Analytics page with spending trend and category breakdown](docs/assets/screenshots/analytics.jpg) |

The uploaded receipt in these screenshots was read by Gemini and became the FreshMart transaction (₹1,159.20, Groceries) on the dashboard. The assistant's answers are the live responses for this account.

## Architecture

```mermaid
flowchart TB
    UI["React + TypeScript (Vite)<br/>dashboard, upload, chat, analytics"]
    N8N["n8n workflow<br/>forwards bank SMS"]

    subgraph API["FastAPI backend"]
        direction TB
        ING["Ingestion routes<br/>upload, manual entry, SMS webhook"]
        CHAT["Chat and exact lookup"]
        AUTHR["Auth routes<br/>register, login"]
        GM["Gmail monitor<br/>polls every 30 s"]
        OCR["OCR service<br/>Tesseract or Gemini vision"]
        GS["Gemini service<br/>parse, classify, answer"]
        RAG["RAG service<br/>embeddings + per-user FAISS"]
        GM --> ING
        ING --> OCR --> GS
        ING --> RAG
        CHAT --> RAG
        CHAT --> GS
    end

    UI -- "REST + JWT" --> ING
    UI -- "REST + JWT" --> CHAT
    UI --> AUTHR
    N8N -. "webhook" .-> ING

    GS -.-> GEM[("Google Gemini API")]
    ING --> PG[("PostgreSQL lumen_db<br/>users, transactions, chat")]
    AUTHR --> AUD[("PostgreSQL lumen_audit_db<br/>hash-chained audit records")]
```

Upload path for a receipt: file saved, then text extraction, structured parsing, categorisation, a row in `transactions`, and finally the embedding added to the user's FAISS index so the assistant can retrieve it.

## Engineering decisions

- **LLM for unstructured input, deterministic code around it.** Gemini reads receipts and picks categories, which handles layouts no regex can. Every LLM step has a fallback (regex parsing, keyword categories, a plain data summary in chat), so the app still works if the model call fails.
- **OCR without a system dependency.** Tesseract and Poppler are awkward to install on Windows. When Tesseract is missing, and for every PDF, the file goes to Gemini's multimodal model instead. That path returns no OCR confidence, so it is stored as null rather than as an invented score.
- **Per-user retrieval.** Embeddings are kept in a separate FAISS index per user, so one user's question can never retrieve another user's transactions.
- **Separate audit database.** Audit records live in their own PostgreSQL database. Each record stores the SHA-256 hash of the previous one, so edits to the log are detectable.
- **Lazy model loading.** `faiss` and `sentence-transformers` are imported on first use, which keeps API start-up fast.

## Feature status

What was exercised end to end in a local run (November 2026), and what was not:

| Area | Status |
|---|---|
| Register, login, profile, per-user avatar | Tested in the browser and through the API |
| Manual transactions, listing, stats, analytics | Tested in the browser and through the API |
| Receipt upload (PNG and PDF) via Gemini vision, parsing, categorisation | Tested with a live Gemini key |
| Assistant chat and exact lookup | Tested with a live Gemini key |
| Tesseract OCR path | Not tested (Tesseract not installed) |
| Gmail monitoring | Not tested (needs a Google OAuth client for the Gmail API) |
| SMS ingestion through n8n | Blocked: the user-consent endpoint is a stub, so SMS ingestion cannot be enabled |
| Anomaly detection (`app/services/anomaly_service.py`) | Implemented (per-user Isolation Forest once a user has 30 transactions, 3σ and 6σ amount rules, 2 to 5 AM flag) but not yet called from any ingestion path, so nothing is flagged |
| Field encryption (`app/utils/encryption.py`, AES-256-GCM) | Implemented but not yet used; uploads store `raw_data_encrypted = None` |
| Audit hash chain | Active for registration and login events |

## Local setup

### Prerequisites

- Python 3.12 (the pinned packages install cleanly on 3.12; 3.13 also works for most of them)
- Node.js 18 or newer
- PostgreSQL 14 or newer, or Docker
- A Google Gemini API key

### 1. Databases

With Docker (port 5433 avoids clashing with a local PostgreSQL on 5432):

```bash
docker run -d --name lumen-postgres -p 5433:5432 \
  -e POSTGRES_PASSWORD=change-me -e POSTGRES_DB=lumen_db \
  -v lumen_pgdata:/var/lib/postgresql/data postgres:16
docker exec lumen-postgres psql -U postgres -c "CREATE DATABASE lumen_audit_db;"
```

Tables are created automatically on first start.

### 2. Backend

```bash
cd Final-Lumen
python -m venv venv
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env      # then set the database password, SECRET_KEY, GEMINI_API_KEY, MASTER_ENCRYPTION_KEY
python main.py            # http://localhost:8000, API docs at /api/docs
```

### 3. Frontend

```bash
cd LUMEN
npm ci
cp .env.example .env      # VITE_API_URL=http://localhost:8000
npm run dev               # http://localhost:5173
```

`npm run build` type-checks and builds the production bundle.

### Demo walkthrough

1. Register at `http://localhost:5173/auth` and add a few transactions under **Add Transaction**.
2. Click **Upload** in the top bar and upload a receipt image or PDF. The new transaction, with its category, appears on the dashboard.
3. Open the chat button (bottom right) or `/chat` and ask, for example, "How much did I spend on groceries?".
4. Open **Analytics** and switch to **Last 30 Days**.

### Troubleshooting

- **"Gemini API error: API key not valid"**: the key in `Final-Lumen/.env` is wrong or revoked. The assistant then replies with a plain data summary.
- **Database connection errors on start-up**: check that both databases exist and that the port in `DATABASE_URL` matches the container (5433 above).
- **Model name errors**: set `GEMINI_MODEL` in `.env` to a model your key can use.

## Limitations and next steps

- **Wire up the implemented-but-unused modules:** call anomaly detection on ingestion, encrypt raw receipt data with the encryption utility, and implement the consent endpoint so SMS ingestion can be enabled.
- **No automated test suite.** The `test_*.py` files in `Final-Lumen/` are manual scripts that need live Gmail or Gemini access.
- **`npm run lint` fails:** `eslint.config.js` targets ESLint 9 plugins that `package.json` does not install.
- **Single 845 KB JavaScript bundle**; no code splitting yet.
- **Not deployed.** The project has only been run locally.
