# Week 3: SFT & DPO Training

**Goal:** Fine-tune for a specific domain.

## Key Concepts

- SFT (Supervised Fine-Tuning)
- DPO (Direct Preference Optimization)
- Experiment tracking (Comet ML / W&B)

## Key Files

| File | Purpose |
|------|---------|
| `LLM-Engineers-Handbook/llm_engineering/model/finetuning/finetune.py` | SFT & DPO |
| `LLM-Engineers-Handbook/configs/training.yaml` | Hyperparameters |

## Code Reference

```python
# SFT (finetune.py:117-143)
trainer = SFTTrainer(
    model=model,
    train_dataset=dataset["train"],
    packing=True,
    args=TrainingArguments(
        learning_rate=3e-4,
        num_train_epochs=3,
        report_to="comet_ml",
    ),
)

# DPO (finetune.py:168-195)
trainer = DPOTrainer(
    model=model,
    ref_model=None,
    beta=0.5,
)
```

## Milestones

- [ ] Fine-tune mid-sized model (Mistral or Llama-4-8B)
- [ ] Compare base vs fine-tuned on domain questions
