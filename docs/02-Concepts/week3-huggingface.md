# Module 3 — HuggingFace Transformers

**Notebooks:** `week3/day1.ipynb` → `day5.ipynb` (GPU labs run in **Google Colab**)  
**Key file:** `week3/visualizer.py`

> **Additional Context:** Local notebooks are stubs with Colab links. Actual GPU work happens in Colab where CUDA is available.

---

## 3.1 HuggingFace Ecosystem

### Definition
Open platform for models, datasets, and ML tools. **Transformers** library provides pre-trained models for NLP, vision, audio.

### Purpose
- Access thousands of open-weight models
- Standardized APIs (pipelines, tokenizers, models)
- Share models via HuggingFace Hub

---

## 3.2 Pipelines (Day 2)

### Definition
High-level API: input text → model → output, in a few lines.

```python
from transformers import pipeline

classifier = pipeline("sentiment-analysis")
result = classifier("I love this course!")
# [{'label': 'POSITIVE', 'score': 0.99}]
```

### Purpose
Fastest path to run a pre-trained model without understanding internals.

### Pipeline types used in course
- Text classification
- Summarization
- Question answering
- Audio transcription (Whisper — Day 5 meeting minutes)

---

## 3.3 Tokenizers (Day 3)

### Definition
Convert text ↔ token IDs using model-specific vocabulary and rules (BPE, WordPiece, etc.).

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
tokens = tokenizer.encode("Hello world")
decoded = tokenizer.decode(tokens)
```

### Why tokenizers differ per model

Each model trained with specific tokenization. Using wrong tokenizer = garbage output.

### Connection to Week 1

`tiktoken` (OpenAI) vs HF tokenizers (open models) — same concept, different implementations.

---

## 3.4 Models (Day 4)

### Definition
Raw PyTorch/TensorFlow model weights + architecture.

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.2-1B")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-1B")
```

### Pipeline vs Model

| Pipeline | Model |
|----------|-------|
| Easy, opinionated | Full control |
| Good for demos | Required for fine-tuning |

---

## 3.5 Meeting Minutes Creator (Day 5)

### Objective
Upload audio → transcribe → summarize into meeting minutes.

### Pipeline
1. Audio upload (Gradio)
2. Whisper transcription (speech → text)
3. LLM summarization (structured minutes)

### Real-world use case
Meeting assistants (Otter, Fireflies) use the same transcribe → summarize pattern.

---

## Module 3 — Interview Questions

**Q: Pipeline vs raw Model?**  
A: Pipeline wraps tokenizer + model + post-processing. Model gives raw logits/hidden states for custom training/inference.

**Q: Why Colab for Week 3?**  
A: GPU required for reasonable inference speed on non-trivial models; most laptops lack CUDA.

---

## Module 3 — One-Page Revision

- **HF Hub:** models + datasets
- **Pipeline:** one-liner inference
- **Tokenizer:** text ↔ IDs (model-specific)
- **Day 5:** Whisper + LLM = meeting minutes
