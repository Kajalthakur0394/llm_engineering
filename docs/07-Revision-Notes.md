# Revision Notes — One Page Per Module

Condensed summaries for last-minute review.

---

## Week 1 — LLM APIs & Scraping

**Core idea:** Call LLM APIs with scraped web content.

- `OpenAI().chat.completions.create(model, messages)` → `choices[0].message.content`
- Messages: `system` (rules), `user` (input), `assistant` (history)
- `scraper.py`: BeautifulSoup, strip scripts, truncate 2K chars
- Ollama: free local inference, `ollama pull llama3.2`
- tiktoken: count tokens; no real memory — history resent each call
- Day 5: link pick → scrape → synthesize brochure → stream

**Key file:** `week1/scraper.py`

---

## Week 2 — Gradio & Tools

**Core idea:** Build UIs and connect LLMs to actions.

- Gradio: `ChatInterface`, streaming, auth
- LiteLLM: one interface for OpenAI/Anthropic/Gemini
- Tool calling: schema → LLM picks tool → execute → feed result back
- Airline assistant = canonical tool-calling pattern
- Training ≠ inference (sets up Week 6)

**Key pattern:** `handle_tool_call(message.tool_calls)`

---

## Week 3 — HuggingFace

**Core idea:** Open-source model ecosystem.

- **Pipeline:** high-level one-liner inference
- **Tokenizer:** text ↔ token IDs (model-specific)
- **Model:** raw weights for training/custom inference
- Colab for GPU; Day 5 = Whisper + LLM meeting minutes

---

## Week 4 — Code Generation

**Core idea:** LLMs port Python → C++/Rust.

- Multi-model comparison (GPT, Claude, Gemini, Grok)
- Always compile + benchmark — don't trust prose claims
- Gradio UI for interactive porting

---

## Week 5 — RAG

**Core idea:** Ground LLM answers in your documents.

```
Question → embed → retrieve top-K → inject context → generate
```

- Chroma vector store, `RecursiveCharacterTextSplitter`
- Chunk: ~500 chars, 100 overlap
- Embeddings: OpenAI (quality) or MiniLM (free)
- Eval: retrieval + answer faithfulness
- Pro: reranking, query rewrite, merge context
- Insurellm = fictional insurance company corpus

**Key file:** `week5/implementation/answer.py`

---

## Week 6 — ML & OpenAI FT

**Core idea:** Predict prices; compare all model types.

- `Item` Pydantic model → HuggingFace Hub
- Baselines: trivial → linear → RF → XGBoost (always beat trivial first)
- PyTorch DNN: 10-layer residual net
- OpenAI FT: JSONL → upload → custom model ID
- `Tester` class: parallel eval + Plotly charts

**Key package:** `week6/pricer/`

---

## Week 7 — QLoRA

**Core idea:** Fine-tune Llama on consumer GPU.

- 4-bit base weights + trainable LoRA adapters
- PEFT + bitsandbytes
- Train lite vs full on Colab
- Compare vs OpenAI fine-tuned in `results.ipynb`
- Adapters deployed on Modal in Week 8

---

## Week 8 — Multi-Agent Finale

**Core idea:** Autonomous deal hunter.

**Agents:**
| Agent | Job |
|-------|-----|
| ScannerAgent | RSS → GPT structured output → 5 deals |
| FrontierAgent | Chroma RAG → GPT price |
| SpecialistAgent | Modal QLoRA price |
| NeuralNetworkAgent | PyTorch DNN price |
| EnsembleAgent | 0.8 + 0.1 + 0.1 weighted blend |
| MessagingAgent | LiteLLM message → Pushover |
| PlanningAgent | Deterministic orchestration |
| AutonomousPlanningAgent | GPT tool-calling orchestration |

**Threshold:** notify if discount > $50  
**Framework:** `DealAgentFramework` + `memory.json` + Gradio UI  
**Infra:** Modal serverless GPU

---

## Technology Stack at a Glance

| Layer | Tools |
|-------|-------|
| LLM APIs | OpenAI, Anthropic, Gemini, Groq, Ollama, LiteLLM |
| UI | Gradio |
| RAG | LangChain, Chroma, sentence-transformers |
| ML | sklearn, XGBoost, PyTorch |
| FT | OpenAI FT API, QLoRA/PEFT |
| Agents | Tool calling, Pydantic models |
| Deploy | Modal, Pushover |
| Data | HuggingFace Hub, BeautifulSoup, feedparser |

---

## 8-Week Progression (memorize this)

```
APIs → UI → HF → Codegen → RAG → ML/FT → QLoRA → Agents
```

---

## Top 10 Things to Remember for Interviews

1. Chat APIs are **stateless** — history resent each call
2. **RAG** = retrieve + augment + generate
3. **Tool calling** = LLM decides, code executes
4. **QLoRA** = cheap fine-tune on big models
5. **Structured outputs** > regex JSON parsing
6. Always **evaluate baselines** before fancy models
7. **Chunk overlap** prevents boundary information loss
8. **Ensemble** reduces single-model risk
9. **Modal** = serverless GPU for inference
10. Start **deterministic**, add LLM orchestration when needed
