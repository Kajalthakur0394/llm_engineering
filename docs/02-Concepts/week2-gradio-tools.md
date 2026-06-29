# Module 2 — Gradio, Multi-LLM & Tool Calling

**Notebooks:** `week2/day1.ipynb` → `day5.ipynb`, `week2 EXERCISE.ipynb`

---

## 2.1 Frontier Model APIs & LiteLLM

### Definition
**Frontier models** are the latest high-capability LLMs (GPT-5, Claude, Gemini, Groq-hosted models). **LiteLLM** provides a unified interface across providers.

### Purpose
- Swap providers without rewriting integration code
- Compare model quality on the same prompt
- Fallback if one provider is down

### LiteLLM syntax

```python
from litellm import completion

response = completion(
    model="gpt-5-mini",           # or "claude-sonnet-4-5", "gemini/gemini-2.0-flash"
    messages=[{"role": "user", "content": "Hello"}],
)
text = response.choices[0].message.content
```

### Why LiteLLM exists

Each provider has slightly different SDKs. LiteLLM normalizes to an OpenAI-like response shape so agent code stays provider-agnostic — used heavily in Week 8's `MessagingAgent`.

### Best practices

- Set provider API keys in `.env` (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc.)
- Use LiteLLM model strings with provider prefix when ambiguous: `anthropic/claude-3-haiku`

---

## 2.2 Gradio — AI Web UIs

### Definition
Python library for building shareable web interfaces for ML/AI demos in minutes.

### Purpose
Turn notebook experiments into interactive apps without writing HTML/JS.

### Basic chat interface

```python
import gradio as gr

def chat(message, history):
    response = client.chat.completions.create(
        model="gpt-4.1-nano",
        messages=[{"role": "user", "content": message}],
    )
    return response.choices[0].message.content

gr.ChatInterface(chat).launch()
```

### Week 2 features covered

| Feature | Use case |
|---------|----------|
| `ChatInterface` | Simple chatbots |
| Streaming (`yield`) | Token-by-token display |
| Authentication | Restrict access |
| Dark mode / CSS | Branding |
| Event hooks | Button triggers, state |

### Real-world use case

Internal demo tools, POC chatbots, human-in-the-loop review UIs — Gradio is common in ML teams before a full frontend is built.

### Pitfalls

- `launch(share=True)` creates public URL — don't use with sensitive data
- Blocking calls freeze UI — use streaming or async for long LLM calls

---

## 2.3 Tool / Function Calling

### Definition
Giving the LLM a schema of **functions it can call**. The model returns a structured request to invoke a tool; your code executes it and sends results back.

### Purpose
Connect LLMs to **real actions**: database queries, API calls, booking systems.

### Real-world analogy
The LLM is a manager who writes work orders. Your Python code is the worker who actually executes them.

### Airline Assistant pattern (Day 4–5)

```mermaid
sequenceDiagram
    participant User
    participant LLM
    participant Code as Python Tools

    User->>LLM: "Book me a flight to NYC"
    LLM->>Code: tool_call: get_flight_price(destination="NYC")
    Code->>LLM: {"price": 450}
    LLM->>User: "Flights to NYC start at $450"
```

### Tool schema example

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_flight_price",
        "description": "Get the price of a flight to a destination",
        "parameters": {
            "type": "object",
            "properties": {
                "destination": {"type": "string", "description": "City name"},
            },
            "required": ["destination"],
        },
    },
}]
```

### Handler pattern

```python
def handle_tool_call(message):
    for tool_call in message.tool_calls:
        name = tool_call.function.name
        args = json.loads(tool_call.function.arguments)
        if name == "get_flight_price":
            result = get_flight_price(**args)
        # append tool result to messages, call LLM again
```

### Why this works

The LLM handles **language understanding**; your code handles **deterministic execution**. This separation is the foundation of agentic systems in Week 8.

### Common mistakes

- Vague tool descriptions → model picks wrong tool
- Missing `required` fields → malformed args
- Not looping after tool result → model never sees tool output

---

## 2.4 Training vs Inference (Day 1 concept)

### Definition
- **Training:** Updating model weights on data (expensive, rare for app devs)
- **Inference:** Running the trained model on new inputs (what you do daily)

### Why it matters

When someone says "fine-tune GPT" (Week 6), that's training. When you call `chat.completions.create`, that's inference. Different cost profiles, different APIs.

---

## Module 2 — Interview Questions

**Q: What is function calling and why not just prompt the model to return JSON?**  
A: Function calling gives schema validation, reliable structure, and a clear contract. Prompt-only JSON breaks more often under edge cases.

**Q: How does LiteLLM help in multi-agent systems?**  
A: Agents can use different models/providers through one interface — e.g., scanner uses OpenAI, messenger uses GPT via LiteLLM.

**Q: Gradio vs Streamlit vs custom React?**  
A: Gradio fastest for ML demos; Streamlit better for dashboards; React for production UX requirements.

**Scenario:** Airline bot calls wrong tool repeatedly. Fix?  
→ Improve tool descriptions, add examples, reduce overlapping tools, log tool_call args.

---

## Module 2 — One-Page Revision

- **LiteLLM:** unified `completion()` across providers
- **Gradio:** `ChatInterface`, streaming, auth
- **Tools:** schema → LLM returns tool_call → execute → feed result back
- **Airline assistant:** canonical tool-calling lab
