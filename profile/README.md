# Welcome to AIBO Assistant 👋

**AIBO** is an enterprise-grade, privacy-first personal assistant ecosystem that unifies natural language intent understanding, scheduling with conflict prevention, multi-user project Kanban boards, task management, personal journaling, and proactive notification intelligence with strict monotonic deadlines and durable confirmation safety.

---

## 🏛️ Ecosystem Repositories

| Repository | Responsibility & Technology | Status |
| :--- | :--- | :---: |
| [**`AIBO-BACKEND`**](https://github.com/AIBO-ASSISTANT/AIBO-BACKEND) | **API Perimeter Gateway & State Manager**<br>Node 22 / Express 5 / TypeScript / Mongoose 9.6 / BullMQ / Redis / Socket.io 4. Authoritative persistence for Users, Sessions, Tasks, Schedules, Projects, and Notifications. | ![Status](https://img.shields.io/badge/status-production--ready-success) |
| [**`AIBO-FRONTEND`**](https://github.com/AIBO-ASSISTANT/AIBO-FRONTEND) | **Interactive Web Application**<br>React 19 / Vite 8 / TypeScript / Zustand 5 / Recharts / Tailwind CSS. Features real-time WebSocket updates, multi-tab sync, dark/light themes, and responsive views. | ![Status](https://img.shields.io/badge/status-production--ready-success) |
| [**`AIBO-ENGINE-V1.0`**](https://github.com/AIBO-ASSISTANT/AIBO-ENGINE-V1.0) | **Cognitive AI Brain & LLM Gateway**<br>Python 3.11+ / FastAPI / Pydantic 2 / Structlog. Resilient multi-provider gateway (Gemini Flash, OpenAI GPT-4o-mini, Local Ollama Qwen2.5) with circuit breaking, deterministic fallback, and HMAC confirmation safety. | ![Status](https://img.shields.io/badge/status-production--ready-success) |
| [**`.github`**](https://github.com/AIBO-ASSISTANT/.github) | **Engineering Governance & Operations Hub**<br>Central architecture specifications, ADRs, production runbooks, testing evidence (814+ tests verified), and onboarding guides. | ![Status](https://img.shields.io/badge/status-authoritative-blue) |

---

## ⚡ Key Architectural Capabilities

1. **Multi-Provider LLM Gateway with Local Ollama Support**:
   - Primary: Google Gemini Flash (fast reasoning, low latency).
   - Secondary Cloud Fallback: OpenAI GPT-4o-mini (circuit breaker failover).
   - Local Offline Inference: Local Ollama running `qwen2.5:7b` (full data sovereignty and offline privacy).
   - Deterministic Fallback: Resilient rule engine ensuring zero total outages.
2. **Canonical Orchestration Pipeline (`POST /orchestrate`)**:
   - Monotonic timeout budgeting (enforcing strict sub-30s execution ceilings).
   - Three-tier authorization: `AUTO_EXECUTE`, `ASK_PERMISSION`, and `REQUIRE_CONFIRMATION`.
   - Record-bound HMAC-SHA256 tokens preventing replay attacks and double execution.
3. **Dual-Channel Real-Time Notifications**:
   - Authoritative persistence in MongoDB before delivery.
   - Sub-50ms instant push to active browser tabs via private Socket.io rooms.
   - BullMQ Redis background scheduler with quiet hours suppression and category filtering.
4. **Authoritative Persistence & Zero Database Leakage**:
   - Consolidated Mongoose 9.6 schemas on MongoDB 6+ replica set (`rs0`) with multi-document ACID transactions.
   - Cognitive Engine has zero direct database credentials; state mutations flow strictly through authenticated backend validation.

---

## 🚀 Quick Start (Docker Compose)

Clone the repositories and run the full stack locally:

```powershell
# 1. Clone repositories
git clone https://github.com/AIBO-ASSISTANT/.github.git
git clone https://github.com/AIBO-ASSISTANT/AIBO-BACKEND.git
git clone https://github.com/AIBO-ASSISTANT/AIBO-FRONTEND.git
git clone https://github.com/AIBO-ASSISTANT/AIBO-ENGINE-V1.0.git

# 2. Configure environment
cp .env.example .env

# 3. Spin up full stack
docker compose up -d

# 4. Pull local LLM model
docker exec -it aibo-ollama ollama pull qwen2.5:7b

# 5. Access AIBO in your browser
# Frontend: http://localhost:8080
# Backend Health: http://localhost:5000/api/v1/health/ready
# Engine Health: http://localhost:5001/ready
```

---

## 📖 Key Documentation Links

- 📊 **[Investor Scope & Architecture Document](https://github.com/AIBO-ASSISTANT/.github/blob/main/docs/product/AIBO_V1_INVESTOR_SCOPE_DOCUMENT.md)**
- 📘 **[Developer Onboarding Guide](https://github.com/AIBO-ASSISTANT/.github/blob/main/onboarding/README.md)**
- 🐳 **[Docker & Local Ollama Setup Manual](https://github.com/AIBO-ASSISTANT/.github/blob/main/onboarding/docker-setup.md)**
- 🛠️ **[Operational Runbooks Index](https://github.com/AIBO-ASSISTANT/.github/blob/main/operations/README.md)**
- 📑 **[Canonical Orchestration Contract](https://github.com/AIBO-ASSISTANT/.github/blob/main/releases/V1.0_ORCHESTRATION_CONTRACT.md)**
- 🧪 **[Test Verification & Evidence Matrix](https://github.com/AIBO-ASSISTANT/.github/blob/main/testing/README.md)**
- 🏛️ **[Architecture Decision Records (ADRs)](https://github.com/AIBO-ASSISTANT/.github/blob/main/adr/README.md)**

---

## 🛡️ License

This ecosystem is governed under the [MIT License](https://github.com/AIBO-ASSISTANT/.github/blob/main/LICENSE).
