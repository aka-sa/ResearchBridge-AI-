# ResearchBridge AI

**A Microsoft Foundry–aligned Enterprise Multi-Agent Architecture & Local Anaconda Prototype**

> **Transparency Notice:** This repository cleanly separates the **proposed Microsoft Foundry / Azure production architecture** from the **local prototype demonstration**. In this workspace, agents run in **deterministic simulated mode** (`RESEARCHBRIDGE_MODE=simulated`) using local Python services (local SQLite/JSON persistence, TF-IDF RAG retrieval, and structured JSONL telemetry) rather than live deployed Azure resources. Any simulated component is explicitly labelled as `[SIMULATED]`.

---

## Three Project Layers

1. **Architecture (`docs/`, `agents/specs/`, `schemas/`)**
   - Code-based orchestration via **Microsoft Agent Framework** pattern (avoiding Microsoft Foundry's legacy visual Workflows feature, retired 1 December 2026) paired with **Microsoft Foundry Agent Service** runtime concepts.
   - Five specialised agents communicating exclusively through strict Pydantic/JSON contracts rather than unrestricted chat transcripts.
   - Sequential workflow with conditional routing, persistent state machine, and mandatory Human-in-the-Loop (HITL) approval gates.

2. **Production Readiness (`src/researchbridge/security/`, `observability/`, `eval/`, `docs/production_readiness.md`)**
   - **Security & RBAC:** Simulated Microsoft Entra ID roles (`student`, `mentor`, `supervisor`, `admin`), input/output schema validation, prompt-injection scanning for retrieved documents, and PII redaction in telemetry.
   - **Reliability:** Validated state transitions, bounded retries, agent timeouts, and persistent checkpointing.
   - **Observability:** Correlation IDs propagated across orchestrator, agent calls, RAG retrieval, and API requests, written to structured JSONL traces.
   - **Evaluation:** 22-scenario fictional benchmark dataset (`data/eval_scenarios.json`) and automated evaluator (`eval/run_evaluation.py`).

3. **Prototype Demonstration (`scripts/run_demo_journey.py`, `src/researchbridge/api/`, `evidence/`)**
   - Complete end-to-end fictional student journey (**`RB-STU-001`**, Generative AI, Beginner, LLM Reasoning, 8-week programme).
   - Includes FastAPI backend + interactive web dashboard for inspecting agent contracts, approving human gates, querying the RAG Mentor, and reviewing the final internship report.

---

## Setup with Anaconda on `E:` Drive

An isolated Conda environment is provisioned directly inside the project at `E:\ResearchBridgeAI\.conda`.

```powershell
# Activate the project Conda environment
conda activate E:\ResearchBridgeAI\.conda

# Or update/recreate from environment.yml
conda env create -p E:\ResearchBridgeAI\.conda -f environment.yml
```

### Run Commands

```powershell
# 1. Export JSON Schemas from Pydantic contracts
python scripts/export_schemas.py

# 2. Run the full end-to-end RB-STU-001 prototype demonstration & generate evidence
python scripts/run_demo_journey.py

# 3. Run the 22-scenario automated evaluation suite
python eval/run_evaluation.py

# 4. Run unit & integration tests
pytest -v

# 5. Start the FastAPI server & interactive dashboard (http://127.0.0.1:8000)
uvicorn researchbridge.api.app:app --app-dir src --reload
```

### Youtube 

- Video: [![Watch the video](https://youtube.com)](https://www.youtube.com/watch?v=Q8zRaA2Z1RY)

