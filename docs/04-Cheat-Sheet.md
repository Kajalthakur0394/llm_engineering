# Cheat Sheet

Quick reference for daily development and revision.

---

## Environment Variables

| Variable | Required for | Example |
|----------|--------------|---------|
| `OPENAI_API_KEY` | Weeks 1–8 | `sk-...` |
| `ANTHROPIC_API_KEY` | Week 2+ (optional) | `sk-ant-...` |
| `GOOGLE_API_KEY` | Gemini labs | `AI...` |
| `GROQ_API_KEY` | Week 4, 6 batch | `gsk_...` |
| `HF_TOKEN` | Weeks 6–8 Hub/Modal | `hf_...` |
| `PUSHOVER_USER` | Week 8 | `u_...` |
| `PUSHOVER_TOKEN` | Week 8 | `a_...` |
| `MODAL_TOKEN_ID` | Week 8 | `ak-...` |
| `MODAL_TOKEN_SECRET` | Week 8 | `as-...` |

```python
from dotenv import load_dotenv
import os
load_dotenv(override=True)
```

---

## Setup Commands

```bash
# Install dependencies
uv sync

# Ollama
ollama pull llama3.2
ollama run llama3.2
ollama list

# Modal (Week 8)
uv run modal token set --token-id ak-XXX --token-secret as-XXX
uv run modal run pricer_service2.py

# Run Gradio apps
cd week5 && python app.py
cd week8 && python price_is_right.py

# Diagnostics
python setup/diagnostics.py
```

---

## OpenAI Chat Completions

```python
from openai import OpenAI
client = OpenAI()

# Basic
response = client.chat.completions.create(
    model="gpt-4.1-nano",
    messages=[
        {"role": "system", "content": "You are helpful."},
        {"role": "user", "content": "Hello"},
    ],
)
text = response.choices[0].message.content

# Streaming
stream = client.chat.completions.create(model="...", messages=[...], stream=True)
for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")

# Structured output (Pydantic)
from pydantic import BaseModel

class DealSelection(BaseModel):
    deals: list

result = client.beta.chat.completions.parse(
    model="gpt-5-mini",
    messages=[...],
    response_format=DealSelection,
)
parsed = result.choices[0].message.parsed
```

---

## Tool Calling

```python
tools = [{"type": "function", "function": {
    "name": "my_tool",
    "description": "Does something",
    "parameters": {
        "type": "object",
        "properties": {"arg": {"type": "string"}},
        "required": ["arg"],
    },
}}]

response = client.chat.completions.create(
    model="gpt-4.1-nano",
    messages=messages,
    tools=tools,
)

if response.choices[0].message.tool_calls:
    for tc in response.choices[0].message.tool_calls:
        args = json.loads(tc.function.arguments)
        result = my_tool(**args)
        messages.append({"role": "tool", "tool_call_id": tc.id, "content": str(result)})
```

---

## LiteLLM

```python
from litellm import completion

response = completion(
    model="gpt-5-mini",  # or "claude-sonnet-4-5"
    messages=[{"role": "user", "content": "Hello"}],
)
text = response.choices[0].message.content
```

---

## Ollama

```python
import ollama

response = ollama.chat(
    model="llama3.2",
    messages=[{"role": "user", "content": "Hello"}],
)
```

---

## Gradio

```python
import gradio as gr

def chat(message, history):
    return "response"

gr.ChatInterface(chat, title="My Bot").launch()

# With streaming
def chat_stream(message, history):
    for token in tokens:
        yield token
```

---

## RAG (LangChain + Chroma)

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings, ChatOpenAI

# Ingest
splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)
chunks = splitter.split_documents(docs)
vectorstore = Chroma.from_documents(chunks, OpenAIEmbeddings(), persist_directory="vector_db")

# Query
retriever = vectorstore.as_retriever()
docs = retriever.invoke("question", k=10)
context = "\n\n".join(d.page_content for d in docs)
```

---

## Token Counting

```python
import tiktoken
enc = tiktoken.encoding_for_model("gpt-4o")
len(enc.encode("your text here"))
```

---

## HuggingFace Quick Reference

```python
from transformers import pipeline, AutoTokenizer, AutoModelForCausalLM

# Pipeline
pipe = pipeline("summarization")

# Raw model
tokenizer = AutoTokenizer.from_pretrained("model-id")
model = AutoModelForCausalLM.from_pretrained("model-id")
```

---

## PyTorch DNN Inference (Week 8)

```python
from agents.deep_neural_network import DeepNeuralNetworkInference
predictor = DeepNeuralNetworkInference("deep_neural_network.pth")
price = predictor.price(description)
```

---

## Folder Structure Quick Map

```
week1/scraper.py              # Web scraping utility
week5/knowledge-base/         # RAG corpus
week5/implementation/         # Basic RAG
week5/pro_implementation/     # Advanced RAG
week6/pricer/                 # ML + evaluation
week8/agents/                 # All agent classes
week8/products_vectorstore/   # Chroma DB
week8/memory.json             # Deal memory
week8/deal_agent_framework.py # Orchestrator
week8/price_is_right.py       # Gradio UI
```

---

## Model Selection Guide

| Task | Recommended model |
|------|-------------------|
| Cheap prototyping | `gpt-4.1-nano`, Ollama `llama3.2` |
| Structured JSON | `gpt-5-mini` with `response_format` |
| Complex reasoning | `gpt-5.1` |
| Local / private | Ollama |
| Embeddings (quality) | `text-embedding-3-large` |
| Embeddings (free) | `all-MiniLM-L6-v2` |

---

## Do's and Don'ts

| Do | Don't |
|----|-------|
| `load_dotenv(override=True)` every session | Hardcode API keys |
| Truncate/limit LLM inputs | Send unbounded HTML |
| Evaluate RAG before shipping | Assume retrieval works |
| Restart kernel after code changes | Reuse stale imports |
| Use structured outputs for agents | Parse JSON with regex |
| Set User-Agent when scraping | Blind `requests.get(url)` |
| Compare against baselines (Week 6) | Jump straight to neural nets |

---

## Jupyter Tips

```python
# Reload changed module
import importlib
import agents.messaging_agent as m
importlib.reload(m)

# Display markdown in notebook
from IPython.display import Markdown, display
display(Markdown(response))
```

---

## Keyboard Shortcuts (VS Code / Cursor)

| Action | Mac |
|--------|-----|
| Run cell | `Shift + Enter` |
| Run cell, stay | `Ctrl + Enter` |
| Restart kernel | Command Palette → "Restart" |
| Open preview (README) | Right-click → Open Preview |
