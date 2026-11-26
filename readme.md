# SupaOCR Pipeline

> **Event-driven, asynchronous OCR-to-Supabase backend architecture with an isolated OCR microservice, Postgres state machine, and decoupled core backend.**

[![Architecture](https://img.shields.io/badge/Architecture-Event--Driven%20Microservice-0f766e)]()
[![Platform](https://img.shields.io/badge/Platform-Supabase-3ecf8e)]()
[![Processing](https://img.shields.io/badge/Workflow-Asynchronous%20Queue-1d4ed8)]()

---

## Overview

**SupaOCR Pipeline** provides a resilient blueprint and foundation for applications that ingest documents, run Optical Character Recognition (OCR), persist raw and structured outputs in **Supabase**, and trigger downstream **Core Backend** business logic.

Rather than chaining file uploads, slow OCR inference, and domain processing inside a single blocking HTTP request, this architecture separates concerns across three independent planes:

1. **Supabase Platform (Data & Coordination Backbone):** Handles raw file storage, Postgres state persistence, Row-Level Security (RLS), durable queues (`pgmq`) / webhooks, and Realtime UI updates.
2. **OCR Microservice (Isolated Compute):** A stateless worker service optimized for CPU/GPU-heavy text extraction, preprocessing, and field-level confidence scoring.
3. **Core Backend API (Domain Logic):** Consumes validated OCR records asynchronously from Supabase to execute business rules, ledger/database writes, notifications, and third-party integrations.

### Why an Isolated OCR Microservice?

| Benefit | Impact |
| :--- | :--- |
| **Resource Isolation** | Heavy OCR jobs (2–15s per document) never starve customer-facing API threads. |
| **Independent Scaling** | Scale OCR workers strictly by queue depth without over-provisioning the core backend. |
| **Polyglot Stack** | Run OCR in Python (PaddleOCR, Tesseract, Vision APIs) while keeping your backend in TypeScript, Go, or Java. |
| **Fault Containment** | Corrupted PDFs or memory spikes isolate crashes to a single worker rather than taking down core APIs. |

---

## System Architecture

```mermaid
flowchart LR
    subgraph Client["Client Layer"]
        UI["Web / Mobile App<br/>(Upload & Realtime Status)"]
        REV["Review Portal<br/>(Manual Verification)"]
    end

    subgraph Supabase["Supabase Platform"]
        ST["Supabase Storage<br/>(Raw Documents)"]
        DB["Postgres DB + RLS<br/>(State & OCR JSON)"]
        MQ["Queues (pgmq) /<br/>Database Webhooks"]
    end

    subgraph Compute["Decoupled Compute Services"]
        OCR["OCR Microservice<br/>(Isolated Workers)"]
        BE["Core Backend API<br/>(Business Logic & Sync)"]
    end

    UI -->|1. Signed Upload| ST
    UI -->|2. Insert PENDING| DB
    DB -->|3. Enqueue Job| MQ
    MQ -->|4. Dispatch OCR| OCR
    OCR -->|5. Fetch File| ST
    OCR -->|6. Save OCR JSON| DB
    DB -.->|Realtime Updates| UI
    REV -->|Approve / Edit| DB
    MQ -->|7. Trigger Domain Job| BE
    BE -->|8. Read & Commit Final| DB
```

---

## End-to-End Workflow

1. **Client Upload & Registration:** The client uploads the file directly to **Supabase Storage** (via signed URL or RLS) and creates a document metadata row in Postgres with status `PENDING`.
2. **Asynchronous Queue Dispatch:** A Postgres trigger enqueues a lightweight message (`document_id`, `storage_path`) into `pgmq` (or fires a webhook) without passing raw file bytes.
3. **OCR Extraction:** The **OCR Microservice** locks the job, downloads the file from Storage, runs preprocessing + OCR, and calculates confidence scores.
4. **Supabase Persistence:** The worker saves the immutable `raw_ocr_json` and parsed fields into Postgres and transitions the record to `OCR_STORED` (or `NEEDS_REVIEW` if confidence is below threshold).
5. **Core Backend Execution:** Once `OCR_STORED` (or human-approved), the **Core Backend** consumes the event, runs domain logic (calculations, validation, external APIs), and commits normalized business records.
6. **Finalization & Realtime Feedback:** The document transitions to `COMPLETED`, and **Supabase Realtime** pushes live status updates directly to the client UI.

---

## Logical Document State Lifecycle

Every document progresses through an explicit state machine stored in Supabase Postgres to prevent duplicate execution and silent failures.

```mermaid
stateDiagram-v2
    [*] --> PENDING: File uploaded & row created
    PENDING --> OCR_RUNNING: Worker locks job
    OCR_RUNNING --> OCR_STORED: Extraction >= threshold
    OCR_RUNNING --> FAILED_DLQ: OCR error / retries exhausted
    OCR_STORED --> NEEDS_REVIEW: Low confidence score
    OCR_STORED --> PROCESSING: Backend picks up job
    NEEDS_REVIEW --> PROCESSING: Reviewer approves fields
    PROCESSING --> COMPLETED: Business logic committed
    PROCESSING --> FAILED_DLQ: Backend execution error
    FAILED_DLQ --> PENDING: Manual or scheduled requeue
    COMPLETED --> [*]
```

| State | Owner | Description |
| :--- | :--- | :--- |
| `PENDING` | Client / API | Raw file stored in Supabase Storage; metadata row initialized. |
| `OCR_RUNNING` | OCR Microservice | Worker holds an active processing lock and attempt counter. |
| `OCR_STORED` | OCR Microservice | Immutable raw OCR payload and structured fields saved in Postgres. |
| `NEEDS_REVIEW` | Human Reviewer | Confidence below threshold; awaiting manual verification. |
| `PROCESSING` | Core Backend | Backend executing idempotent domain logic and external syncs. |
| `COMPLETED` | Core Backend | Final normalized records committed; workflow finished. |
| `FAILED_DLQ` | System / Ops | Retries exhausted; logged with error stage for safe replay. |

---

## Recommended Repository Structure

```text
supa-ocr-pipeline/
├── docs/
│   └── architecture-blueprint.pdf    # High-level diagrams & design decisions
├── supabase/
│   ├── migrations/                   # Tables, state enums, triggers, pgmq setup, RLS
│   ├── functions/                    # Optional Edge Functions (signed URLs / dispatchers)
│   └── config.toml                   # Local Supabase CLI config
├── services/
│   ├── ocr-worker/                   # Python OCR microservice (FastAPI / worker loop)
│   │   ├── app/
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   └── core-backend/                 # Core domain API (Node.js/TypeScript or Go)
│       ├── src/
│       ├── Dockerfile
│       └── package.json
├── web/                              # Client upload UI & human review portal
├── docker-compose.yml                # Local orchestration for services
├── .env.example                      # Shared environment variable template
└── README.md
```

---

## Getting Started

### Prerequisites

- [Supabase CLI](https://supabase.com/docs/guides/cli) & Docker
- Python 3.11+ (for the OCR Microservice)
- Node.js 20+ (or your chosen Core Backend runtime)

### 1. Clone & Configure Environment

```bash
git clone https://github.com/<your-org>/supa-ocr-pipeline.git
cd supa-ocr-pipeline
cp .env.example .env
```

Configure the required variables in `.env`:

```env
# Supabase
SUPABASE_URL=http://127.0.0.1:54321
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# OCR Microservice
OCR_CONFIDENCE_THRESHOLD=0.85
OCR_WORKER_CONCURRENCY=4

# Core Backend
BACKEND_PORT=4000
WEBHOOK_SIGNING_SECRET=your-hmac-secret
```

### 2. Start Local Supabase & Apply Migrations

```bash
supabase start
supabase db reset
```

### 3. Run the Services

```bash
# Start OCR Microservice and Core Backend
docker compose up --build
```

---

## Production Safeguards Checklist

- [ ] **Idempotent Backend Handlers:** Use `document_id + version` as an idempotency key so retried queue/webhook deliveries never create duplicate records.
- [ ] **Immutable Raw Artifacts:** Retain both the original file in Storage and `raw_ocr_json` in Postgres so parsing rules can be re-run without repeating OCR.
- [ ] **Confidence-Gated Review:** Route documents below `OCR_CONFIDENCE_THRESHOLD` to `NEEDS_REVIEW` before mutating critical domain tables.
- [ ] **Strict Security Boundaries:** Enforce Supabase RLS for end users; restrict `SUPABASE_SERVICE_ROLE_KEY` exclusively to backend workers and verify webhook HMAC signatures.
- [ ] **End-to-End Observability:** Propagate `document_id` as a `correlation_id` across upload logs, OCR workers, database rows, and backend traces.

---

## License

Distributed under the MIT License. See `LICENSE` for more information.