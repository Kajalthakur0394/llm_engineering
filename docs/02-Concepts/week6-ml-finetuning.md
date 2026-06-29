# Module 6 — ML Baselines & OpenAI Fine-Tuning

**Notebooks:** `week6/day1.ipynb` → `day5.ipynb`  
**Package:** `week6/pricer/`

**Capstone thread:** Predict Amazon product prices from descriptions.

---

## 6.1 Data Curation (Day 1)

### `Item` model (`week6/pricer/items.py`)

Pydantic model representing a product:

```python
class Item(BaseModel):
    title: str
    category: str
    price: float
    full: str  # full description text
```

### Purpose
Structured data enables ML training, evaluation, and HuggingFace Hub sharing.

### HuggingFace Hub

Dataset uploaded for reuse in Weeks 7–8. Pattern: curate once, train many ways.

---

## 6.2 Preprocessing (Day 2)

### Preprocessor
Uses LLM (Groq batch API) to normalize messy product text into consistent prompts.

### Why preprocess?

Raw Amazon descriptions are noisy. Cleaner text → better model inputs → better predictions.

### Batch API

Submit many requests asynchronously — cheaper and faster for large datasets.

---

## 6.3 Evaluation Framework

### `Tester` class (`week6/pricer/evaluator.py`)

```python
def evaluate(predictor, dataset):
    # Runs predictions in parallel
    # Computes average error
    # Plots error distribution with Plotly
```

**Reused in Week 7 and Week 8** — same evaluation harness across all model types.

---

## 6.4 Baseline Models (Day 3)

| Model | Role |
|-------|------|
| Trivial (mean price) | Sanity check — beat this or something's wrong |
| Linear Regression | Simple text features → price |
| Random Forest | Non-linear tabular baseline |
| XGBoost | Strong classical ML baseline |

### Why baselines first?

Before fancy neural nets, prove the problem is learnable. If XGBoost fails, data or features are broken.

---

## 6.5 Deep Neural Network (Day 4)

### `DeepNeuralNetwork` (`week6/pricer/deep_neural_network.py`)

10-layer residual network in PyTorch. Takes embedded product features → predicts price.

### Ensemble weight in Week 8

NeuralNetworkAgent contributes **10%** to final price estimate.

---

## 6.6 OpenAI Fine-Tuning (Day 5)

### Process

```mermaid
flowchart LR
    A[Items dataset] --> B[JSONL prompt/completion pairs]
    B --> C[Upload to OpenAI]
    C --> D[Create fine-tune job]
    D --> E[Custom model ID]
    E --> F[Inference via API]
```

### JSONL format

```json
{"messages": [{"role": "user", "content": "..."}, {"role": "assistant", "content": "42.99"}]}
```

### When OpenAI FT vs QLoRA (Week 7)

| OpenAI FT | QLoRA |
|-----------|-------|
| Closed model, easy API | Open weights, self-host |
| Pay per token | GPU cost upfront |
| No infrastructure | Modal/Colab deployment |

---

## Module 6 — Interview Questions

**Q: Why evaluate trivial baseline first?**  
A: Establishes floor. If complex model can't beat mean price, debug data/features before tuning architecture.

**Q: Fine-tuning vs prompting with examples?**  
A: FT bakes behavior into weights (consistent, fast inference). Few-shot prompting is flexible but costs tokens every call.

---

## Module 6 — One-Page Revision

- **Item** Pydantic model → HF Hub
- **Baselines:** trivial → linear → RF → XGBoost
- **DNN:** PyTorch residual net
- **OpenAI FT:** JSONL → upload → custom model name
