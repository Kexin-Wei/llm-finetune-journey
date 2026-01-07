# Week 1: PEFT Basics (QLoRA)

**Goal:** Master Parameter-Efficient Fine-Tuning.

## Key Concepts

- QLoRA = 4-bit quantization + LoRA
- Unsloth for 2x faster training
- Adapter saving and merging

## Key Files

| File | Purpose |
|------|---------|
| `LLM-Engineers-Handbook/llm_engineering/model/finetuning/finetune.py` | Core fine-tuning |
| `LLM-Engineers-Handbook/configs/training.yaml` | Config |

## Code Reference

```python
# finetune.py:29-58
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name=model_name,
    load_in_4bit=True,  # QLoRA
)
model = FastLanguageModel.get_peft_model(
    model,
    r=32,  # LoRA rank
    lora_alpha=32,
    target_modules=["q_proj", "k_proj", "v_proj", "up_proj", "down_proj", "o_proj", "gate_proj"],
)
```

## Milestones

- [ ] Run QLoRA on small model (Phi-4-mini or Llama-3.2-1B)
- [ ] Save adapter and merge into base model
