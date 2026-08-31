# AGENTS.md — Repository Guide & Memory for AI Agents

## 1. Project Overview & Repository Structure

This repository implements an adaptive real-time AI voice interviewer system paired with a collaborative **Skill Authoring Subsystem**.

### Directory Structure
```text
/home/aditya/dev-work/projects/interview-agent/
├── AGENTS.md                   # This agent guidance & memory file
├── InterviewAgent_BE/          # Backend Subsystem (Python, FastAPI, Pipecat, Google ADK)
│   ├── .venv/                  # Python virtual environment (Python 3.14+)
│   ├── requirements.txt        # Backend dependencies
│   ├── pyproject.toml          # Project configuration
│   ├── README.md               # Backend setup, architecture, and run guide
│   ├── server.py               # FastAPI WebRTC & REST server entry point
│   ├── demo.py                 # Multi-turn streaming console demo
│   ├── interview_agent/        # Core backend package
│   │   ├── agent.py            # ADK LlmAgent definition & dynamic instruction provider
│   │   ├── runner.py           # ADK Runner & session management
│   │   ├── runtime_policy.py   # Non-negotiable execution-time Runtime Policy layer (Phase 7)
│   │   ├── voice.py            # Pipecat voice pipeline (WebRTC, STT, TTS, VAD)
│   │   ├── skills/             # Runtime skill management & persistence
│   │   │   ├── models.py       # Runtime Skill & SkillPackage dataclasses
│   │   │   ├── provider.py     # InMemorySkillProvider & SkillProvider ABC
│   │   │   └── skill_store.py  # SkillStore ABC, InMemorySkillStore, FileSkillStore, LayeredSkillStore (Phase 6)
│   │   ├── skill_authoring/    # Skill Authoring & Design subsystem
│   │   │   ├── api.py          # FastAPI router (/api/authoring/*)
│   │   │   ├── session.py      # DesignSession & DesignSessionManager
│   │   │   ├── design_agent.py # Collaborative Design Agent (ADK LlmAgent)
│   │   │   ├── design_tools.py # Tools for updating design.md
│   │   │   ├── design_document.py # DesignDocument revision tracking and parse cache
│   │   │   ├── projection.py   # Frontend projection & round-trip markdown serializer (Phase 8)
│   │   │   ├── orchestrator.py # DesignWorkflowOrchestrator managing Loop 1 & Loop 2 (Phase 5)
│   │   │   ├── generator.py    # SkillGenerator emitting SKILL package (Phase 6)
│   │   │   ├── validator.py    # PolicyValidator engine (Phase 4)
│   │   │   ├── validation_rules/ # Modular design-time validation rules (Phase 4)
│   │   │   │   ├── base.py
│   │   │   │   ├── coverage.py
│   │   │   │   ├── timing.py
│   │   │   │   ├── safety.py
│   │   │   │   └── capability.py
│   │   │   ├── prompts/        # Prompts (design_agent_system.md)
│   │   │   ├── models/         # Session & Design Pydantic models
│   │   │   │   ├── session_models.py
│   │   │   │   └── design.py   # Pydantic v2 DesignModel & canonical entities (Phase 3)
│   │   │   └── parser/         # AST Markdown parser (Phase 3)
│   │   │       ├── ast_parser.py     # Token processor & section slicer
│   │   │       ├── entity_parsers.py # Parsers for R*, C*, Q*, A*, E*, S*, REC*
│   │   │       ├── symbol_table.py   # SymbolTable & cross-reference resolver
│   │   │       ├── diagnostics.py    # ParseDiagnostic & ParseResult
│   │   │       └── design_parser.py  # Unified DesignParser entry point
│   │   └── tests/              # Unit & acceptance test suite
│   │       ├── test_agent.py
│   │       ├── test_runtime_policy.py
│   │       ├── test_skills.py
│   │       ├── test_voice_pipeline.py
│   │       ├── test_skill_authoring_session.py
│   │       ├── test_skill_authoring_api.py
│   │       ├── test_design_tools.py
│   │       ├── test_design_agent.py
│   │       ├── test_symbol_table.py
│   │       ├── test_diagnostics.py
│   │       ├── test_design_document.py
│   │       ├── test_parser.py
│   │       ├── test_validator.py
│   │       ├── test_orchestrator.py
│   │       ├── test_generator.py
│   │       ├── test_skill_store.py
│   │       └── test_projection.py
│   └── docs/                   # Architectural & System Design Documentation
│       └── system-design/
│           ├── 01-revised-design.md
│           ├── 02-design_doc_design.md
│           ├── 03-decided-architecture.md
│           └── design-doc-decisions.md
└── InterviewAgent_FE/          # Frontend Web Application (React, Vite, TypeScript)
```

---

## 2. Python Environment & Execution Commands

> [!IMPORTANT]
> - The environment uses a standard Python virtual environment located at `InterviewAgent_BE/.venv`.
> - **There is NO `uv` binary installed.** Always use `.venv/bin/python` or activate `.venv`.
> - The test command runs Python standard library `unittest`.

### Commands Cheat Sheet (Run from `InterviewAgent_BE/`)

- **Run all skill authoring, runtime & persistence tests (196 tests)**:
  ```bash
  .venv/bin/python -m unittest interview_agent/tests/test_projection.py interview_agent/tests/test_runtime_policy.py interview_agent/tests/test_skill_authoring_session.py interview_agent/tests/test_skill_authoring_api.py interview_agent/tests/test_design_tools.py interview_agent/tests/test_design_agent.py interview_agent/tests/test_symbol_table.py interview_agent/tests/test_diagnostics.py interview_agent/tests/test_design_document.py interview_agent/tests/test_parser.py interview_agent/tests/test_validator.py interview_agent/tests/test_orchestrator.py interview_agent/tests/test_generator.py interview_agent/tests/test_skill_store.py interview_agent/tests/test_skills.py interview_agent/tests/test_agent.py -v
  ```

- **Run all backend tests**:
  ```bash
  .venv/bin/python -m unittest discover -s interview_agent/tests -v
  ```

- **Run specific test file**:
  ```bash
  .venv/bin/python -m unittest interview_agent/tests/test_projection.py -v
  ```

- **Start backend server (WebRTC + REST)**:
  ```bash
  source .venv/bin/activate
  python server.py --host 0.0.0.0 --port 7860
  ```

- **Run CLI Demo**:
  ```bash
  source .venv/bin/activate
  python demo.py
  ```

---

## 3. Architecture & Authoring Subsystem Design

### Architectural Baseline Documents
1. `InterviewAgent_BE/docs/system-design/design-doc-decisions.md`: Canonical contract for `design.md`, entity ID naming (`R*`, `C*`, `Q*`, `A*`, `E*`, `S*`, `REC*`), AST parser behavior, and validation boundaries.
2. `InterviewAgent_BE/docs/system-design/01-revised-design.md`: Subsystem architecture, dual communication planes, and `SkillStore`.
3. `InterviewAgent_BE/docs/system-design/03-decided-architecture.md`: System boundaries, Loop 1 / Loop 2 design loops, and defense-in-depth hierarchy.
4. Implementation Plan: `/home/aditya/.gemini/antigravity-cli/brain/a012e708-92eb-4d34-91bd-e8f3d9384c35/skill-authoring-implementation-plan.md`

### Core Principles
1. **`design.md` as Single Source of Truth**: The Markdown document is the primary authoring artifact. The `DesignModel` is derived from it deterministically.
2. **Deterministic AST Parser**: Uses `markdown-it-py` to parse Markdown into tokens and source lines, without relying on LLMs.
3. **Canonical Sections**:
   - `Metadata` (Required)
   - `Objective & Scope` (Required)
   - `Candidate Profile` (Optional)
   - `Interviewer Persona` (Optional)
   - `Role Requirements` (Required, `R*`)
   - `Evaluation Rubric` (Required, `C*`)
   - `Question Strategy` (Required, `Q*`)
   - `Adaptive Behavior` (Optional, `A*`)
   - `Evidence Collection` (Required, `E*`)
   - `Evaluation Methodology` (Required)
   - `Recommendation` (Required, `REC*`)
   - `Interview Flow` (Required, `S*`)
   - `Guardrails` (Optional)
4. **Entity ID Prefixes**:
   - `R<N>`: Requirement
   - `C<N>`: Rubric Dimension
   - `Q<N>`: Question
   - `A<N>`: Adaptive Rule
   - `E<N>`: Evidence Target
   - `S<N>`: Interview Stage
   - `REC<N>`: Recommendation Criterion
5. **Cross-Reference Validations**:
   - `RubricDimension` (`C*`) `**Assesses:**` -> `{ "R" }`
   - `Question` (`Q*`) `**Assesses:**` -> `{ "R", "C" }`
   - `EvidenceTarget` (`E*`) `**Supports:**` -> `{ "C" }`
   - `InterviewStage` (`S*`) `**Assesses:**` -> `{ "R", "C" }`

---

## 4. Subsystem Implementation Status

- [x] **Phase 1: Package Structure & API Foundation** (`session.py`, `api.py`, `session_models.py`, `/api/authoring/*` endpoints)
- [x] **Phase 2: Collaborative Design Agent** (`design_agent.py`, `design_tools.py`, `design_agent_system.md`)
- [x] **Phase 3: Pydantic Design Model & AST Design Parser** (`models/design.py`, `parser/*`, `design_document.py`)
- [x] **Phase 4: Policy Validator (Design-Time)** (`validator.py`, `validation_rules/*`, `test_validator.py`)
- [x] **Phase 5: Validation/Revision Loop & Orchestrator** (`orchestrator.py`, `test_orchestrator.py`)
- [x] **Phase 6: Skill Generator & SkillStore** (`generator.py`, `skills/skill_store.py`, `test_generator.py`, `test_skill_store.py`)
- [x] **Phase 7: Runtime Integration & Runtime Policy** (`runtime_policy.py`, `agent.py`, `runner.py`, `server.py`, `test_runtime_policy.py`)
- [x] **Phase 8: E2E Pipeline & FE Projection** (`projection.py`, `test_projection.py`, sync & projection API endpoints)
- [ ] **Phase 9: Testing, Hardening & Security Audit**

---

## 5. External API Guidelines & Rate Limit Conservation (Google APIs)

> [!CAUTION]
> **STRICT RATE LIMIT & QUOTA MANAGEMENT**:
> - **Google APIs (Gemini, GenAI SDK, ADK, Google Auth)** are subject to strict per-minute and daily rate limits and quotas.
> - **Do NOT spam live API endpoints repeatedly or run redundant un-mocked LLM calls.**
> - **Testing Policy**: Always prefer using mocks, stubs (`AsyncMock`, `unittest.mock.patch`), and deterministic test fixtures for unit and integration testing. Do not trigger live Gemini API calls in automated test loops.
> - **Preserve Quotas for User Testing**: Keep API consumption minimal during implementation and agent runs so that the user has full quota headroom to test and demonstrate the live application.
> - Avoid aggressive retry loops or tight polling against external Google endpoints. Handle rate limit errors (`429 Too Many Requests`, `ResourceExhausted`) gracefully with exponential backoff and clear diagnostic feedback.

