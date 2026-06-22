# Flux Kontext Workflows

ComfyUI workflow JSONs for FLUX.1 Kontext — Black Forest Labs' context-aware image editing model.

## Source

All templates downloaded from the [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates/tree/main/templates) repository.

## Files

### Local / Open-Weight Workflows
| File | Description |
|------|-------------|
| `flux_kontext_dev_basic.json` | FLUX.1 Kontext Dev basic image editing (local model) |

### BFL API Workflows
| File | Description |
|------|-------------|
| `api_flux_1_kontext_pro_image.json` | FLUX.1 Kontext Pro via BFL API |
| `api_flux_1_kontext_max_image.json` | FLUX.1 Kontext Max via BFL API |
| `api_flux_1_kontext_multi_image.json` | FLUX.1 Kontext with multiple image inputs via BFL API |

## What is Flux Kontext?

FLUX.1 Kontext is a family of image editing models from Black Forest Labs that can:
- Edit images based on text prompts while preserving context
- Handle multiple image inputs for reference-guided editing
- Perform high-fidelity in-context image manipulation

## Models Required

### Local workflows
- `flux1-kontext-dev.safetensors` (Black Forest Labs / HuggingFace)
- Text encoders: `t5xxl_fp16.safetensors`, `clip_l.safetensors`
- VAE: `ae.safetensors`

### API workflows
- BFL (Black Forest Labs) API key — set in ComfyUI settings
