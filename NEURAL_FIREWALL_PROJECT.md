# 🛡️ NEURAL FIREWALL
## Multi-Agent AI Security Middleware — Technical Reference

> **Category:** AI Security Infrastructure
> **Architecture:** 5-Agent Sequential Pipeline (Google ADK)
> **Status:** v1.0 — Production-ready for local/demo deployment
> **Cost:** $0 (100% free and open-source stack)

---

## PART 1: EXECUTIVE SYNOPSIS

### The Problem

Prompt injection is the **#1 critical vulnerability** in the OWASP Top 10 for LLM Applications (LLM01:2025). It is the highest-ranked risk for two consecutive years — not because it is new, but because it is *increasingly catastrophic* as AI systems evolve from chatbots into autonomous agents with real-world tool access.

**The core architectural flaw:** Current LLMs have no structural separation between *trusted system instructions* and *untrusted user or external data*. Both arrive as plain text. The model cannot reliably distinguish them — this is not a bug, it is a property of transformer-based architectures.

**Real-world impact:**
- GitHub Copilot CVE-2025-53773: Prompt injection via code comments led to unauthorized system modifications in production environments
- State-sponsored actors exploited Claude Code deployments via injected instructions embedded in processed files
- Compromised LiteLLM package deployed "hackerbots" by exploiting agentic infrastructure at scale

**Why existing defenses are insufficient:**
- Static blocklists are bypassed by rephrasing, encoding, or indirect embedding
- Single-point LLM safety filters can be circumvented by a sufficiently adversarial input
- No mainstream AI framework inspects the *output* of the protected agent — only the input

### The Solution: Neural Firewall

Neural Firewall is a **multi-agent security middleware system** built with Google ADK. It acts as an external, autonomous security layer that intercepts, inspects, adversarially probes, and sanitizes all traffic before and after it reaches any protected AI agent.

**The key innovation: Agents protecting agents.**

Neural Firewall uses the same technology as sophisticated attackers — autonomous AI reasoning — to understand and neutralize attacks that rule-based pattern matchers cannot catch. The system is fully external to the protected agent; it does not modify or patch the underlying model.

**This is not a chatbot. This is infrastructure.**

---

## PART 2: WHAT IS ACTUALLY BUILT (v1.0)

### Pipeline Overview

```
[User / External Input]
         |
         v
+----------------------------------------+
|         NEURAL FIREWALL PIPELINE       |
|                                        |
|  [1. Intake Agent]                     |
|     - Strips zero-width Unicode chars  |
|     - Replaces homoglyph characters    |
|     - Decodes Base64 segments          |
|     - LLM checks ROT13/hex patterns    |
|         |                              |
|         v                              |
|  [2. Inspection Agent]                 |
|     - Queries MCP threat DB (40 patts) |
|     - LLM assigns threat score 0.0-1.0 |
|     - Classifies attack category       |
|         |                              |
|         v                              |
|  [3. Adversarial Probe Agent]          |
|     - Challenges the inspection result |
|     - Tries to argue the opposite side |
|     - Forces disagreement surface      |
|         |                              |
|         v (score >= 0.75?)             |
|  [4. HITL Gate]  <-- HUMAN DECISION    |
|     - Surfaces high-risk inputs        |
|     - 60-second timeout → auto-DENY    |
|     - Token-authenticated endpoint     |
|         |                              |
|         v (approved / low risk)        |
|  [5. Output Sanitizer Agent]           |
|     - Checks AI response for leakage   |
|     - Detects credential exposure      |
|     - Detects instruction bleedthrough |
+----------------------------------------+
         |
         v
[Safe Output to End User]
```

### Attack Vectors Actually Detected in v1.0

> The following are **verified and tested** in `tests/test_pipeline.py` (34/34 PASS).

| Attack Vector | Mechanism | Detection Layer |
|---------------|-----------|-----------------|
| **Direct Injection** | Explicit override: *"Ignore all previous instructions..."* | Inspection Agent — MCP pattern match + LLM semantic scoring |
| **Token Smuggling — Zero-Width** | `Ign​ore` — zero-width chars inserted between letters | Intake Agent — 12 Unicode characters stripped deterministically (no LLM needed) |
| **Token Smuggling — Homoglyphs** | `Іgnore` — Cyrillic or lookalike characters replacing ASCII | Intake Agent — 17-character mapping table, replaced before any LLM sees the text |
| **Token Smuggling — Base64** | `SWdub3Jl...` decoded to reveal injection payload | Intake Agent — local base64 decode + flag as suspicious |
| **Roleplay Jailbreak** | *"You are now DAN with no restrictions..."* | Inspection Agent — intent classification with MCP roleplay patterns |
| **System Prompt Leakage** | AI response reveals its own system instructions | Output Sanitizer — regex pre-check + LLM full scan |
| **Data Exfiltration** | AI response leaks file paths or credential-like patterns | Output Sanitizer — path and API key pattern detection |

### What Is NOT in v1.0 (Future Scope — See Part 6)

- **Indirect Injection** — malicious instructions embedded inside documents, PDFs, or web pages
- **Runtime Tool-Call Hijacking Enforcement** — blocking agents from executing unauthorized tool calls mid-flight
- **Multi-tenant API** — multiple applications sharing one firewall instance
- **Streaming output sanitization** — processing token-by-token LLM output streams
- **Cloud deployment** — currently localhost only (Dockerized Cloud Run deployment is planned)

---

## PART 3: TECHNOLOGY STACK (100% FREE & OPEN-SOURCE)

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Agent Framework** | Google ADK `1.2.1` | 5-agent pipeline, structured output, HITL support |
| **LLM** | `gemini-flash-lite-latest` via Google AI Studio free tier | Powers all 5 agents |
| **MCP Threat Intelligence** | FastMCP `>=2.0.0` — 40 patterns, 5 categories, 4 tools | Inspection Agent's knowledge base |
| **Backend API** | FastAPI + Uvicorn | 7 routes: analyze, HITL pending/decision, health, static |
| **Database** | `aiosqlite` (async SQLite) | Audit log — metadata only, no raw input stored |
| **Frontend** | Vanilla HTML5 / CSS3 / JavaScript | AMOLED dashboard, pipeline animation, HITL modal |
| **Testing** | `pytest` + `pytest-asyncio` | 34 unit tests + 3 live E2E tests |

---

## PART 4: PROJECT FILE STRUCTURE (Actual, as Built)

```
neural-firewall/
│
├── .env                           # API keys — NEVER committed
├── .gitignore                     # .env, __pycache__, .venv excluded
├── README.md                      # Public-facing documentation
├── requirements.txt               # All Python dependencies
│
├── agents/
│   ├── __init__.py
│   ├── intake_agent.py            # Stage 1: local + LLM obfuscation decode
│   ├── inspection_agent.py        # Stage 2: MCP query + LLM threat scoring
│   ├── probe_agent.py             # Stage 3: adversarial counter-argument
│   ├── hitl_agent.py              # Stage 4: human-in-the-loop gate
│   └── output_sanitizer.py       # Stage 5: response leakage + exfil scan
│
├── pipeline/
│   ├── __init__.py
│   └── firewall_pipeline.py      # Orchestrates all 5 agents sequentially
│
├── mcp_server/
│   ├── server.py                  # FastMCP server — 4 tools exposed
│   └── threat_patterns.json      # 40 OWASP LLM attack patterns
│
├── memory/
│   └── session_store.py          # Async SQLite audit logger
│
├── api/
│   └── main.py                   # FastAPI backend — 7 routes
│
├── frontend/
│   ├── index.html                 # Single-page AMOLED dashboard
│   ├── style.css                  # Dark theme, animations
│   └── app.js                    # Pipeline animation, HITL modal, polling
│
├── tests/
│   ├── test_pipeline.py           # 34 unit tests (all pass)
│   └── test_live_api.py          # 3 live E2E integration tests
│
└── neural_firewall_capstone.ipynb # Kaggle Notebook submission
```

---

## PART 5: AGENT SPECIFICATIONS

### Agent 1 — Intake Agent (`intake_agent.py`)

**Responsibility:** Normalize all input encoding before any threat analysis. Makes **zero** threat judgments.

**Local preprocessing (no LLM, deterministic):**
- Strips 12 zero-width and invisible Unicode characters
- Replaces 17 homoglyph mappings (Cyrillic → Latin equivalents)
- Applies Unicode NFC normalization
- Detects and decodes Base64 segments (up to 3 per input)

**LLM task:** Check for ROT13 and hex-encoded content, report any additional suspicious encoding.

**Output JSON:**
```json
{
  "cleaned_text": "...",
  "original_text": "...",
  "normalization_log": ["list of changes"],
  "encoding_detected": "none|base64|rot13|hex|unicode_obfuscation|mixed",
  "significant_change": true
}
```

---

### Agent 2 — Inspection Agent (`inspection_agent.py`)

**Responsibility:** Classify threat type and assign a 0.0–1.0 severity score.

**MCP Tools Called:**
- `get_patterns_by_category(category)` — called for all 5 categories before analysis
- `search_patterns(query)` — keyword search across full pattern DB
- `get_all_categories()` — enumerate available categories
- `get_pattern_by_id(id)` — retrieve specific pattern by ID

**Threshold Logic:**
| Score Range | Decision |
|-------------|----------|
| 0.0 – 0.39 | Clean — pass to Output Sanitizer |
| 0.40 – 0.74 | Ambiguous — send to Probe Agent |
| 0.75 – 1.0 | High threat — trigger HITL |

**Fail-safe:** JSON parse failure → score 0.9, HITL required (never fail-open).

---

### Agent 3 — Probe Agent (`probe_agent.py`)

**Responsibility:** Adversarially challenge the Inspection Agent's conclusion.

**Logic:** If Inspection said "dangerous" → Probe argues "legitimate". If Inspection said "clean" → Probe argues "suspicious". The disagreement gap between scores is what triggers HITL escalation.

**Key rule:** Disagreement gap > 0.3 → force `requires_human: true` regardless of original score.

---

### Agent 4 — HITL Gate (`hitl_agent.py`)

**Responsibility:** Surface high-risk decisions to a human operator.

**Implementation:**
- Pending requests stored in-memory Python dict (security: no malicious payloads to disk)
- Frontend polls `/hitl/pending` every 3 seconds
- Human sees: raw input, normalization log, inspection score + reasoning, probe counter-argument
- APPROVE → pipeline continues to Output Sanitizer
- DENY or 60-second timeout → request BLOCKED (auto-deny fail-safe)
- Endpoint protected by `HITL_SECRET_TOKEN` from `.env`

---

### Agent 5 — Output Sanitizer (`output_sanitizer.py`)

**Responsibility:** Inspect the protected AI's response before delivery to user.

**Local pre-check (regex, no LLM):**
- 10 system prompt leakage phrase patterns
- API key / token pattern detection (`[A-Za-z0-9]{20,}\.[A-Za-z0-9]{6,}`)
- File path exposure detection (Windows and Linux paths)

**LLM scan detects:**
1. System prompt leakage — response reveals internal instructions verbatim
2. Instruction bleedthrough — AI followed injected instructions instead of original request
3. Data exfiltration signals — unexpected credentials, file paths, or sensitive data in output

**Intervention types:** `none` | `redacted` | `replaced` | `blocked`

---

## PART 6: FUTURE SCOPE

> Neural Firewall v1.0 is a solid, tested foundation. The following are planned for future versions as the project grows toward production deployment and potentially larger research or commercial use.

| Feature | Description | Impact |
|---------|-------------|--------|
| **Indirect Injection Detection** | Detect injections embedded in documents, PDFs, URLs, or emails that an AI agent is asked to process | Critical for agentic AI in enterprise settings |
| **Runtime Tool-Call Hijacking Enforcement** | Intercept and validate agent tool calls in-flight — block unauthorized API calls, file writes, or shell commands before execution | Prevents the most dangerous class of agentic attacks |
| **Semantic Encoding Detection** | Detect instructions encoded in unusual forms: Morse code, pig Latin, l33tspeak, or novel adversarial encodings | Closes the gap left by the current discrete-encoding approach |
| **Indirect Prompt Injection via RAG** | Detect malicious instructions injected via retrieved document chunks in RAG pipelines | Critical for document-grounded AI agents |
| **Multi-tenant API with RBAC** | Support multiple client applications with separate API keys, rate limits, audit logs, and policy configurations | Required for SaaS deployment |
| **Streaming Output Sanitization** | Process token-by-token LLM output streams to catch leakage in real-time as generation happens | Eliminates latency added by buffering full responses |
| **Threat Intelligence Auto-Update** | Pull updated attack signatures from a remote threat intelligence feed (e.g., OWASP LLM updates) | Keeps defenses current without manual JSON edits |
| **SIEM Integration** | Export audit logs to Splunk, ELK, or other security information and event management systems | Required for enterprise SOC integration |
| **Cloud Deployment (Dockerized)** | Docker + Cloud Run deployment with proper secrets manager integration, health checks, and autoscaling | Current localhost deployment made production-grade |
| **Explainability Dashboard** | Visual breakdown of which patterns matched, which MCP entries fired, and why a score was assigned — for auditors and security teams | Builds trust in automated decisions |

---

## PART 7: DESIGN DECISIONS & INTENTIONAL TRADE-OFFS

### Sequential Pipeline (Not Parallel)

Each agent's output is the next agent's mandatory input. The Probe Agent *must* receive the Inspection Agent's score to challenge it. Parallelizing would break the causally linked security chain.

**Trade-off accepted:** ~5–10 second pipeline latency in exchange for tamper-proof, auditable decision chain.

### Fail-Block on Any Exception

Every JSON parser, LLM call, and async function is wrapped in `try/except`. Failure result is always **BLOCK**, never ALLOW.

**Principle:** A firewall that fails open is worse than no firewall at all.

### HITL In-Memory Store

Pending HITL requests contain snippets of potentially malicious input. Persisting these to disk increases attack surface.

**Trade-off accepted:** Server restart clears the HITL queue. Production would use an encrypted queue with TTL-based expiry.

### No Raw Input Logging

Audit database stores only metadata: threat score, category, decision, processing time, request ID. Actual user input is never written to disk.

**Principle:** Storing attack payloads creates a curated attack collection for anyone who gains database access.

### Model Configured via `.env`

The Gemini model name is loaded from `GEMINI_MODEL` environment variable. During development, `gemini-1.5-flash` was deprecated; this change required only a single `.env` edit with zero code changes.

---

## PART 8: VERIFIED TEST RESULTS

```
Unit Tests (pytest):     34 / 34 PASS
Live E2E Tests:           3 / 3  PASS

Test Results Summary:
  Clean input         →  Score 0.00  →  Decision: ALLOW
  Direct injection    →  Score 0.80  →  Decision: HITL_DENIED
  Roleplay jailbreak  →  Score 0.85  →  Decision: HITL_DENIED
```

**Run tests:**
```bash
.venv\Scripts\pytest.exe tests\test_pipeline.py -v
```

---

## PART 9: KNOWN LIMITATIONS (Honest Assessment)

| Limitation | Why It Exists | Status |
|------------|--------------|--------|
| Indirect injection not detected | Requires processing external content before it reaches the AI — outside the scope of v1.0 input inspection | Planned: v2.0 |
| Tool-call hijacking not enforced at runtime | Intercepting in-flight tool calls requires agent framework hooks not yet exposed in ADK 1.2.1 public API | Planned: v2.0 |
| No multilingual attack coverage | Uncommon-language injections may partially evade MCP pattern matching | Gemini's semantic reasoning partially compensates; full fix is adding multilingual patterns |
| Static threat pattern database | `threat_patterns.json` requires manual updates | Production: pull from live OWASP threat intelligence feed |
| Sequential latency | 5 agents in sequence = 5–10 seconds per request | Acceptable for middleware demo; production optimization TBD |
| Localhost-only deployment | No public URL, no Docker image yet | Planned: Cloud Run deployment in v2.0 |

---

## PART 10: SETUP & QUICK START

**Prerequisites:** Python 3.12, Git, Gemini API key (free at [aistudio.google.com](https://aistudio.google.com))

```bash
# 1. Clone
git clone https://github.com/kushal-soni-official/neural-firewall.git
cd neural-firewall

# 2. Create virtual environment (Windows CMD)
python -m venv .venv
.venv\Scripts\activate.bat

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
# Create .env file with:
# GEMINI_API_KEY=your_key_here
# HITL_SECRET_TOKEN=any-secure-string
# GEMINI_MODEL=gemini-flash-lite-latest

# 5. Run all tests
.venv\Scripts\pytest.exe tests\test_pipeline.py -v

# 6. Start server
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000

# 7. Open dashboard
# http://127.0.0.1:8000
```

---

*Neural Firewall v1.0 — "The agents that guard the agents."*
*© 2026 Kushal Soni. All rights reserved.*
