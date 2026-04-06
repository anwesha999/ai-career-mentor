w# Guardrails Design — AI Career Mentor
**Date:** 2026-04-06
**Approach:** Dedicated `guardrails.py` module (Approach B)

---

## Overview

Add comprehensive, well-commented guardrails across all layers of the AI Career Mentor backend. All safety logic lives in a single `backend/guardrails.py` file, imported by both `app.py` (API layer) and `career_mcp_server.py` (MCP/agent layer). Each guardrail is annotated with its layer, purpose, and reason.

---

## File Changes

| File | Change |
|------|--------|
| `backend/guardrails.py` | **NEW** — all guardrail logic, grouped by layer |
| `backend/app.py` | **MODIFIED** — import guardrails, call at each route |
| `backend/career_mcp_server.py` | **MODIFIED** — import guardrails, call in `handle_call_tool` |

---

## Layer 1 — API / Infrastructure (`app.py`)

**Goal:** Protect the server from abuse before any business logic runs.

### Rate Limiting
- In-memory per-IP rate limiter using `defaultdict` + timestamp list
- Limit: **10 requests per minute per IP**
- No external dependency (no Redis)
- Returns HTTP 429 with a clear message on breach
- **Why:** Prevents brute-force, scraping, and runaway client loops from exhausting Ollama/FAISS resources

### Request Body Size Cap
- FastAPI middleware rejects any request body > **1 MB**
- Returns HTTP 413
- **Why:** Prevents memory exhaustion from maliciously large payloads before Pydantic parsing

### CORS Comment Hardening
- Existing `allow_origins=["http://localhost:3000"]` is correct for local dev
- A comment is added flagging that this must be changed to the real production domain before deployment
- **Why:** Documents the security posture so it isn't accidentally widened

---

## Layer 2 — Input Validation (`app.py` → `guardrails.py`)

**Goal:** Ensure only safe, well-formed, career-relevant input reaches the agents.

### `validate_query(query: str) -> str`
- Strips leading/trailing whitespace
- Rejects empty strings → HTTP 400
- Caps query at **2000 characters** → HTTP 400 if exceeded
- Returns cleaned query
- **Why:** Prevents empty/oversized inputs from wasting LLM tokens or causing unexpected agent behavior

### `validate_mode(mode: str) -> str`
- Asserts mode is one of: `full | resume | skills | roadmap | salary | interview`
- Rejects unknown modes → HTTP 400
- **Why:** Prevents injection of arbitrary tool names through the `mode` field

### `check_prompt_injection(query: str) -> None`
- Regex scan for known jailbreak/injection patterns:
  - `ignore previous instructions`
  - `you are now`
  - `disregard your`
  - `DAN` (Do Anything Now)
  - `act as if you have no restrictions`
- Raises HTTP 400 with message "Query contains disallowed patterns"
- **Why:** Protects the system prompt integrity of all 5 agents from adversarial overrides

### `check_topic_relevance(query: str) -> bool`
- Keyword allowlist: career, job, resume, skill, salary, interview, role, company, hire, promotion, engineer, manager, etc.
- **Soft block** — does not reject; returns `False` so the API can prepend a note: *"Note: Your query may be outside this tool's career guidance scope."*
- **Why:** Guides users toward productive queries without hard-rejecting edge cases (e.g., "I need help writing a bio for LinkedIn" is valid even if it doesn't hit keywords)

---

## Layer 3 — LLM Output Sanitization (`career_mcp_server.py` → `guardrails.py`)

**Goal:** Ensure agent responses are safe, appropriately sized, and carry a responsibility disclaimer.

### `sanitize_output(text: str) -> str`
- Regex scrub for:
  - Email addresses (`\b[\w.+-]+@[\w-]+\.[a-z]{2,}\b`)
  - Phone numbers (`\b(\+?1[-.\s]?)?\(?\d{3}\)?[-.\s]\d{3}[-.\s]\d{4}\b`)
- Replaces matches with `[REDACTED]`
- **Why:** Agents are trained on resumes which may contain real PII; scrubbing prevents accidental PII leakage in responses

### `check_output_length(text: str) -> str`
- If response is < 50 characters, prepend: *"[Warning: Response may be incomplete. Please retry.]*"
- **Why:** Short responses usually indicate a model failure (timeout, empty generation) — surfaces this to the user rather than silently returning a useless answer

### `append_disclaimer(text: str) -> str`
- Appends to every agent response:
  *"---\nThis is AI-generated career guidance. Consult a qualified professional before making critical career or financial decisions."*
- **Why:** Sets appropriate expectations; important for salary and career advice that could have real-world impact

---

## Layer 4 — File I/O Validation (`career_mcp_server.py` → `guardrails.py`)

**Goal:** Prevent malicious or accidental misuse of the file loading endpoints.

### `validate_file_path(path: str, expected_dir: str) -> None`
- Resolves the absolute path using `Path.resolve()`
- Checks the resolved path starts with the allowed `data/` directory
- Blocks any path containing `..` traversal segments
- Raises `ValueError` on violation
- **Why:** Prevents path traversal attacks where an attacker could load arbitrary files from the server filesystem (e.g., `/etc/passwd`)

### `validate_file_extension(path: str, allowed: list[str]) -> None`
- Resumes: only `.pdf` allowed
- Knowledge base: only `.txt` allowed
- Raises `ValueError` on violation
- **Why:** Prevents loading unexpected file types that could crash the parser or introduce unexpected content

### `validate_file_size(path: str, max_mb: int = 10) -> None`
- Checks `os.path.getsize(path)` before opening
- Rejects files > **10 MB**
- Raises `ValueError` on violation
- **Why:** pdfplumber and the embedding model can consume significant memory on large files; caps protect server stability

---

## Error Response Contract

All Layer 1–2 violations return standard HTTP errors from `app.py`:

| Violation | HTTP Status | Message |
|-----------|-------------|---------|
| Rate limit exceeded | 429 | "Too many requests. Please wait before retrying." |
| Body too large | 413 | "Request body too large." |
| Empty/oversized query | 400 | "Query must be between 1 and 2000 characters." |
| Invalid mode | 400 | "Invalid mode. Must be one of: full, resume, skills, roadmap, salary, interview." |
| Prompt injection detected | 400 | "Query contains disallowed patterns." |

Layer 4 violations are caught in `handle_call_tool` and returned as MCP error text (not HTTP errors, since the MCP layer communicates over stdio).

---

## What Is NOT in Scope

- Authentication / API keys (no user accounts in this project)
- Persistent rate limit storage (Redis) — in-memory is sufficient for local/single-instance use
- Output fact-checking or hallucination detection — out of scope for this pass
- Frontend validation — backend is the authoritative guard

---

## Testing Notes

Each guardrail function in `guardrails.py` is a pure function (takes input, returns output or raises) — making them directly unit-testable without spinning up FastAPI or Ollama.
