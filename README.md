# LLM Fine-tuning Journey

A 4-week hands-on plan: from basic PEFT to custom multimodal models.

## Structure

```
├── LLM-Engineers-Handbook/   # Weeks 1-3 (submodule)
├── lmms-finetune/            # Week 4 (submodule)
└── docs/                     # Weekly guides
```

## Setup

```bash
git clone --recursive <your-repo-url>
# or
git submodule update --init --recursive
```

## 4-Week Plan

| Week | Topic | Resource | Guide |
|------|-------|----------|-------|
| 1 | PEFT Basics (QLoRA) | LLM-Engineers-Handbook | [docs/week1.md](docs/week1.md) |
| 2 | Data Engineering | LLM-Engineers-Handbook | [docs/week2.md](docs/week2.md) |
| 3 | SFT & DPO Training | LLM-Engineers-Handbook | [docs/week3.md](docs/week3.md) |
| 4 | Multimodal Fine-tuning | lmms-finetune | [docs/week4.md](docs/week4.md) |

## Tool Stack

| Tool | Purpose |
|------|---------|
| Unsloth | 2x faster training |
| TRL | SFTTrainer, DPOTrainer |
| PEFT | LoRA, QLoRA |
| bitsandbytes | 4-bit quantization |

## Progress

- [ ] Week 1: QLoRA basics
- [ ] Week 2: Synthetic dataset
- [ ] Week 3: Domain model trained
- [ ] Week 4: Multimodal model
