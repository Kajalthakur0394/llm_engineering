# How I Would Use This in a Real Project

Practical patterns from the course mapped to production engineering practices.

---

## 1. Internal Knowledge Assistant (Week 5 → Production)

**Course lab:** Insurellm RAG chatbot over HR docs and contracts.

**Production version:**

```mermaid
flowchart LR
    Docs[SharePoint/Confluence/Git] --> ETL[Nightly ingest job]
    ETL --> Chunk[Chunk + embed]
    Chunk --> VS[(Pinecone / Weaviate)]
    User --> API[FastAPI / Slack bot]
    API --> RAG[RAG pipeline]
    RAG --> VS
    RAG --> LLM[GPT-4.1]
    LLM --> User
```

| Course pattern | Production equivalent |
|----------------|----------------------|
| `knowledge-base/*.md` | Confluence, Notion, Google Drive sync |
| Chroma local | Pinecone, Weaviate, pgvector |
| Gradio UI | Slack bot, Teams app, internal portal |
| Basic RAG | + reranking, access control, audit logs |
| `evaluation/tests.jsonl` | CI eval suite on every ingest |

**Team practices:**
- Separate collections per department (HR vs legal vs eng)
- ACL filtering on metadata before retrieval
- Always show source citations to users
- Weekly eval runs with regression alerts

---

## 2. Price / Estimate Engine (Weeks 6–8 → Production)

**Course lab:** Ensemble pricer for Amazon products + deal hunter.

**Production version:**
- **Feature store** for product attributes (replaces raw text preprocessing)
- **Model registry** for DNN, fine-tuned, and RAG components
- **Ensemble service** with A/B tested weights
- **Event-driven scanner** (Kafka/SQS) instead of notebook RSS poll
- **Alerting** via Slack/PagerDuty instead of Pushover

```python
# Production ensemble pattern (from week8/agents/ensemble_agent.py)
combined = frontier * 0.8 + specialist * 0.1 + neural_network * 0.1
```

**Why ensemble in prod:** Reduces single-model risk. Teams often shadow-deploy new models at 5% traffic before changing weights.

---

## 3. Agentic Workflow (Week 8 → Production)

**Course lab:** AutonomousPlanningAgent with tool calling.

**Production version:**

| Course | Production |
|--------|------------|
| Tool calling loop | LangGraph / Temporal workflow |
| `memory.json` | PostgreSQL + Redis cache |
| Colored agent logs | OpenTelemetry traces per agent |
| Gradio run button | Cron + event triggers |
| Modal GPU | K8s GPU nodes or managed inference |

**Key lesson from course:** Start with **deterministic planner** (`PlanningAgent`). Add LLM orchestration only where flexibility justifies cost and debug difficulty.

---

## 4. Code Generation Pipeline (Week 4 → Production)

**Use case:** Internal tool to port Python data pipelines to Rust/Go.

**Production safeguards:**
- Sandboxed compilation (Docker, no network)
- Unit tests auto-generated alongside port
- Human review gate before merge
- Benchmark regression in CI

**Don't:** Auto-deploy LLM-generated code without review.

---

## 5. Meeting Intelligence (Week 3 → Production)

**Pattern:** Audio → Whisper transcription → LLM structured summary.

**Production stack:**
- Zoom/Teams webhook → S3 audio storage
- Batch Whisper on GPU
- LLM extracts action items, decisions, owners
- Push summary to Slack channel

---

## 6. Model Provider Strategy

From course multi-provider approach:

| Layer | Strategy |
|-------|----------|
| Simple tasks | `gpt-4.1-nano` or local Ollama |
| Structured extraction | `gpt-5-mini` + Pydantic |
| Complex reasoning | `gpt-5.1` |
| Private data | Ollama or self-hosted QLoRA |
| Cost control | LiteLLM router with fallbacks |

**Industry practice:** Never single-vendor lock-in. Abstract via LiteLLM or internal gateway.

---

## 7. Evaluation-First Development

Week 5 (RAG eval) and Week 6 (`Tester` class) teach the right habit:

1. Define test set before optimizing
2. Measure baseline
3. Change one thing
4. Re-measure
5. Ship only if eval improves

**Production:** Eval suites in CI. Block deploy if faithfulness score drops.

---

## 8. Fine-Tuning Decision Framework

```
Need consistent output format at high volume?
├── Yes → Consider fine-tuning (OpenAI FT or QLoRA)
│         └── Is data sensitive? → QLoRA self-hosted
│         └── Want zero infra? → OpenAI FT
└── No → RAG + prompting sufficient
```

---

## 9. What I'd Put on a Resume from This Course

- Built RAG knowledge assistant with LangChain, Chroma, and evaluation suite
- Fine-tuned LLMs via OpenAI API and QLoRA (Llama 3.2)
- Designed multi-agent system with tool calling, ensemble ML, and serverless GPU (Modal)
- Deployed real-time alerting pipeline with structured LLM outputs

---

## 10. Architecture I'd Propose to a Team

For a "AI-powered internal ops" project combining course patterns:

1. **Ingest layer** — scrape/sync docs (Week 1 scraper pattern)
2. **Knowledge layer** — RAG with pro retrieval (Week 5)
3. **Intelligence layer** — fine-tuned specialist for domain tasks (Weeks 6–7)
4. **Action layer** — tool-calling agents (Week 2 + 8)
5. **Observability** — eval harness + structured logging (Week 5–6)
6. **UI** — Gradio for POC → React for prod (Week 2)

This mirrors how many teams ship: notebook POC → eval → harden → productionize.
