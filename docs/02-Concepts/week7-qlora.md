# Module 7 — QLoRA Fine-Tuning

**Notebooks:** `week7/day1.ipynb` → `day5.ipynb` (Colab for GPU training)

---

## 7.1 What is QLoRA?

### Definition
**Q**uantized **Lo**w-**R**ank **A**daptation — fine-tune large models by training only small adapter matrices while base weights stay frozen in 4-bit precision.

### Purpose
Fine-tune 7B+ models on consumer/colab GPUs that couldn't hold full FP16 weights.

### Real-world analogy
Instead of rewiring an entire building, you add a small control panel (LoRA adapters) that changes behavior without touching the main structure.

---

## 7.2 Key Concepts

| Term | Meaning |
|------|---------|
| **LoRA** | Low-rank matrices inserted into attention layers |
| **Quantization (4-bit)** | Compress weight storage (NF4 format) |
| **PEFT** | Parameter-Efficient Fine-Tuning library |
| **bitsandbytes** | Enables 4-bit loading in PyTorch |

### Why LoRA ranks matter

Higher rank = more capacity but more VRAM and overfitting risk. Course uses practical defaults for price prediction.

---

## 7.3 Training Data

Uses Week 6 datasets:
- `items_prompts_lite` — smaller, faster experiments
- `items_prompts_full` — better accuracy

Base model: **Llama 3.2** (open weights on HuggingFace)

---

## 7.4 Training Flow (Colab)

```mermaid
flowchart TB
    A[Load base model 4-bit] --> B[Attach LoRA adapters]
    B --> C[Train on price prompts]
    C --> D[Save adapter weights]
    D --> E[Push to HuggingFace Hub]
    E --> F[Deploy on Modal Week 8]
```

---

## 7.5 Evaluation (Day 5)

Compare in `week7/results.ipynb`:
- GPT fine-tuned (Week 6)
- QLoRA lite
- QLoRA full

**Result pattern:** QLoRA full often competitive with OpenAI FT at fraction of inference cost when self-hosted.

---

## 7.6 Connection to Week 8

`SpecialistAgent` calls Modal-deployed QLoRA model for price estimates (10% ensemble weight).

`pricer_service2.py` loads adapter from HuggingFace cache volume on Modal GPU.

---

## Module 7 — Interview Questions

**Q: QLoRA vs full fine-tuning?**  
A: QLoRA trains ~0.1% of parameters in 4-bit — fits consumer GPU. Full FT updates all weights — needs multi-GPU cluster.

**Q: What gets saved after QLoRA training?**  
A: LoRA adapter weights (small files), not full model. Merge adapters into base for standalone deployment.

**Q: When would you NOT use QLoRA?**  
A: When you need maximum quality regardless of cost, or when task requires changing fundamental model capabilities beyond adapter capacity.

---

## Module 7 — One-Page Revision

- **QLoRA** = 4-bit base + trainable LoRA adapters
- **Train in Colab** on Week 6 prompt data
- **Deploy via Modal** in Week 8 SpecialistAgent
- **Compare** lite vs full vs OpenAI FT in results notebook
