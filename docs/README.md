# LLM Engineering — Knowledge Base

Internal engineering documentation derived from the **AI Engineer Core Track: LLM Engineering, RAG, QLoRA, Agents** course (Ed Donner, Udemy). Built from the labs, notebooks, and code in this repository.

---

## Course Summary

| | |
|---|---|
| **Duration** | 8 weeks · ~33.5 hours |
| **Format** | Jupyter notebooks + Python projects |
| **Stack** | OpenAI, Ollama, Gradio, LangChain, Chroma, HuggingFace, PyTorch, Modal |
| **Capstone** | Multi-agent deal hunter ("The Price Is Right") with RAG, ensemble ML, and push notifications |

### What This Course Teaches

1. How to call frontier LLM APIs and run models locally with Ollama
2. How to build user-facing AI apps with Gradio
3. How to use tool/function calling for agentic behavior
4. How HuggingFace Transformers, tokenizers, and pipelines work
5. How to use LLMs for code generation and performance porting
6. How to build production-style RAG systems with LangChain and Chroma
7. How to curate data, train baselines, fine-tune with OpenAI, and run QLoRA on open-source models
8. How to orchestrate multi-agent systems deployed on Modal

### Skills Gained

- Prompt engineering (system prompts, structured outputs, streaming)
- Web scraping for LLM context (`week1/scraper.py`)
- Multi-provider LLM access (OpenAI, Anthropic, Gemini, Groq, LiteLLM, Ollama)
- RAG pipeline design, evaluation, and advanced retrieval (reranking, query rewriting)
- ML baselines → neural networks → fine-tuning → QLoRA inference
- Agent architecture: scanner, planner, ensemble, messenger
- Cloud deployment with Modal serverless GPU

---

## Table of Contents

### Foundations

| Doc | Description |
|-----|-------------|
| [01-Introduction](./01-Introduction.md) | Course arc, setup, folder structure, learning path |
| [02-Concepts Overview](./02-Concepts/README.md) | Index of all concept modules |

### Concept Modules (by week)

| Module | Topics |
|--------|--------|
| [Week 1 — LLM APIs & Scraping](./02-Concepts/week1-llm-apis.md) | OpenAI, Ollama, scraping, tokenization, brochure generator |
| [Week 2 — Gradio & Tool Calling](./02-Concepts/week2-gradio-tools.md) | Multi-LLM, Gradio UI, function calling, airline assistant |
| [Week 3 — HuggingFace](./02-Concepts/week3-huggingface.md) | Pipelines, tokenizers, transformers, meeting minutes |
| [Week 4 — Code Generation](./02-Concepts/week4-code-generation.md) | Python → C++/Rust, benchmarking, multi-model codegen |
| [Week 5 — RAG](./02-Concepts/week5-rag.md) | Chroma, embeddings, LangChain, evaluation, pro RAG |
| [Week 6 — ML & OpenAI Fine-Tuning](./02-Concepts/week6-ml-finetuning.md) | Price prediction, baselines, DNN, OpenAI FT |
| [Week 7 — QLoRA](./02-Concepts/week7-qlora.md) | Parameter-efficient fine-tuning, Colab training |
| [Week 8 — Multi-Agent Systems](./02-Concepts/week8-agents.md) | Modal, agents, ensemble, autonomous planner |

### Reference

| Doc | Description |
|-----|-------------|
| [03-Labs](./03-Labs.md) | Every lab: objective, approach, implementation, lessons |
| [04-Cheat-Sheet](./04-Cheat-Sheet.md) | Commands, APIs, config, folder structure |
| [05-Interview-Questions](./05-Interview-Questions.md) | FAQ + scenario questions with answers |
| [06-Production-Guide](./06-Production-Guide.md) | How teams use these patterns in production |
| [07-Revision-Notes](./07-Revision-Notes.md) | One-page summaries per module |
| [Diagrams](./diagrams/architecture.md) | Architecture, sequence, and flow diagrams |

---

## Repository Map

```
llm_engineering/
├── week1/          # LLM APIs, Ollama, scraping, brochure
├── week2/          # Gradio, tool calling, multi-LLM
├── week3/          # HuggingFace (Colab labs)
├── week4/          # Code generation (C++/Rust)
├── week5/          # RAG — Insurellm knowledge worker
│   ├── knowledge-base/
│   ├── implementation/
│   └── pro_implementation/
├── week6/          # Price prediction capstone + OpenAI FT
│   └── pricer/
├── week7/          # QLoRA fine-tuning (Colab)
├── week8/          # Multi-agent deal hunter finale
│   └── agents/
├── setup/          # Environment setup & diagnostics
├── guides/         # Supplementary guides (Git, Python, Ollama, etc.)
└── docs/           # This knowledge base
```

---

## How to Use This Documentation

- **Revising for interviews:** Start with [07-Revision-Notes](./07-Revision-Notes.md), then drill into [05-Interview-Questions](./05-Interview-Questions.md).
- **Onboarding a teammate:** Share [01-Introduction](./01-Introduction.md) + [06-Production-Guide](./06-Production-Guide.md).
- **During development:** Keep [04-Cheat-Sheet](./04-Cheat-Sheet.md) open.
- **Understanding a lab:** Cross-reference [03-Labs](./03-Labs.md) with the matching concept module.

---

## Environment Quick Start

```bash
# From repo root
uv sync
cp .env.example .env   # add your API keys
```

Required keys vary by week — see [04-Cheat-Sheet](./04-Cheat-Sheet.md#environment-variables).
