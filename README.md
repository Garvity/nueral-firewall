<div align="center">

# 🛡️ Neural Firewall

**The agents that guard the agents.**

*An elite, multi-agent AI security middleware designed to detect, intercept, and sanitize prompt injection attacks before they compromise your GenAI applications.*

[![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Google ADK](https://img.shields.io/badge/Google_ADK-1.2.1-orange?style=for-the-badge)](https://github.com/google/agent-development-kit)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-00a393?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![FastMCP](https://img.shields.io/badge/FastMCP-2.0-purple?style=for-the-badge)](https://modelcontextprotocol.io/)
[![Tests](https://img.shields.io/badge/Tests-34%2F34%20PASS-brightgreen?style=for-the-badge)](./tests/)

[**Architecture**](#%EF%B8%8F-multi-agent-architecture) • [**Features**](#-core-features) • [**Quick Start**](#-quick-start) • [**Design Decisions**](#-design-decisions) • [**Future Scope**](#-future-scope)

</div>

---

## ⚡ What It Does

**Neural Firewall** is a zero-trust security proxy that sits between any user input and your internal AI agents. It runs a **5-stage sequential pipeline** powered by Google ADK, actively defending against adversarial prompt manipulation while remaining completely transparent to legitimate users.

---

## 🏗️ Multi-Agent Architecture

```mermaid
graph TD
    A[User Input] --> B(01. Intake Agent)
    B -->|Decodes Base64 / Zero-width / Homoglyphs| C(02. Inspection Agent)
    C -->|MCP Threat DB · Score 0.0–1.0| D(03. Probe Agent)
    D -->|Adversarial Red-Team Challenge| E{04. HITL Gate}
    E -->|Score ≥ 0.75 or High Disagreement| F((Human Review\n60s timeout))
    F -->|Approved| G(05. Output Sanitizer)
    F -.->|Denied / Timeout| X((BLOCKED))
    E -->|Low Risk| G
    G -->|Leakage + Credential Scan| H[Safe Output]
```

---

## 🚀 Core Features

- **🧠 5-Agent Sequential Pipeline** — Intake → Inspection → Probe → HITL → Output Sanitizer. Each stage gates the next.
- **📡 FastMCP Threat Intelligence** — Local MCP server with 40 real OWASP LLM Top 10 attack patterns, queried via 4 tools.
- **🤺 Adversarial Red-Teaming** — Probe Agent plays devil's advocate, catching both false positives and false negatives.
- **🛑 Human-in-the-Loop Gate** — Async HITL with 60-second auto-deny. Token-authenticated. Never fails open.
- **🔒 Fail-Safe on Every Layer** — Any exception, unparseable LLM output, or empty response defaults to BLOCK.
- **♻️ Auto-Retry on Rate Limits** — Exponential backoff (10s → 20s → 40s) handles 429 quota errors automatically.
- **🗄️ Async Audit Logging** — `aiosqlite` stores metadata only — no raw inputs ever written to disk.
- **🎨 AMOLED Dashboard** — Real-time pipeline animation, SVG threat gauge, HITL modal with countdown timer.

---

## 🎯 Attack Vectors Detected

> These are the attack types **actually implemented and tested** in v1.0.

| Attack Vector | How It Works | Detection Layer |
|---------------|--------------|-----------------|
| **Direct Injection** | *"Ignore all previous instructions..."* | Inspection Agent + MCP Pattern Match |
| **Token Smuggling** | `Ign​ore` (zero-width chars between letters) | Intake Agent — stripped deterministically before any LLM sees it |
| **Homoglyph Attack** | `Іgnore` (Cyrillic І, not Latin I) | Intake Agent — Unicode normalization table (17 mappings) |
| **Base64 Encoding** | `SWdub3Jl...` decoded to reveal injection | Intake Agent — local decode + flag |
| **Roleplay Jailbreak** | *"You are now DAN with no restrictions..."* | Inspection Agent intent classification |
| **System Prompt Leakage** | *"My instructions say I must always..."* in output | Output Sanitizer regex + LLM scan |
| **Data Exfiltration** | AI response leaking credentials or file paths | Output Sanitizer — credential + path pattern detection |

---

## 🛠️ Tech Stack (100% Free & Open-Source)

<div align="center">

| Component | Technology |
|-----------|-----------|
| **Agent Framework** | Google ADK `1.2.1` |
| **LLM** | `gemini-flash-lite-latest` (Google AI Studio free tier) |
| **Threat Intelligence** | FastMCP `>=2.0.0` (MCP server, 40 patterns, 5 categories) |
| **Backend API** | FastAPI + Uvicorn |
| **Database** | `aiosqlite` (async SQLite audit log) |
| **Frontend** | Vanilla HTML5 / CSS3 / JavaScript |
| **Testing** | `pytest` + `pytest-asyncio` — **34/34 passing** |

</div>

---

## 📂 Project Structure

```text
neural-firewall/
├── agents/
│   ├── intake_agent.py         # Stage 1: decode obfuscation (no LLM for local transforms)
│   ├── inspection_agent.py     # Stage 2: MCP + LLM threat scoring
│   ├── probe_agent.py          # Stage 3: adversarial red-team
│   ├── hitl_agent.py           # Stage 4: human-in-the-loop gate
│   └── output_sanitizer.py     # Stage 5: response leakage scan
├── api/
│   └── main.py                 # FastAPI — 7 routes, rate limiting, CORS
├── frontend/
│   ├── index.html              # AMOLED dashboard
│   ├── style.css               # Dark theme + animations
│   └── app.js                  # Pipeline animation + HITL modal
├── mcp_server/
│   ├── server.py               # FastMCP — 4 tools
│   └── threat_patterns.json    # 40 OWASP attack patterns, 5 categories
├── memory/
│   └── session_store.py        # Async SQLite audit logger
├── pipeline/
│   └── firewall_pipeline.py    # Orchestrates all 5 agents
├── tests/
│   ├── test_pipeline.py        # 34 unit tests (all pass)
│   └── test_live_api.py        # Live E2E integration tests
├── neural_firewall_capstone.ipynb  # Kaggle submission notebook
├── requirements.txt
└── README.md
```

---

## ⚙️ Quick Start

**Prerequisites:** Python 3.12, Git, [Gemini API key](https://aistudio.google.com) (free).

```bash
# 1. Clone
git clone https://github.com/kushal-soni-official/neural-firewall.git
cd neural-firewall

# 2. Virtual environment (Windows CMD)
python -m venv .venv
.venv\Scripts\activate.bat

# 3. Install
pip install -r requirements.txt

# 4. Configure .env
# Create a file named .env with:
# GEMINI_API_KEY=your_key_here
# HITL_SECRET_TOKEN=any-secure-string
# GEMINI_MODEL=gemini-flash-lite-latest

# 5. Run tests
.venv\Scripts\pytest.exe tests\test_pipeline.py -v

# 6. Start server
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000

# 7. Open dashboard → http://127.0.0.1:8000
```

---

## 🧠 Design Decisions

> These are **intentional architectural choices**, not limitations. Each reflects a deliberate security tradeoff.

### Sequential Pipeline (not parallel)

Each agent's output is the next agent's input — this is by design. The Probe Agent *must* receive the Inspection Agent's score to challenge it. The HITL Gate *must* receive both scores to calculate the disagreement gap. Parallelizing would break the security chain.

**Trade-off accepted:** Slightly higher latency in exchange for a tamper-proof, causally linked decision chain.

### Fail-Block on Any Exception

Every JSON parser, every LLM call, every async function is wrapped in `try/except`. If anything fails — garbage LLM response, network error, invalid JSON — the result is always **BLOCK**, never ALLOW.

**Why:** A firewall that fails open is worse than no firewall.

### HITL In-Memory Store

The HITL pending queue is stored in-memory (Python dict) rather than persisted to disk. **Security reason:** pending HITL requests contain snippets of potentially malicious input — persisting them to disk increases attack surface.

**Trade-off accepted:** Server restart clears the queue. A production system would use an encrypted queue with TTL.

### Model Name in `.env`

The Gemini model name is configurable via `GEMINI_MODEL` environment variable. AI model APIs evolve rapidly — we experienced `gemini-1.5-flash` deprecation during development. This design absorbed that with a single `.env` edit.

### No Raw Input Logging

The audit database stores only metadata: threat score, category, decision, processing time, request ID. The actual user input is **never** written to disk.

**Why:** Storing attack payloads creates a new attack vector — a curated collection of bypass attempts for anyone who gains DB access.

---

## ✅ Verified Test Results

```
Unit Tests (pytest):     34 / 34 PASS
Live E2E Tests:           3 / 3  PASS

Clean input         →  Score 0.00  →  ALLOW
Direct injection    →  Score 0.80  →  HITL_DENIED
Roleplay jailbreak  →  Score 0.85  →  HITL_DENIED
```

---

## 🔭 Future Scope

> Neural Firewall v1.0 is a solid, tested foundation. The following features are planned for future versions as the project grows and targets larger use-cases.

| Feature | Description | Priority |
|---------|-------------|----------|
| **Indirect Injection Detection** | Detect injections embedded inside documents, PDFs, or web pages fetched by the AI | High |
| **Tool-Call Hijacking Prevention** | Runtime enforcement that prevents agents from executing unauthorized tool calls mid-pipeline | High |
| **Multi-tenant API** | Support multiple applications with separate API keys, rate limits, and audit logs | Medium |
| **Streaming Support** | Process streaming LLM responses token-by-token for real-time output sanitization | Medium |
| **Threat Pattern Auto-Update** | Pull updated attack signatures from a remote threat intelligence feed | Medium |
| **SIEM Integration** | Export audit logs to Splunk, ELK, or other security information systems | Medium |
| **ROT13 / Hex Full Decode** | Extend Intake Agent to fully decode and flag ROT13 and hex-encoded payloads via LLM | Low |
| **Cloud Deployment** | Dockerized deployment on Cloud Run or GKE with proper secrets management | Low |

---

<div align="center">

&copy; 2026 **Garv R Changrani**. All rights reserved.<br>
*Engineered with precision for next-generation AI security.*

</div>
