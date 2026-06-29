# Module 8 — Multi-Agent Systems & Modal

**Notebooks:** `week8/day1.ipynb` → `day5.ipynb`  
**Key files:** `week8/agents/`, `week8/deal_agent_framework.py`, `week8/price_is_right.py`

**Finale:** "The Price Is Right" — autonomous deal hunter.

---

## 8.1 Agent Architecture Overview

```mermaid
flowchart TB
    subgraph Input
        RSS[DealNews RSS Feeds]
    end

    subgraph Agents
        SA[ScannerAgent]
        PA[PlanningAgent / AutonomousPlanningAgent]
        EA[EnsembleAgent]
        FA[FrontierAgent]
        SPA[SpecialistAgent]
        NNA[NeuralNetworkAgent]
        MA[MessagingAgent]
    end

    subgraph Output
        PO[Pushover Notification]
        MEM[(memory.json)]
    end

    RSS --> SA
    PA --> SA
    SA -->|DealSelection| PA
    PA --> EA
    EA --> FA
    EA --> SPA
    EA --> NNA
    PA -->|discount > $50| MA
    MA --> PO
    PA --> MEM
```

---

## 8.2 Base Agent Class

### From `week8/agents/agent.py`

```python
class Agent:
    name: str = ""
    color: str = '\033[37m'

    def log(self, message):
        color_code = self.BG_BLACK + self.color
        message = f"[{self.name}] {message}"
        logging.info(color_code + message + self.RESET)
```

### Purpose
- Consistent colored logging per agent
- Abstract superclass for all specialized agents
- Makes Gradio live log viewer readable during runs

---

## 8.3 ScannerAgent

### Role
1. Fetch deals from DealNews RSS (`ScrapedDeal.fetch()`)
2. Filter out URLs already in memory (no duplicates)
3. GPT-5-mini **structured output** → top 5 deals with clear prices

### Key design decisions

**Structured outputs (Pydantic):**
```python
result = self.openai.beta.chat.completions.parse(
    model=self.MODEL,
    messages=messages,
    response_format=DealSelection,
)
```

**Why structured output?** Reliable JSON parsing — no regex on free-form LLM text.

**Price validation in prompt:** Explicitly warns against "$XXX off" deals where true price is ambiguous.

---

## 8.4 EnsembleAgent — Weighted Model Blend

### From `week8/agents/ensemble_agent.py`

```python
def price(self, description: str) -> float:
    rewrite = self.preprocessor.preprocess(description)
    specialist = self.specialist.price(rewrite)
    frontier = self.frontier.price(rewrite)
    neural_network = self.neural_network.price(rewrite)
    combined = frontier * 0.8 + specialist * 0.1 + neural_network * 0.1
    return combined
```

| Component | Weight | Source |
|-----------|--------|--------|
| FrontierAgent | 80% | RAG + GPT-5.1 |
| SpecialistAgent | 10% | QLoRA on Modal |
| NeuralNetworkAgent | 10% | Local PyTorch DNN |

### Why ensemble?

No single model is best at all product categories. RAG handles common items; specialist handles fine-tuned patterns; DNN adds numeric stability.

### Preprocessor

Normalizes deal text via LiteLLM/Ollama before pricing — same `Preprocessor` from Week 6.

---

## 8.5 FrontierAgent — RAG Pricing

### Flow
1. Embed product description with `all-MiniLM-L6-v2`
2. Query Chroma `products` collection for similar items
3. Build context with similar products + their prices
4. GPT-5.1 estimates price from description + context

```python
def make_context(self, similars, prices):
    message = "To provide some context, here are similar items...\n\n"
    for similar, price in zip(similars, prices):
        message += f"Potentially related product:\n{similar}\nPrice is ${price:.2f}\n\n"
    return message
```

**Same RAG pattern as Week 5** — retrieve similar docs, inject as context, generate answer (here: a price number).

---

## 8.6 SpecialistAgent — Modal QLoRA

### Role
Calls fine-tuned Llama 3.2 deployed on Modal (`pricer_service2.py`).

### Why Modal?
- GPU inference without managing servers
- HuggingFace cache volume for fast cold starts
- Pay per second of GPU use

---

## 8.7 MessagingAgent

### Role
Craft exciting 2–3 sentence push notification via LiteLLM, send via Pushover API.

```python
payload = {
    "user": self.pushover_user,
    "token": self.pushover_token,
    "message": text,
    "sound": "cashregister",
}
requests.post(pushover_url, data=payload)
```

---

## 8.8 PlanningAgent vs AutonomousPlanningAgent

### PlanningAgent (Day 4)
Deterministic orchestration:
```
scan → for each deal → estimate → if discount > $50 → notify
```

### AutonomousPlanningAgent (Day 4–5)
GPT-5.1 with **tool calling** decides when to scan, estimate, notify:

| Tool | Action |
|------|--------|
| `scan_the_internet_for_bargains` | Calls ScannerAgent |
| `estimate_true_value` | Calls EnsembleAgent |
| `notify_user_of_deal` | Calls MessagingAgent |

```python
scan_function = {
    "name": "scan_the_internet_for_bargains",
    "description": "Returns top bargains scraped from the internet...",
    "parameters": {"type": "object", "properties": {}, ...},
}
```

### When deterministic vs autonomous?

| Deterministic planner | Autonomous planner |
|----------------------|-------------------|
| Predictable, debuggable | Flexible, handles edge cases |
| Production workflows | Research / complex goals |
| Lower cost | More LLM calls |

---

## 8.9 DealAgentFramework

### From `week8/deal_agent_framework.py`

Orchestrates the full system:
- Loads Chroma `products_vectorstore`
- Reads/writes `memory.json` (past opportunities)
- Lazy-init agents on first run
- t-SNE visualization of product vectors in Gradio UI

```python
class DealAgentFramework:
    DB = "products_vectorstore"
    MEMORY_FILENAME = "memory.json"

    def __init__(self):
        client = chromadb.PersistentClient(path=self.DB)
        self.memory = self.read_memory()
        self.collection = client.get_or_create_collection("products")
```

---

## 8.10 Modal Deployment (Day 1)

### What Modal provides
- Serverless Python functions on cloud GPUs
- `@app.function(gpu="T4")` decorators
- Secrets management for HF tokens

### Pattern

```python
import modal

app = modal.App("pricer")

@app.cls(gpu="T4", volumes={"/cache": volume})
class Pricer:
    @modal.enter()
    def load_model(self):
        # Load QLoRA model once on container start
        ...
    
    @modal.method()
    def price(self, description: str) -> float:
        ...
```

---

## 8.11 Day 5 — Gradio Finale

`week8/price_is_right.py`:
- Live agent log stream
- Deal opportunity table
- 3D t-SNE plot of product embeddings by category
- Run button triggers full agent framework

---

## Module 8 — Interview Questions

**Q: Explain the full deal hunter pipeline.**  
A: RSS scrape → LLM selects deals → ensemble prices each → if estimated value minus deal price > threshold → push notification. Memory prevents duplicate alerts.

**Q: Why 80/10/10 ensemble weights?**  
A: RAG+frontier model most reliable on diverse products; specialist and DNN add signal without overpowering. Weights tuned empirically — in production you'd validate on holdout set.

**Q: ScannerAgent structured output vs raw JSON prompt?**  
A: Pydantic parse guarantees schema; eliminates JSON decode errors and missing fields.

**Q: Modal vs self-hosted GPU?**  
A: Modal: zero ops, cold start latency, pay-per-use. Self-hosted: lower latency at scale, fixed cost, ops burden.

**Scenario:** Agent notifies twice for same deal.  
→ Check memory dedup in `fetch_deals` and `notify_user_of_deal` guard in AutonomousPlanningAgent.

---

## Module 8 — One-Page Revision

- **Agents:** Scanner, Ensemble (Frontier+Specialist+DNN), Messenger, Planner
- **Ensemble:** 0.8 frontier + 0.1 specialist + 0.1 DNN
- **FrontierAgent:** Chroma RAG pricing
- **AutonomousPlanningAgent:** GPT tool calling orchestration
- **Modal:** serverless QLoRA inference
- **Framework:** Chroma + memory.json + Gradio UI
