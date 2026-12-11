# Multi-Tenant WhatsApp AI Sales & Inbox Platform

## 1. Execution Order (CRITICAL)
Build and verify the **Backend & AI System FIRST** (Stage 1), and **ONLY build the React UI (Stage 2)** after the Node.js backend, PostgreSQL schema, Redis debounce pipeline, and Python CrewAI service pass all verification checks.

## 2. Monorepo & Existing `python_backend` Layout
```text
../python_backend/          # Port 8000: Python 3.12 + FastAPI + CrewAI + Pydantic + fastembed + psycopg
├── venv/                   # Existing local virtual environment (DO NOT delete or overwrite)
├── main.py                 # FastAPI entrypoint (/health, /api/v1/embed, /api/v1/chat/turn)
├── crew.py                 # CrewAI 3-agent setup using OpenCode LLM
├── tools.py                # @tool functions (search_product_catalog, update_session_state, finalize_order)
├── db.py                   # psycopg connection pool, pgvector hybrid search, atomic order TX
├── embeddings.py           # fastembed BAAI/bge-small-en-v1.5 (384 dims)
├── schemas.py              # Pydantic request/response & order math models
├── requirements.txt
└── Dockerfile

whatsapp-ai-platform/
├── apps/
│   ├── api/                # Port 4000: Node.js 20 + Fastify + TypeScript + Drizzle ORM + BullMQ + socket.io
│   └── web/                # Port 3000: React 18 + Vite + TypeScript + Tailwind CSS + socket.io-client
├── docker-compose.yml
├── CLAUDE.md
└── .env
```
- **Python Environment Rules:**
  - Write all Python service files directly inside `../python_backend/` alongside the existing `venv/`.
  - Load `../whatsapp-ai-platform/.env` in `main.py` using `python-dotenv` (`load_dotenv("../whatsapp-ai-platform/.env")`, falling back to environment variables in Docker).
  - Run all Python syntax and import checks using `../python_backend/venv/bin/python`.
- **`docker-compose.yml`:** Runs `postgres` (`pgvector/pgvector:pg16`), `redis` (`redis:7-alpine`), `api` (`./apps/api`), `ai-service` (`build: ../python_backend`), and `web` (`./apps/web`). Override container URLs via Docker `environment:` (`DATABASE_URL=postgresql://app:devpassword@postgres:5432/whatsapp_ai`, `REDIS_URL=redis://redis:6379`, `AI_SERVICE_URL=http://ai-service:8000`) so `.env` works both locally (`localhost`) and in Docker.

## 3. Database Schema (`apps/api` — Drizzle ORM + PostgreSQL 16)
Run `CREATE EXTENSION IF NOT EXISTS vector;` before applying schema. Use `drizzle-orm/pg-core` (`vector('embedding', { dimensions: 384 })`).
1. **`tenants`**: `id` (UUID PK), `owner_user_id` (varchar), `business_name` (varchar), `waba_id` (varchar unique), `phone_number_id` (varchar unique), `access_token_encrypted` (text), `system_tone_config` (jsonb default `'{"persona":"helpful sales assistant","currency":"LKR"}'`), `created_at` (timestamptz).
2. **`products`**: `id` (UUID PK), `tenant_id` (UUID FK -> `tenants.id` cascade), `name` (varchar), `category` (varchar), `price` (numeric 10,2), `description` (text), `stock_status` (varchar default `'in_stock'`), `embedding` (`vector(384)`), `updated_at` (timestamptz). Add HNSW or IVFFlat cosine index on `embedding`.
3. **`conversations`**: `id` (UUID PK), `tenant_id` (UUID FK -> `tenants.id` cascade), `customer_phone` (varchar), `customer_bsuid` (varchar nullable), `customer_name` (varchar nullable), `ai_active` (boolean default `true`), `last_customer_msg_at` (timestamptz), `created_at` (timestamptz). Unique index on `(tenant_id, customer_phone)`.
4. **`messages`**: `id` (UUID PK), `conversation_id` (UUID FK -> `conversations.id` cascade), `wamid` (varchar unique), `sender_type` (`'customer' | 'ai' | 'human_agent'`), `content` (text), `media_url` (text nullable), `created_at` (timestamptz).
5. **`session_states`**: `conversation_id` (UUID PK FK -> `conversations.id` cascade), `active_products` (jsonb default `'[]'`, max 5 items), `draft_order` (jsonb default `'{"items":[],"customer_name":null,"contact_phone":null,"delivery_address":null,"notes":null}'`), `rolling_summary` (text default `''`), `updated_at` (timestamptz).
6. **`orders`**: `id` (UUID PK), `tenant_id` (UUID FK -> `tenants.id` cascade), `conversation_id` (UUID FK -> `conversations.id`), `customer_name` (varchar), `customer_phone` (varchar), `delivery_address` (text), `items` (jsonb), `total_amount` (numeric 10,2), `status` (`'confirmed' | 'processing' | 'completed' | 'cancelled'` default `'confirmed'`), `created_at` (timestamptz).

## 4. Stage 1 — Backend & AI System Rules (`apps/api` + `../python_backend`)
- **Meta Cloud API v27.0 + Mock Mode (`META_MOCK_MODE=true`):**
  - `GET /api/v1/webhooks/whatsapp`: Verify `hub.mode === 'subscribe'` and `hub.verify_token === process.env.META_WEBHOOK_VERIFY_TOKEN`, returning `hub.challenge`.
  - `POST /api/v1/webhooks/whatsapp`: Return `200 OK` within 200ms and process asynchronously.
  - `POST /api/v1/dev/simulate-incoming`: Accepts `{ phone_number_id, customer_phone, customer_name, text }`, generates a unique `wamid`, and routes through the exact same ingestion pipeline.
  - Outbound sender: When `META_MOCK_MODE=true`, save outbound message to `messages`, broadcast via Socket.io, and log `[MOCK WHATSAPP SEND]`. When `false`, `POST https://graph.facebook.com/v27.0/{phone_number_id}/messages`.
- **Idempotency & 2.5s BullMQ Debounce:**
  1. Deduplicate incoming messages via Redis `SET idemp:wamid:{wamid} 1 EX 86400 NX`.
  2. Upsert `conversations` & `session_states`, insert customer message into `messages`, and emit `message:new` to Socket.io room `tenant:{tenant_id}`.
  3. Append message text to Redis list `debounce:msgs:{conversation_id}`. Remove any existing delayed BullMQ job `debounce-{conversation_id}` and enqueue a new delayed job `debounce-{conversation_id}` with `delay: 2500`.
  4. When the BullMQ worker runs: atomically read & delete `debounce:msgs:{conversation_id}`, join lines with `\n`, check `conversations.ai_active` (abort if `false`), fetch last 12 messages + `session_states`, and `POST` to `${AI_SERVICE_URL}/api/v1/chat/turn`.
  5. Save returned `reply_text` as `sender_type: 'ai'`, send via WhatsApp sender, and emit `message:new`, `session:updated`, and (if `order_created`) `order:created` via Socket.io.
- **HITL & REST Endpoints:**
  - `GET /api/v1/conversations` (with latest message + `session_states`), `GET /api/v1/conversations/:id/messages`
  - `POST /api/v1/conversations/:id/messages`: Manual human reply (`sender_type: 'human_agent'`), sets `conversations.ai_active = false`, sends to customer, and broadcasts via Socket.io.
  - `PATCH /api/v1/conversations/:id/ai-toggle`: Toggles `conversations.ai_active` (`{ ai_active: boolean }`).
  - `GET/POST/PUT/DELETE /api/v1/products` & `POST /api/v1/products/bulk` (CSV/JSON upload for `name, category, price, description` -> calls `${AI_SERVICE_URL}/api/v1/embed` to store `embedding`).
  - `GET /api/v1/orders` & `PATCH /api/v1/orders/:id/status`.
- **Startup Seed:** Run migrations and seed 1 demo merchant (`business_name: "Demo Store"`, `phone_number_id: "100000000000001"`, `waba_id: "200000000000001"`) plus 5 sample products (with embeddings) if `tenants` is empty.
- **Python CrewAI Service (`../python_backend`):**
  - Configure CrewAI LLM for OpenCode:
    ```python
    llm = LLM(
        model=f"openai/{os.getenv('OPENAI_MODEL_NAME', 'muse-ember-1.1-free')}",
        base_url=os.getenv("OPENAI_API_BASE", "[https://opencode.ai/inference/openai/v1](https://opencode.ai/inference/openai/v1)"),
        api_key=os.getenv("OPENAI_API_KEY"),
        temperature=0.3,
    )
    ```
  - Set `memory=False` on `Crew(...)`. Use `fastembed` (`TextEmbedding("BAAI/bge-small-en-v1.5")`, 384 dims) in `embeddings.py` for `POST /api/v1/embed` and inside `search_product_catalog`.
  - **Single-Pass Multilingual Rule (NO separate Language Agent):** Embed strict rules in every agent backstory to detect the customer's exact language, script, and tone (English, Sinhala, Tamil, Singlish, or Tanglish) and reply strictly in that same style.
  - **Three Agents:**
    1. `General Sales Coordinator` (Manager): Handles greetings/FAQs and delegates product questions to `Product Specialist` and checkout/order requests to `Order Fulfillment Specialist`.
    2. `Product Specialist`: Uses `@tool search_product_catalog(tenant_id, query)` (hybrid `pgvector` `<=>` + SQL `ILIKE`, top 5 products) and `@tool update_session_state(conversation_id, active_products_json, draft_order_json)` (keeps sliding window of up to 5 `active_products`; NEVER wipes `messages` or prior `draft_order` fields on product switch).
    3. `Order Fulfillment Specialist`: Uses `update_session_state` and `@tool finalize_order(tenant_id, conversation_id, customer_name, contact_phone, delivery_address, items_json)` (validates stock in PostgreSQL, computes exact totals with `Decimal`, inserts into `orders`, resets `draft_order`, returns receipt JSON).

## 5. Stage 2 — React Merchant Dashboard & Brand Color System (`apps/web`)
Build `apps/web` **ONLY AFTER Stage 1 is complete and verified**.
- **Strict Brand Color Palette (Configure in `tailwind.config.ts` & CSS variables):**
  - `doctor`: `#f9f9f9` — Main canvas background, chat wallpaper surface, and light card fills.
  - `purple-veil`: `#d5d6df` — Subtle borders, panel dividers, input outlines, secondary surfaces, and incoming customer message bubbles.
  - `ginger-milk`: `#f8a959` — Warm highlight accent, `AI Paused` status badge, pending `draft_order` indicators, and attention alerts.
  - `indian-ocean`: `#85b7a1` — Soft sage secondary accent, AI-generated message bubble tint (`#85b7a1`/20 with `#85b7a1` border), and active product tags.
  - `green-teal`: `#0fb96f` — Primary brand action color, `AI Active` live status pill, Send button, confirmed order badge, and active navigation indicator.
  - `umbra`: `#211f1e` — Primary dark typography, high-contrast headers, dark navigation rail, and human-agent message bubbles.
- **Views:** Navigation rail (`#211f1e` Umbra) switching between **Inbox**, **Product Catalog**, and **Orders**.
- **Three-Pane Inbox:**
  - **Left Pane:** Searchable conversation list (`#f9f9f9` surface, `#d5d6df` dividers) with customer name/phone, last message preview, 24h Meta service window countdown badge, and `AI Active` (`#0fb96f`) / `AI Paused` (`#f8a959`) pill.
  - **Center Pane:** WhatsApp-style chat timeline styling `customer` (left, `#d5d6df`), `ai` (right, `#85b7a1` accent + `AI` tag), and `human_agent` (right, `#211f1e` with `#f9f9f9` text); manual message composer (auto-pauses AI on send) + Resume AI button (`#0fb96f`); collapsible **"Customer WhatsApp Simulator"** bar at top when mock mode is active.
  - **Right Drawer:** Live Session Inspector displaying `active_products`, `draft_order` progress fields (`#f8a959` pending vs `#0fb96f` ready), and past `orders` for that customer updating live via Socket.io.
- **Catalog & Orders Views:** Product CRUD table + CSV/JSON uploader (`Name, Category, Price, Description`); Orders table with status dropdown.

## 6. Verification Gates
- **Stage 1 Gate (Must pass before starting UI):**
  1. `docker compose config` passes with zero errors.
  2. `apps/api` passes `npx tsc --noEmit`.
  3. `../python_backend` passes `../python_backend/venv/bin/python -m py_compile` on all `.py` files (excluding `venv/`).
- **Stage 2 Gate:**
  4. `apps/web` passes `npm run build` with zero TypeScript or Vite bundling errors.