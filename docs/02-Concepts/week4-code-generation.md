# Module 4 — LLM Code Generation & Performance Porting

**Notebooks:** `week4/day3.ipynb` → `day5.ipynb`

---

## 4.1 LLMs for Code Generation

### Definition
Using frontier LLMs to generate, translate, or optimize source code.

### Purpose
- Prototype faster implementations
- Port slow Python to compiled languages
- Generate tests, docs, boilerplate

### Week 4 workflow

```mermaid
flowchart LR
    PY[Python source] --> LLM[Multi-model codegen]
    LLM --> CPP[C++ or Rust]
    CPP --> Compile[clang++ / rustc]
    Compile --> Bench[Benchmark vs Python]
```

---

## 4.2 Multi-Model Comparison (Day 3)

Models compared for C++ port quality:
- GPT-5
- Claude 4.5
- Gemini 2.5 Pro
- Grok 4

### Why compare models?

Code generation quality varies by language, style, and optimization level. No single model wins every task.

### Prompt pattern

```
Here is Python code: ...
Port this to optimized C++. Include main() and compile instructions.
Return only code, no explanation.
```

---

## 4.3 Compilation & Benchmarking

### Day 4–5 flow

1. LLM generates C++/Rust
2. Save to file
3. Compile via `subprocess` (`clang++`, `rustc`)
4. Run both Python and compiled versions
5. Compare execution time

### Why this matters

Python is slow for numeric hot loops. Compiled code can be 10–100× faster — LLM helps bridge the gap without manual porting.

### Pitfalls

- Generated code may not compile — always validate
- LLM may change algorithm semantics — compare outputs, not just speed
- Security: never run untrusted generated code without sandboxing

---

## 4.4 Gradio UI (Day 4)

Wraps the codegen pipeline in a UI:
- Paste Python
- Select target language
- View generated code + compile output side-by-side

---

## Module 4 — Interview Questions

**Q: Can LLMs replace developers for performance optimization?**  
A: They assist with porting and boilerplate; humans must verify correctness, security, and maintainability.

**Q: Risks of running LLM-generated code?**  
A: Logic bugs, security vulnerabilities, non-compilable output. Always review and test.

---

## Module 4 — One-Page Revision

- **Codegen:** Python → C++/Rust via multi-model prompts
- **Always compile and benchmark** — don't trust speed claims in prose
- **Gradio UI** for interactive porting demos
