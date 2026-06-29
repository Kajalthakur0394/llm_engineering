# Labs Reference

Every lab in this course, documented for revision and team sharing.

---

## Week 1 Labs

### Day 1 — Website Summarizer
| | |
|---|---|
| **Objective** | First end-to-end LLM app: scrape URL → summarize |
| **Problem** | LLMs can't access URLs directly |
| **Approach** | `scraper.py` + OpenAI Chat Completions |
| **Key files** | `week1/day1.ipynb`, `week1/scraper.py` |
| **Why it works** | Separates data fetch from inference |
| **Improvements** | Async fetch, caching, error handling for 404s |
| **Lessons** | System prompts, API keys via `.env`, truncate input |

### Day 2 — Ollama Local Model
| **Objective** | Same summarizer with free local inference |
| **Approach** | Swap OpenAI client for `ollama.chat()` |
| **Lessons** | Provider swap is often a one-line change |

### Day 4 — Tokenization
| **Objective** | Understand tokens, cost, "memory illusion" |
| **Approach** | `tiktoken` encode/decode, multi-turn history |
| **Lessons** | Conversation history = resent tokens every call |

### Day 5 — Business Brochure Generator
| **Objective** | Multi-page marketing brochure from one URL |
| **Approach** | Link fetch → LLM link selection → multi-page scrape → stream brochure |
| **Lessons** | Decompose complex tasks; streaming UX |

### Week 1 Exercise
Technical Q&A tool using OpenAI + Ollama with model switching.

---

## Week 2 Labs

### Day 1 — Multi-Frontier APIs
Compare OpenAI, Anthropic, Gemini, Groq. Introduce LiteLLM and LangChain.

### Day 2 — Gradio UI
Build brochure generator UI with streaming, auth, theming.

### Day 4–5 — Airline Assistant
| | |
|---|---|
| **Objective** | Chatbot that calls tools (flight prices, bookings) |
| **Approach** | Define tool schemas → LLM returns tool_calls → execute → loop |
| **Lessons** | Foundation for all agentic patterns in Week 8 |

---

## Week 3 Labs (Colab)

| Day | Lab | Output |
|-----|-----|--------|
| 1 | Colab setup | GPU environment |
| 2 | HF Pipelines | Sentiment, summarization |
| 3 | Tokenizers | encode/decode |
| 4 | Models | Raw model loading |
| 5 | Meeting minutes | Whisper + LLM summary |

---

## Week 4 Labs

### Day 3–5 — Code Generator
| | |
|---|---|
| **Objective** | Port Python to C++/Rust for speed |
| **Approach** | Multi-model codegen → compile → benchmark |
| **Lessons** | LLM output must be validated; never trust without tests |

---

## Week 5 Labs — Insurellm RAG

### Day 1 — HR Chatbot
Load employee markdown, basic Gradio Q&A.

### Day 2 — Vector Store
| | |
|---|---|
| **Objective** | Build searchable knowledge base |
| **Approach** | RecursiveCharacterTextSplitter → Chroma → t-SNE viz |
| **Key files** | `week5/knowledge-base/`, `vector_db/` |

### Day 3 — LangChain RAG Chain
`week5/implementation/answer.py` — retriever + LLM invoke pattern.

### Day 4 — Evaluation
Run test suite against RAG pipeline. Measure retrieval and answer quality.

### Day 5 — Pro RAG
`week5/pro_implementation/` — reranking, query rewriting, merged context.

---

## Week 6 Labs — Price Prediction

### Day 1 — Data Curation
Build `Item` dataset, push to HuggingFace Hub.

### Day 2 — Preprocessing
Groq batch API to normalize product descriptions.

### Day 3 — Baselines
Trivial → Linear → Random Forest → XGBoost. Plot errors with Plotly.

### Day 4 — Neural Network
Train 10-layer residual DNN in PyTorch.

### Day 5 — OpenAI Fine-Tuning
JSONL → upload → train → inference on custom model ID.

---

## Week 7 Labs (Colab) — QLoRA

| Day | Lab |
|-----|-----|
| 1 | QLoRA intro |
| 2 | Prompt data + base model setup |
| 3–4 | Train lite and full adapters |
| 5 | Evaluate vs OpenAI fine-tuned model |

---

## Week 8 Labs — Deal Hunter

### Day 1 — Modal + SpecialistAgent
Deploy QLoRA pricer on Modal GPU. Test remote inference.

### Day 2 — RAG + Frontier + Ensemble
Connect Chroma product store. Build weighted ensemble pricer.

### Day 3 — Scanner + Messenger
| | |
|---|---|
| **Objective** | RSS deal scanning + push notifications |
| **Key files** | `scanner_agent.py`, `messaging_agent.py`, `deals.py` |
| **Lessons** | Structured outputs; Pushover integration; LiteLLM for messaging |

### Day 4 — Planners + Framework
`planning_agent.py`, `autonomous_planning_agent.py`, `deal_agent_framework.py`

### Day 5 — Gradio Finale
`price_is_right.py` — full UI with live logs, deal table, 3D vector plot.

---

## Lab Debugging Checklist

| Error | Likely cause | Fix |
|-------|--------------|-----|
| `AuthenticationError` | Missing API key | `.env` + `load_dotenv(override=True)` |
| `ModuleNotFoundError: agents` | Wrong working directory | Run from `week8/` or add to path |
| Stale agent code in notebook | Cached import | `importlib.reload()` or restart kernel |
| Chroma empty results | DB not ingested | Run ingest notebook first |
| Modal auth error | Token not set | `uv run modal token set ...` |
| Anthropic credit error | Wrong model/provider | Switch to OpenAI model in agent |
