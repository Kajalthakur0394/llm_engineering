# Introduction

## The Learning Arc

This course is designed as an **8-week progression** where each week adds a layer of capability. You don't just learn APIs — you build systems that combine them.

```mermaid
flowchart TB
    subgraph W1["Week 1"]
        A1[Call LLM APIs]
        A2[Scrape websites]
        A3[Run Ollama locally]
    end
    subgraph W2["Week 2"]
        B1[Gradio UI]
        B2[Tool calling]
        B3[Multi-provider LLMs]
    end
    subgraph W3["Week 3"]
        C1[HuggingFace pipelines]
        C2[Tokenizers]
    end
    subgraph W4["Week 4"]
        D1[Code generation]
        D2[C++/Rust porting]
    end
    subgraph W5["Week 5"]
        E1[RAG with Chroma]
        E2[LangChain chains]
        E3[RAG evaluation]
    end
    subgraph W6["Week 6"]
        F1[Data curation]
        F2[ML baselines]
        F3[OpenAI fine-tuning]
    end
    subgraph W7["Week 7"]
        G1[QLoRA on Llama]
    end
    subgraph W8["Week 8"]
        H1[Modal deployment]
        H2[Multi-agent orchestration]
        H3[Ensemble pricing]
    end
    W1 --> W2 --> W3 --> W4 --> W5 --> W6 --> W7 --> W8
```

---

## Why This Structure Works

| Principle | How the course applies it |
|-----------|---------------------------|
| **Build, don't watch** | Every day has runnable notebooks |
| **Progressive complexity** | Week 1 = one API call; Week 8 = autonomous agents |
| **Real projects** | Insurellm RAG, Price Is Right capstone |
| **Multiple model providers** | Avoid vendor lock-in; use Ollama when APIs aren't needed |
| **Production patterns** | Evaluation, memory, vector stores, serverless GPU |

---

## Technologies Covered

### LLM Access
- **OpenAI** — Chat Completions, Structured Outputs, Fine-Tuning, Batch API
- **Anthropic / Gemini / Groq** — Multi-provider via LiteLLM
- **Ollama** — Local inference (`llama3.2`, etc.)

### Application Layer
- **Gradio** — Chat UIs, streaming, authentication
- **LangChain** — RAG chains, retrievers, document loaders
- **Pydantic** — Structured data models (`Deal`, `Item`, `Opportunity`)

### Data & Retrieval
- **ChromaDB** — Vector store for RAG
- **sentence-transformers** — Local embeddings (`all-MiniLM-L6-v2`)
- **BeautifulSoup + requests** — Web scraping

### ML & Fine-Tuning
- **scikit-learn / XGBoost** — Baseline models
- **PyTorch** — Deep neural network pricer
- **HuggingFace** — Datasets, Transformers, QLoRA/PEFT
- **OpenAI Fine-Tuning API** — Custom `gpt` models

### Infrastructure
- **Modal** — Serverless GPU for QLoRA inference
- **Pushover** — Push notifications for agent alerts
- **Google Colab** — GPU for Weeks 3 & 7

---

## Setup Essentials

Full instructions: `setup/SETUP-new.md`

```bash
git clone <repo>
cd llm_engineering
uv sync
```

Create `.env` in repo root:

```env
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...    # Week 2+, optional if using OpenAI only
HF_TOKEN=hf_...                 # Week 6+ for HuggingFace Hub
PUSHOVER_USER=u_...             # Week 8
PUSHOVER_TOKEN=a_...            # Week 8
MODAL_TOKEN_ID=ak-...           # Week 8
MODAL_TOKEN_SECRET=as-...       # Week 8
```

Load in every notebook:

```python
from dotenv import load_dotenv
load_dotenv(override=True)
```

### Ollama (Week 1+)

```bash
# Install from https://ollama.com
ollama pull llama3.2
ollama run llama3.2
```

> **Important:** Use `llama3.2`, not `llama3.3` 70B — too large for most home machines.

---

## Folder Structure Explained

| Path | Purpose |
|------|---------|
| `weekN/dayM.ipynb` | Daily lab notebooks |
| `weekN/weekN EXERCISE.ipynb` | End-of-week assignment |
| `week1/scraper.py` | Reusable web scraper (used across weeks) |
| `week5/knowledge-base/` | Markdown corpus for Insurellm RAG |
| `week5/implementation/` | Basic RAG (`answer.py`, `ingest.py`) |
| `week5/pro_implementation/` | Advanced RAG with reranking |
| `week6/pricer/` | Price prediction package |
| `week8/agents/` | All agent classes for capstone |
| `week8/products_vectorstore/` | Chroma DB (~800K products) |
| `guides/` | 14 supplementary notebooks |
| `community-contributions/` | Student project showcase |

---

## Capstone Projects

### Week 5 — Insurellm Expert Assistant
A RAG chatbot over company HR docs, contracts, and product specs. Teaches chunking, embedding, retrieval, and evaluation.

### Week 6–7 — The Price Is Right (Pricer)
Predict Amazon product prices using:
- Trivial / linear / Random Forest / XGBoost baselines
- PyTorch deep neural network
- OpenAI fine-tuned model
- QLoRA fine-tuned Llama 3.2

### Week 8 — Deal Hunter Agents
Autonomous system that:
1. **Scans** DealNews RSS feeds (GPT structured output)
2. **Estimates** true value via ensemble (RAG + QLoRA + DNN)
3. **Notifies** via Pushover when discount > $50

---

## Additional Context: Course Philosophy

Ed Donner emphasizes **tweaking code** over passive watching. The `community-contributions/` folders exist so students can submit PRs and extend labs. When learning, always:

1. Change the prompt and observe output differences
2. Swap models (OpenAI ↔ Ollama) to understand provider trade-offs
3. Break something intentionally, then read the error trace
4. Compare basic vs pro implementations (Week 5 RAG is a great example)

---

## Next Steps

→ [Week 1 Concepts](./02-Concepts/week1-llm-apis.md) to start revising  
→ [Labs Reference](./03-Labs.md) for lab-by-lab breakdown  
→ [Cheat Sheet](./04-Cheat-Sheet.md) for quick commands
