# Module 1 — LLM APIs, Web Scraping & Ollama

**Notebooks:** `week1/day1.ipynb` → `day5.ipynb`, `week1 EXERCISE.ipynb`  
**Key files:** `week1/scraper.py`, `week1/solution.py`

---

## 1.1 Chat Completions API

### Definition
The primary interface for talking to frontier LLMs. You send a list of **messages** (roles: `system`, `user`, `assistant`) and receive a completion.

### Purpose
- Abstracts model inference behind a simple HTTP API
- Supports system prompts, multi-turn conversation, streaming, JSON mode

### Real-world analogy
Like ordering at a restaurant: the **system prompt** is the house rules, **user messages** are your orders, **assistant messages** are what the kitchen sends back.

### Syntax (OpenAI Python SDK)

```python
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv(override=True)
client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4.1-nano",
    messages=[
        {"role": "system", "content": "You summarize websites concisely."},
        {"role": "user", "content": f"Summarize this:\n{website_text}"},
    ],
)
answer = response.choices[0].message.content
```

### Example from Lab (Day 1 — Website Summarizer)

Day 1 builds a pipeline:

1. `fetch_website_contents(url)` — scrape text
2. Send scraped text to OpenAI with a system prompt
3. Display markdown summary

**Why system prompts matter:** They constrain behavior without repeating instructions every turn. A good system prompt defines role, tone, and output format.

### Best Practices

| Do | Don't |
|----|-------|
| Put stable instructions in `system` | Put everything in `user` |
| Truncate long inputs (see scraper 2K limit) | Send entire websites unbounded |
| Use `load_dotenv(override=True)` | Hardcode API keys |
| Pick cost-appropriate models (`gpt-4.1-nano`) | Default to most expensive model |

### Common Pitfalls

- **Missing API key** → `AuthenticationError`. Fix: check `.env` and re-run `load_dotenv`.
- **Context overflow** → truncate or chunk input before sending.
- **Rate limits** → add retries or backoff (not covered in Week 1 but important in production).

### Performance Considerations

- Input tokens cost money and add latency — trim scraped content aggressively.
- Streaming (`stream=True`) improves perceived speed for long outputs.

---

## 1.2 Web Scraping for LLM Context

### Definition
Fetching and parsing HTML to extract text that becomes LLM input.

### Purpose
LLMs don't browse the web natively (unless given tools). Scraping gives them fresh, domain-specific content.

### Code from `week1/scraper.py`

```python
def fetch_website_contents(url):
    response = requests.get(url, headers=headers)
    soup = BeautifulSoup(response.content, "html.parser")
    title = soup.title.string if soup.title else "No title found"
    if soup.body:
        for irrelevant in soup.body(["script", "style", "img", "input"]):
            irrelevant.decompose()
        text = soup.body.get_text(separator="\n", strip=True)
    else:
        text = ""
    return (title + "\n\n" + text)[:2_000]
```

### Why 2,000 characters?

- Controls token cost
- Forces the model to summarize, not regurgitate
- Prevents context window overflow on early labs

### Real-world use case

Internal tools that summarize competitor pages, job postings, or documentation — same pattern as Day 1.

### Common Mistakes

- No `User-Agent` header → many sites block requests
- Including `<script>` content → garbage in LLM input
- Scraping twice (links + content) — noted in code as intentional simplicity; optimize with a class in production

---

## 1.3 Ollama — Local LLM Inference

### Definition
Ollama runs open-weight models locally via a simple CLI and HTTP API.

### Purpose
- **Free** inference (no API costs)
- **Private** — data never leaves your machine
- **Offline** development

### Syntax

```bash
ollama pull llama3.2
ollama run llama3.2
```

```python
import ollama

response = ollama.chat(
    model="llama3.2",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response["message"]["content"])
```

### When to use Ollama vs OpenAI

| Ollama | OpenAI |
|--------|--------|
| Prototyping, privacy | Production quality |
| Zero API cost | Best reasoning / instruction following |
| Smaller models | Structured outputs, fine-tuning |

### Debugging Tips

- `ollama list` — verify model is pulled
- If slow: use smaller model (`llama3.2` not 70B)
- Connection refused → Ollama daemon not running

---

## 1.4 Tokenization (`tiktoken`)

### Definition
Converting text to **tokens** — the units LLMs actually process.

### Purpose
- Estimate cost before API calls
- Understand context limits
- Debug "why did my prompt get cut off?"

### Key insight from Day 4

LLMs have **no memory**. What feels like memory is the **conversation history** resent on every call. More history = more tokens = higher cost.

```python
import tiktoken

encoding = tiktoken.encoding_for_model("gpt-4o")
tokens = encoding.encode("Hello, world!")
print(len(tokens))  # token count
```

### Interview angle

> "How does chat memory work?"  
> The API is stateless. The client resends prior messages each request. There's an illusion of memory, not actual persistence.

---

## 1.5 Business Brochure Generator (Day 5)

### Problem
Given a company website URL, produce a polished marketing brochure.

### Solution approach

```mermaid
flowchart LR
    URL[Website URL] --> Links[fetch_website_links]
    Links --> LLM1[GPT picks relevant pages]
    LLM1 --> Scrape[Scrape each page]
    Scrape --> LLM2[GPT writes brochure]
    LLM2 --> Stream[Stream to user]
```

1. Fetch all links from homepage
2. LLM selects most relevant links (structured JSON)
3. Scrape selected pages
4. LLM generates brochure with tone control
5. Stream output for better UX

### Why this works

Decomposes a hard task (summarize entire site) into **link selection → targeted scraping → synthesis**. This pattern appears again in RAG (retrieve then generate).

### Improvements for production

- Cache scraped pages
- Parallel scraping with `asyncio`
- Add retry logic for failed fetches
- Validate URLs before scraping

---

## Module 1 — Interview Questions

**Q: What is the difference between system, user, and assistant messages?**  
A: System sets persistent behavior/rules. User is the human input. Assistant is model output. Only system + user are sent on the first turn; subsequent turns include assistant history.

**Q: Why truncate scraped content?**  
A: Token limits, cost control, and forcing summarization rather than verbatim copy.

**Q: When would you choose local Ollama over a cloud API?**  
A: Privacy-sensitive data, offline dev, cost constraints, or when quality requirements are met by smaller models.

**Follow-up:** How would you add caching to the brochure generator?

**Scenario:** A user's website summary returns garbage. What do you check?  
→ User-Agent, HTML parsing, script tags in body, encoding, truncation boundary.

---

## Module 1 — One-Page Revision

- **API pattern:** `OpenAI()` → `chat.completions.create(model, messages)` → `choices[0].message.content`
- **Scraper:** BeautifulSoup, strip scripts/styles, truncate to 2K
- **Ollama:** local, free, `llama3.2`
- **Tokens:** tiktoken for counting; no real memory — history resent each call
- **Day 5 capstone:** link pick → scrape → synthesize → stream
