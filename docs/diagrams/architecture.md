# Architecture Diagrams

Visual reference for the course's major systems. All diagrams use Mermaid (renders in GitHub, Cursor, and most Markdown viewers).

---

## Course Progression

```mermaid
flowchart LR
    W1[Week 1<br/>APIs + Ollama] --> W2[Week 2<br/>Gradio + Tools]
    W2 --> W3[Week 3<br/>HuggingFace]
    W3 --> W4[Week 4<br/>Code Gen]
    W4 --> W5[Week 5<br/>RAG]
    W5 --> W6[Week 6<br/>ML + FT]
    W6 --> W7[Week 7<br/>QLoRA]
    W7 --> W8[Week 8<br/>Agents]
```

---

## Week 1 — Brochure Generator Pipeline

```mermaid
flowchart TB
    URL[Company URL] --> FetchLinks[fetch_website_links]
    FetchLinks --> SelectLLM[GPT selects relevant links]
    SelectLLM --> ScrapePages[Scrape each page]
    ScrapePages --> BrochureLLM[GPT writes brochure]
    BrochureLLM --> Stream[Stream to user]
```

---

## Week 2 — Tool Calling Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant L as LLM
    participant T as Tool Handler
    participant API as External API

    U->>L: "What's the price to NYC?"
    L->>T: tool_call: get_flight_price(destination="NYC")
    T->>API: fetch price
    API->>T: $450
    T->>L: tool_result: $450
    L->>U: "Flights to NYC start at $450"
```

---

## Week 5 — RAG Architecture

```mermaid
flowchart TB
    subgraph Ingest
        MD[Markdown docs] --> Split[Text splitter]
        Split --> Embed1[Embed chunks]
        Embed1 --> Chroma[(Chroma DB)]
    end

    subgraph Query
        Q[User question] --> Embed2[Embed question]
        Embed2 --> Search[Similarity search]
        Chroma --> Search
        Search --> TopK[Top-K chunks]
        TopK --> Prompt[System prompt + context]
        Prompt --> GPT[GPT]
        GPT --> Answer[Grounded answer]
    end
```

---

## Week 6 — Price Prediction Model Progression

```mermaid
flowchart TB
    Data[Amazon Items Dataset] --> Pre[LLM Preprocessor]
    Pre --> Split[Train/Test split]

    Split --> Trivial[Trivial baseline]
    Split --> Linear[Linear Regression]
    Split --> RF[Random Forest]
    Split --> XGB[XGBoost]
    Split --> DNN[PyTorch DNN]
    Split --> OpenAI[OpenAI Fine-tune]
    Split --> QLoRA[QLoRA Llama - Week 7]

    Trivial --> Eval[Tester.evaluate]
    Linear --> Eval
    RF --> Eval
    XGB --> Eval
    DNN --> Eval
    OpenAI --> Eval
    QLoRA --> Eval
```

---

## Week 8 — Full Agent System

```mermaid
flowchart TB
    subgraph Triggers
        BTN[Gradio Run Button]
        CRON[Scheduled run]
    end

    subgraph Orchestration
        APA[AutonomousPlanningAgent<br/>GPT-5.1 + tools]
        PA[PlanningAgent<br/>deterministic]
    end

    subgraph Scan
        RSS[DealNews RSS]
        SA[ScannerAgent]
        RSS --> SA
    end

    subgraph Price
        EA[EnsembleAgent]
        FA[FrontierAgent<br/>RAG 80%]
        SPA[SpecialistAgent<br/>QLoRA 10%]
        NNA[NeuralNetworkAgent<br/>DNN 10%]
        EA --> FA
        EA --> SPA
        EA --> NNA
        Chroma[(products_vectorstore)] --> FA
        Modal[Modal GPU] --> SPA
    end

    subgraph Notify
        MA[MessagingAgent]
        PO[Pushover → Phone]
        MA --> PO
    end

    subgraph Persist
        MEM[(memory.json)]
    end

    BTN --> APA
    CRON --> PA
    APA --> SA
    PA --> SA
    SA -->|deals| APA
    SA -->|deals| PA
    APA --> EA
    PA --> EA
    APA -->|discount > $50| MA
    PA -->|discount > $50| MA
    APA --> MEM
    PA --> MEM
```

---

## Week 8 — Ensemble Pricing Detail

```mermaid
flowchart LR
    Desc[Product description] --> Pre[Preprocessor<br/>LiteLLM/Ollama]
    Pre --> FA[FrontierAgent<br/>Chroma + GPT-5.1]
    Pre --> SA[SpecialistAgent<br/>Modal QLoRA]
    Pre --> NN[NeuralNetworkAgent<br/>PyTorch DNN]

    FA -->|× 0.8| Sum[Weighted sum]
    SA -->|× 0.1| Sum
    NN -->|× 0.1| Sum
    Sum --> Price[Final estimate]
```

---

## Week 8 — Modal Deployment

```mermaid
sequenceDiagram
    participant App as Local Agent
    participant Modal as Modal Cloud
    participant HF as HuggingFace Hub
    participant GPU as T4 GPU

    App->>Modal: price(description)
    Modal->>GPU: Load QLoRA adapter from cache volume
    GPU->>HF: Download if not cached
    GPU->>GPU: Inference
    GPU->>Modal: price float
    Modal->>App: $149.99
```

---

## Week 5 Basic vs Pro RAG

```mermaid
flowchart TB
    subgraph Basic["Basic RAG (implementation/)"]
        Q1[Question] --> R1[Retrieve top-K]
        R1 --> G1[Generate answer]
    end

    subgraph Pro["Pro RAG (pro_implementation/)"]
        Q2[Question] --> RW[Query rewrite]
        RW --> R2[Retrieve top-K]
        R2 --> RR[Rerank]
        RR --> MC[Merge context]
        MC --> G2[Generate answer]
    end
```

---

## Data Flow — Insurellm (Week 5)

```mermaid
flowchart LR
    subgraph Corpus
        HR[employees/]
        CO[contracts/]
        PR[products/]
        CP[company/]
    end

    Corpus --> KB[knowledge-base/]
    KB --> Ingest[ingest.py]
    Ingest --> VDB[(vector_db/)]
    VDB --> App[Gradio app.py]
    User --> App
```

---

## Agent Class Hierarchy

```mermaid
classDiagram
    class Agent {
        +name: str
        +color: str
        +log(message)
    }

    class ScannerAgent {
        +scan(memory)
        +fetch_deals()
    }

    class EnsembleAgent {
        +price(description)
    }

    class FrontierAgent {
        +price(description)
        +make_context()
    }

    class SpecialistAgent {
        +price(description)
    }

    class NeuralNetworkAgent {
        +price(description)
    }

    class MessagingAgent {
        +notify()
        +push()
        +craft_message()
    }

    class PlanningAgent {
        +run()
    }

    class AutonomousPlanningAgent {
        +scan_the_internet_for_bargains()
        +estimate_true_value()
        +notify_user_of_deal()
    }

    Agent <|-- ScannerAgent
    Agent <|-- EnsembleAgent
    Agent <|-- MessagingAgent
    Agent <|-- PlanningAgent
    Agent <|-- AutonomousPlanningAgent
    EnsembleAgent --> FrontierAgent
    EnsembleAgent --> SpecialistAgent
    EnsembleAgent --> NeuralNetworkAgent
    AutonomousPlanningAgent --> ScannerAgent
    AutonomousPlanningAgent --> EnsembleAgent
    AutonomousPlanningAgent --> MessagingAgent
```
