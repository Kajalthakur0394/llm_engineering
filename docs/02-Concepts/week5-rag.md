# Module 5 — RAG (Retrieval-Augmented Generation)

**Notebooks:** `week5/day1.ipynb` → `day5.ipynb`  
**Key files:** `week5/implementation/answer.py`, `week5/pro_implementation/`, `week5/app.py`

**Business context:** Insurellm — fictional insurance-tech company. You build an internal knowledge assistant.

---

## 5.1 What is RAG?

### Definition
RAG = **Retrieve** relevant documents + **Augment** the LLM prompt with that context + **Generate** an answer grounded in those docs.

### Purpose
LLMs hallucinate and have knowledge cutoffs. RAG grounds answers in **your** data without retraining the model.

### Real-world analogy
Open-book exam vs closed-book. RAG lets the model "look up" facts before answering.

```mermaid
flowchart LR
    Q[User Question] --> E[Embed Question]
    E --> VS[(Vector Store)]
    VS --> R[Top-K Chunks]
    R --> P[Prompt + Context]
    P --> LLM[GPT]
    LLM --> A[Grounded Answer]
```

---

## 5.2 Embeddings

### Definition
Dense vector representations of text where semantically similar content has similar vectors.

### Purpose
Enable **semantic search** — find "vacation policy" when user asks "how many PTO days?"

### From `week5/implementation/answer.py`

```python
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(model="text-embedding-3-large")
# Alternative (local, free):
# embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
```

| Embedding | Pros | Cons |
|-----------|------|------|
| OpenAI `text-embedding-3-large` | High quality | API cost |
| `all-MiniLM-L6-v2` | Free, local | Lower quality on domain jargon |

**Used in Week 8:** FrontierAgent uses `all-MiniLM-L6-v2` for product similarity search.

---

## 5.3 Vector Store (Chroma)

### Definition
Database optimized for storing embeddings and retrieving nearest neighbors by cosine similarity.

### Ingestion pipeline (Day 2)

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_chroma import Chroma

splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)
chunks = splitter.split_documents(documents)

vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="vector_db",
)
```

### Why chunk?

- Embedding models have input limits
- Smaller chunks = more precise retrieval
- Overlap preserves context across chunk boundaries

### Chunk size trade-offs

| Smaller chunks | Larger chunks |
|----------------|---------------|
| Precise retrieval | More context per hit |
| May miss broader context | May include irrelevant text |

---

## 5.4 RAG Answer Pipeline

### From `week5/implementation/answer.py`

```python
def answer_question(question: str, history: list[dict] = []) -> tuple[str, list[Document]]:
    combined = combined_question(question, history)
    docs = retriever.invoke(combined, k=RETRIEVAL_K)
    context = "\n\n".join(doc.page_content for doc in docs)
    system_prompt = SYSTEM_PROMPT.format(context=context)
    messages = [SystemMessage(content=system_prompt)]
    messages.extend(convert_to_messages(history))
    messages.append(HumanMessage(content=question))
    response = llm.invoke(messages)
    return response.content, docs
```

### Why combine history into retrieval query?

Follow-up questions like "what about dental?" need prior context to retrieve relevant chunks.

### System prompt pattern

```
You are a knowledgeable assistant for Insurellm.
If relevant, use the given context to answer.
If you don't know, say so.
Context: {context}
```

**Critical:** "If you don't know, say so" reduces hallucination when retrieval misses.

---

## 5.5 RAG Evaluation (Day 4)

### Why evaluate?

Bad retrieval → confident wrong answers (worst failure mode).

### Metrics to track

| Metric | What it measures |
|--------|------------------|
| Retrieval precision | Are returned chunks relevant? |
| Answer faithfulness | Does answer match retrieved context? |
| Answer relevance | Does it address the question? |

Files: `week5/evaluation/eval.py`, `tests.jsonl`

---

## 5.6 Pro RAG (Day 5)

Advanced techniques in `week5/pro_implementation/`:

| Technique | Purpose |
|-----------|---------|
| **Query rewriting** | Reformulate vague questions for better retrieval |
| **Reranking** | Re-score top-K chunks with a cross-encoder |
| **Merged context** | Deduplicate and merge overlapping chunks |

### When basic RAG isn't enough

- Users ask ambiguous questions
- Chunks overlap heavily
- Domain terminology doesn't match user language

---

## 5.7 LangChain 1.0 Pattern (Day 3)

Modern LangChain uses `invoke()` on composable chains:

```python
# Retriever + LLM chain pattern
retriever = vectorstore.as_retriever()
# chain = retriever | format_docs | prompt | llm
response = llm.invoke(messages)
```

---

## Module 5 — Interview Questions

**Q: RAG vs fine-tuning — when to use which?**  
A: RAG when you need fresh/ factual docs and quick updates. Fine-tuning when you need style, format, or task-specific behavior baked into weights.

**Q: What happens if retrieval returns irrelevant chunks?**  
A: Model may hallucinate or give wrong answers confidently. Fix: better chunking, reranking, query rewriting, evaluation.

**Q: Why chunk overlap?**  
A: Prevents sentences split across chunks from losing meaning at boundaries.

**Scenario:** Insurellm bot answers HR questions with product info.  
→ Retrieval conflating corpora; filter by metadata/source; separate collections per domain.

---

## Module 5 — One-Page Revision

- **RAG:** embed → retrieve top-K → inject context → generate
- **Chroma:** persist with `persist_directory`
- **Chunk:** 500 chars, 100 overlap (starting point, tune per domain)
- **Evaluate:** retrieval + answer quality
- **Pro:** rewrite queries, rerank, merge context
