# Week 2: Data Engineering & Synthetic Data

**Goal:** Build training data using LLM distillation.

## Key Concepts

- Synthetic data via Teacher models (GPT-4o, Claude)
- Instruction-Response pair formatting
- Dataset pipelines with ZenML

## Key Files

| File | Purpose |
|------|---------|
| `LLM-Engineers-Handbook/pipelines/generate_datasets.py` | Pipeline |
| `LLM-Engineers-Handbook/llm_engineering/application/dataset/generation.py` | Generation logic |

## Code Reference

```python
# generation.py:117-122
llm = ChatOpenAI(
    model=settings.OPENAI_MODEL_ID,
    max_tokens=2000,
    temperature=0.7,
)

# Prompt template (generation.py:173-195)
"""Generate five instruction-answer pairs...
[{"instruction": "...", "answer": "..."}]
"""
```

## Milestones

- [ ] Generate 500 rows using Teacher model
- [ ] Create `dataset.jsonl` in proper format
