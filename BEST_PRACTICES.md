# PulseAI — Best Practices Reference
> Running document. Updated as we build. Every principle here came from a real design decision in this project.

---

## 1. Project & Folder Structure

### Separation of Concerns
Every folder has one job and one job only. Files inside a folder share the same job. If a file is doing two jobs — it's in the wrong place or needs splitting.

```
core/      ← business logic only
modules/   ← feature logic only
memory/    ← persistence only
app/       ← UI only
ops/       ← infrastructure only
tests/     ← quality assurance only
```

### Five Lenses for Deciding Folder Structure

**Lens 1 — Separation of Concerns**
Ask: what are the fundamentally different responsibilities in this system? Each responsibility becomes a folder.

**Lens 2 — Rate of Change**
Things that change together should live together. Things that change independently should live apart. If changing one thing forces you to touch files in multiple folders — your structure is wrong.

**Lens 3 — Dependency Direction**
Draw dependency arrows between folders. Arrows must flow in one direction only — never circular.
```
Good:  modules/ → core/ → memory/
Bad:   core/ → modules/ → core/  (circular)
```

**Lens 4 — The Strangler Pattern**
Ask: if I needed to replace this entire section, how much of the system breaks? Good structure means each folder is independently replaceable.

**Lens 5 — The New Developer Test**
Ask: if a new developer joined, how long would it take them to find any file? If they can navigate without asking questions — your structure is good.

### Three Questions Before Creating Any New File
1. What is this file's single responsibility?
2. Which existing folder matches that responsibility?
3. If no folder matches — do I need a new folder or am I actually describing two responsibilities?

If you can't answer question 1 in one sentence — the file isn't designed yet. Don't create it.

### The Mental Model
```
Folders  = jobs the system does
Files    = how each job gets done
Imports  = how jobs talk to each other
```

---

## 2. Schema Design

### Schema-First Design
Define your data models before writing any logic. The schema is the contract between all modules. All data models live in one place — `core/schema.py`.

### Single Schema Registry
One authoritative place where data contracts are defined. Every module imports from it. Nobody defines their own data shapes.

```
Bad — schema drift:             Good — schema registry:
────────────────────────        ────────────────────────
sprints.py → assignee           core/schema.py → assigned_to
raci.py    → assigned_to               ↑
status.py  → owner              Every module imports from here

Bugs. Confusion. Refactoring.   One name. Everywhere. Always.
```

### Version Your Data
Add `version` and `change_log` fields to entities that evolve over time. This enables:
- Detecting stale module outputs
- Knowing exactly what changed between versions
- Automatic audit trails

---

## 3. Secrets & Environment Config

### Never Hardcode Secrets
API keys, passwords, and credentials never live in code. Ever. They live in environment config.

```python
# Bad — never do this
api_key = "sk-abc123yourrealkey"

# Good — always do this
from dotenv import load_dotenv
import os
load_dotenv()
api_key = os.getenv("GROQ_API_KEY")
```

### .env Rules
- Always add `.env` to `.gitignore` — first and most important line
- One `.env` file per environment (local, staging, production)
- Never commit `.env` to Git under any circumstances

### .gitignore Essentials for Python + AI Projects
```
.env                 # secrets — most critical
__pycache__/         # Python bytecode cache
*.pyc               # compiled bytecode files
.chroma/            # ChromaDB vector store (auto-generated)
*.db                # local database files
venv/               # virtual environment (rebuild from requirements.txt)
```

---

## 4. API & LLM Design

### Progressive Abstraction — Framework Timing
Never introduce a framework until you've felt the pain it solves.

```
Wrong order:          Right order:
────────────          ──────────────────────────
Framework first       Raw API → feel the pain
      ↓                     ↓
It works but          Understand what's hard
you don't know why          ↓
      ↓               Framework solves exactly
When it breaks        what was painful
you're stuck                ↓
                      You understand every
                      abstraction it provides
```

### Dependency Inversion for LLM Providers
High level modules should not depend on which specific LLM provider you're using.

```
Bad:                          Good:
────────────────────          ────────────────────────
wbs.py imports groq           wbs.py imports LLMClient
wbs.py imports gemini         LLMClient talks to Groq
wbs.py has if/else            LLMClient talks to Gemini
for each provider             
                              wbs.py never changes
When you add a new            when you add a new
provider everything           provider — only
breaks                        LLMClient changes
```

### Streaming vs Blocking — Know When to Use Each

**Stream for:** Natural language output — narratives, summaries, conversational answers
**Block for:** Structured data output — JSON, tables, matrices

Partial JSON is unparseable. Partial narrative is still readable.

```python
# Streaming — for narratives and chat
stream = client.chat.completions.create(messages=[...], stream=True)
for chunk in stream:
    yield chunk.choices[0].delta.content

# Blocking — for structured JSON modules
response = client.chat.completions.create(messages=[...], stream=False)
return parse_json(response)
```

### Cost-Aware Design — Even on Free Tiers
Track token usage on every LLM call from day one. Build the habit before it becomes real money.

```python
# Log this on every call
{
    "module": "sprint_planner",
    "model": "groq",
    "tokens_used": 1240,
    "timestamp": "2024-03-12T09:00:00"
}
```

Never regenerate everything when only something changed. Selective regeneration is both good UX and good cost management.

---

## 5. System Design Principles

### Single Source of Truth
One place. One version. Everything reads from it. Nothing duplicates it.
In PulseAI — the brief is the single source of truth. All modules derive from it.

### Loose Coupling
Components should be independent enough that changing one doesn't break others.

```
Tightly coupled:     A → B → C → D   (change A breaks everything)
Loosely coupled:     A ↘
                     B → reads from single source
                     C ↗              (change A only affects A)
```

### Idempotency
Running the same operation twice should produce the same result. Regenerating a sprint with the same brief should give the same sprint — not a different one every time.

### Failure Isolation
One module failing should never crash the entire application.

```
Bad:   Module A fails → entire app crashes
Good:  Module A fails → error caught → logged → user notified
                      → other modules unaffected
```

### Event-Driven Over Polling
Don't check if something changed constantly. React when it changes.

```
Polling:       Check brief every second → wasteful
Event-driven:  Brief changes → emit event → affected modules react
```

### Stateless vs Stateful Design
Stateless systems are simpler and more scalable but need external state stores.
Claude is stateless — no memory between conversations. PROGRESS.md is the external state store. ChromaDB does the same for PulseAI's AI layer.

### Defense in Depth — Defensive Programming
Production systems assume everything that can fail will fail. The question is never "will this fail" — it's "when this fails, what happens?"

```
Naive:     Error → crash → user sees stack trace
Defensive: Error → caught → logged → user sees clear message
                          → retry attempted
                          → fallback triggered
```

---

## 6. Observability — The Three Pillars

Every production system needs all three:

```
Logs     — what happened (ops/logger.py)
Metrics  — how much / how fast / how often (token tracking)
Traces   — full journey of one request end to end (LangSmith)
```

Good systems are not just built to work — they're built to be understood when they don't work.

---

## 7. RAG — Retrieval Augmented Generation

### The Core Pattern
```
Your data → Vector store → Retrieved on demand → Given to LLM as context
```

The LLM becomes a reasoning engine over your data, not a knowledge store.

### Feature-Level vs Foundational RAG
```
Feature level:           Foundational:
──────────────           ────────────────────────────
One module uses RAG      Any module that needs history
for one purpose          Any question that needs context
                         Any agent that needs project state

One consumer.            Many consumers. One store.
```

When designing infrastructure, ask: who else might need this? If the answer is everyone — it belongs in the foundation.

### Without RAG vs With RAG
```
Without RAG:              With RAG:
────────────              ──────────────────────────
LLM guesses               Retrieve relevant data
from training             Add to prompt as context
      ↓                         ↓
Generic answer            LLM reasons over your
                          actual data → specific answer
```

---

## 8. Production-Grade Code Standards

Every function should have:
- **Type hints** — typed inputs and outputs
- **Docstring** — what it does, what it takes, what it returns
- **Error handling** — specific, meaningful error types
- **Logging** — structured, not print statements

```python
# Not this
def generate_wbs(brief):
    response = groq.call(brief)
    return response

# This
async def generate_wbs(brief: BriefSchema) -> WBSOutput:
    """
    Generate Work Breakdown Structure from project brief.
    
    Args:
        brief: Validated project brief object
    Returns:
        Structured WBS with phases, deliverables and tasks
    Raises:
        GenerationError: If LLM call fails after retries
        ValidationError: If brief is missing required fields
    """
    try:
        validated = validate_brief(brief)
        response = await llm_call_with_retry(
            prompt=build_wbs_prompt(validated),
            module="wbs",
            max_retries=3
        )
        return parse_and_validate_wbs(response)
    except RateLimitError as e:
        logger.warning(f"Rate limit hit for WBS generation: {e}")
        raise
    except ValidationError as e:
        logger.error(f"Invalid WBS output: {e}")
        raise GenerationError(f"WBS generation failed: {e}")
```

---

## 9. Git & Version Control

### Clone Directly — Never Move After
Always clone into the exact target location. Windows doesn't reliably move hidden folders like `.git`.

```bash
# Good — clone directly where you want it
cd C:\Projects
git clone <url> pulseai

# Bad — clone anywhere then move
git clone <url>
move pulseai C:\Projects\pulseai  # .git may not survive
```

### Commit After Every Working Unit
Never end a session without committing. Code should never live only in a conversation — it lives in the repo.

```bash
git add .
git commit -m "phase 1: add brief and task schemas to core/schema.py"
git push origin main
```

### Commit Message Convention
```
<phase>: <what you did>

phase 1: add brief schema with version and change log fields
phase 1: implement raw groq api call in generator.py
phase 2: introduce langchain prompt chaining for wbs module
```

---

## 10. Dependency Management

### Install Only What the Current Phase Needs
Don't install everything upfront. Install when the phase requires it.

```bash
# Phase 1 only
pip install groq pandas python-dotenv

# Phase 2 — add when you get there
pip install langchain langchain-groq langchain-google-genai langsmith

# Phase 3 — add when you get there
pip install chromadb
```

### Always Use a Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

`(venv)` appearing in terminal = active. Never install packages globally for project work.

### Keep requirements.txt Current
Add every new package immediately after installing it. Don't batch update later.

```bash
pip install groq
# Immediately add to requirements.txt:
echo groq >> requirements.txt
```

---

## 11. Session Continuity — PROGRESS.md Pattern

For new conversations, paste this at the start to restore context instantly:

```markdown
## Project: PulseAI
## Current Phase: [X]
## Last completed: [file/feature]
## Next step: [specific next action]
## Stack: Groq, LangChain, ChromaDB, Streamlit, Docker, LangGraph
## Open questions: [any]
## Blockers: [any]
```

Within the same conversation — no PROGRESS.md needed. Just build.

---

*This document grows with every phase. Every principle here came from a real decision, not a textbook.*
