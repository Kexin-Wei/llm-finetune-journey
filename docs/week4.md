# Week 4: Multimodal Fine-Tuning

**Goal:** Teach a model to see and reason.

## Key Concepts

- Vision-Language Model architecture
- Projection layer training (efficient)
- Image-text dataset preparation

## Resource: lmms-finetune

| Models | LLaVA-1.5/1.6, Qwen2-VL, Llama-3.2-Vision, Phi3-V |
|--------|---------------------------------------------------|
| Training | Full, LoRA, QLoRA |
| Components | LLM, Vision Encoder, Projection Layer |

## Strategy

Train only the **Projection Layer** (bridge between vision and LLM) instead of whole model.

## Project Ideas

- UI bug detection from screenshots
- Medical image analysis
- Document/receipt understanding

## Milestones

- [ ] Prepare 50+ curated image-text pairs
- [ ] Fine-tune projection layer
- [ ] Test on unseen images
