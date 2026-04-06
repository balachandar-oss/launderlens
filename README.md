# LaunderLens — Predictive AML Detection Platform

> *Every AML system shows what happened. LaunderLens shows what will happen.*

A full-stack, AI-powered Anti-Money Laundering detection and prediction platform built as a hackathon prototype. It combines real-time transaction monitoring, graph-based pattern matching, and predictive ghost-node visualization to forecast financial crimes before they complete.

---

## Features

### Core AML Engine
- Rule-based + ML hybrid risk scoring (0–100)
- Real-time alert generation
- Blockchain-style tamper-proof audit trail
- AI-generated case narratives (Claude / fallback template)

### Predictive Intelligence (v2.0)
- **Pattern Memory** — stores typology patterns (layering, structuring, integration) extracted from closed cases
- **Pattern Matching Engine** — partial graph similarity scoring with confidence breakdown (structure / time / transactions)
- **Ghost Node Renderer** — predicted future accounts shown as dashed purple nodes on the spider map
- **Multi-Path Prediction** — multiple future branches with probability-weighted opacity
- **Time Prediction** — estimates when the next transaction hop will occur
- **Pre-Crime SAR Generator** — auto-drafts a Suspicious Activity Report before any crime is committed
- **Pre-Crime Intervention** — recommended actions (freeze, monitor, escalate) when confidence > 75%

### Simulation Engine
- Built-in step-by-step demo simulations:
  - **Layering** (A → B → C → D) 
  - **Structuring** (A → B1, B2, B3 fan-out)
- Triggers pattern match & ghost nodes after step 2
- Auto-generates SAR draft

### Multi-Role Workflow
- **Analyst** — flag accounts, run simulations, view predictions
- **Supervisor** — review escalations, approve/reject with accountability logging, see panic alerts
- **Bank Officer** — compliance portal with flagged accounts, SAR reports, transaction history

### Workflow Intelligence
- Reflag detection (risk escalates on repeated flags)
- Supervisor accountability (forced explanation on 2nd rejection)
- Suspicious supervisor detection
- AI vs Analyst conflict alerts
- Panic alerts when risk score > 80

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + Vite 5, Vanilla CSS, Framer Motion |
| Backend | FastAPI (Python), Uvicorn |
| Graph | Custom SVG spider map with ghost node overlay |
| ML | Logistic regression (in-process, no external API) |
| Auth | Token-based (in-memory, demo-grade) |
| Audit | SHA-256 blockchain-style hash chain |
| AI | Anthropic Claude (optional) / template fallback |

---

## Quick Start

### Prerequisites
- Node.js 20+
- Python 3.11+

### Backend
\\\ash
cd backend
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000
\\\

### Frontend
\\\ash
cd frontend
npm install
npm run dev
\\\

Open http://127.0.0.1:5173

### Login Credentials (Demo)
| Role | Email |
|------|-------|
| Analyst | analyst@xepa.local |
| Supervisor | supervisor@xepa.local |
| Bank Officer | bank@xepa.local |

---

## Environment Variables

Copy \.env.example\ to \.env\ and configure:

\\\
VITE_API_BASE_URL=http://127.0.0.1:8000
ANTHROPIC_API_KEY=           # Optional: enables Claude AI narratives
ANTHROPIC_MODEL=claude-sonnet-4-20250514
\\\

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/login | Authenticate user |
| GET | /api/cases | List accessible cases |
| GET | /api/patterns | Stored AML typology patterns |
| POST | /api/patterns/match | Run predictive pattern matching |
| POST | /api/sar/generate | Auto-generate SAR draft |
| GET | /api/bank/cases | Bank compliance portal |
| GET | /api/flow/status | Panic alerts & workflow state |

---

## License

MIT — Built for demonstration purposes. Not for production financial compliance use.
