# Interview Preparation

Organized by topic. Answers reference patterns from this course.

---

## LLM Fundamentals

### Q: How does a chatbot "remember" previous messages?
**A:** It doesn't. The API is stateless. The client application resends the full conversation history with each request. More history = more input tokens = higher cost and latency.

**Follow-up:** How would you implement long-term memory?  
→ Summarize old turns, store in vector DB, retrieve relevant past context (RAG on conversation history).

### Q: What is the difference between temperature 0 and 1?
**A:** Temperature controls randomness. 0 = deterministic, greedy decoding. Higher = more creative/varied. Use 0 for factual/RAG tasks; higher for creative writing.

### Q: What are tokens?
**A:** Subword units the model processes. ~4 chars ≈ 1 token in English. Token count determines cost and context limits.

---

## Prompt Engineering

### Q: System vs user prompt?
**A:** System sets persistent behavior/rules. User is the human query. System prompt is the highest-leverage place for instructions.

### Q: How do you reduce hallucination?
**A:** RAG with grounded context, instruct model to say "I don't know", lower temperature, structured outputs, evaluation loop.

---

## RAG

### Q: Explain RAG architecture.
**A:** Embed documents → store in vector DB → on query, embed question → retrieve top-K similar chunks → inject into prompt → LLM generates grounded answer.

### Q: RAG vs fine-tuning?
**A:** RAG for fresh/factual data with easy updates. Fine-tuning for behavior, style, format. Often combined.

### Q: How do you evaluate RAG?
**A:** Retrieval precision (right chunks?), answer faithfulness (matches context?), answer relevance (addresses question?). Use held-out Q&A test set.

### Q: What is chunk overlap and why?
**A:** Overlapping text between consecutive chunks preserves context when sentences span chunk boundaries.

**Scenario:** RAG returns wrong HR policy for engineering question.  
→ Check chunk metadata filtering, separate collections per department, improve query rewriting.

---

## Tool Calling & Agents

### Q: What is function calling?
**A:** LLM receives tool schemas, decides which to invoke, returns structured args. Your code executes and returns results. Enables agents to take real actions.

### Q: Deterministic planner vs LLM planner?
**A:** Deterministic: fixed workflow, predictable, cheaper. LLM planner: flexible, handles ambiguity, costs more, harder to debug. Production often uses deterministic with LLM for specific decision steps.

### Q: Describe the Week 8 agent system.
**A:** ScannerAgent (RSS + structured LLM output) → EnsembleAgent (RAG frontier 80% + QLoRA specialist 10% + DNN 10%) → if discount > threshold → MessagingAgent (Pushover). AutonomousPlanningAgent orchestrates via tool calling.

**Follow-up:** Why ensemble instead of one model?  
→ Different models excel on different products; ensemble reduces single-model failure.

---

## Fine-Tuning & QLoRA

### Q: When to fine-tune vs prompt?
**A:** Fine-tune when you need consistent format/behavior at scale without huge prompts. Prompt when task is flexible or data changes frequently.

### Q: What is QLoRA?
**A:** Train small LoRA adapter matrices while base model stays frozen in 4-bit. Enables fine-tuning large models on limited GPU.

### Q: OpenAI fine-tuning vs QLoRA?
**A:** OpenAI: closed model, API-only, easy. QLoRA: open weights, self-host, Modal/GPU needed, more control, potentially cheaper at scale.

---

## Embeddings & Vector Search

### Q: How does semantic search differ from keyword search?
**A:** Embeddings capture meaning — "PTO policy" matches "vacation days". Keyword search needs exact term overlap.

### Q: Cosine similarity vs Euclidean distance?
**A:** Cosine measures angle (direction), invariant to magnitude. Standard for normalized text embeddings.

---

## Production & Infrastructure

### Q: Why Modal for Week 8?
**A:** Serverless GPU — no server management, pay per use, scales to zero. Good for inference workloads with burst traffic.

### Q: How would you deploy a RAG chatbot to production?
**A:** Ingest pipeline (scheduled), vector DB (Pinecone/Chroma/Weaviate), API layer (FastAPI), caching, auth, evaluation monitoring, fallback when retrieval empty.

### Q: What monitoring would you add to an agent system?
**A:** Tool call success rate, latency per agent, notification duplicates, price estimate drift, API cost per run, error rates.

---

## Scenario Questions

### Scenario 1: API costs spike 10×
**Diagnose:** Check token counts (history bloat?), model upgrade?, loop calling LLM repeatedly?  
**Fix:** Truncate history, cache responses, cheaper model for subtasks, rate limiting.

### Scenario 2: Agent sends duplicate notifications
**Diagnose:** Memory not persisting? URL dedup failing? Autonomous planner calling notify twice?  
**Fix:** Check `memory.json` writes, `fetch_deals` filter, guard in `notify_user_of_deal`.

### Scenario 3: RAG answers confidently but wrongly
**Diagnose:** Bad retrieval — wrong chunks in context.  
**Fix:** Reranking, metadata filters, evaluation suite, "I don't know" instruction, show sources to user.

### Scenario 4: Fine-tuned model worse than baseline
**Diagnose:** Bad training data, overfitting, wrong prompt format at inference.  
**Fix:** Inspect JSONL samples, compare eval harness, verify inference prompt matches training format.

---

## Quick-Fire Round

| Question | One-line answer |
|----------|-----------------|
| Stateless API? | Resend history each call |
| Best model for JSON? | Structured outputs / function calling |
| Free local LLM? | Ollama |
| Vector DB in course? | Chroma |
| Chunk size starting point? | 500 chars, 100 overlap |
| Ensemble weights? | 0.8 / 0.1 / 0.1 |
| Discount threshold? | $50 |
| Week 5 company? | Insurellm |
| Week 8 capstone? | Deal hunter agents |
| Colab weeks? | 3 and 7 |
