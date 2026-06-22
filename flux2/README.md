# FLUX.2 & FLUX.1 Workflows

ComfyUI workflow JSONs for FLUX.2 (including FLUX.2 Klein variants) and FLUX.1 Dev models.

## Source

All templates downloaded from the [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates/tree/main/templates) repository.

## Files

### FLUX.2 Klein — Text-to-Image
| File | Description |
|------|-------------|
| `flux2_klein_t2i.json` | FLUX.2 Klein text-to-image (9B base) |
| `flux2_t2i.json` | FLUX.2 standard text-to-image |
| `flux2_t2i_9b.json` | FLUX.2 text-to-image (9B variant) |
| `flux2_base.json` | FLUX.2 base workflow |
| `flux2_fp8.json` | FLUX.2 FP8 quantised workflow |

### FLUX.2 Klein — Image Editing
| File | Description |
|------|-------------|
| `flux2_klein_image_edit_9b_distilled.json` | FLUX.2 Klein 9B distilled image edit |
| `flux2_klein_image_edit_9b_base.json` | FLUX.2 Klein 9B base image edit |
| `flux2_klein_image_edit_4b_distilled.json` | FLUX.2 Klein 4B distilled image edit |
| `flux2_klein_image_edit_4b_base.json` | FLUX.2 Klein 4B base image edit |
| `flux2_klein_9b_kv_image_edit.json` | FLUX.2 Klein 9B KV cache image edit |

### FLUX.2 API Workflows
| File | Description |
|------|-------------|
| `api_flux2.json` | FLUX.2 via BFL API |
| `api_flux2_max_sofa_swap.json` | FLUX.2 Max sofa swap demo via API |

### FLUX.1 Dev
| File | Description |
|------|-------------|
| `flux1_dev_t2i.json` | FLUX.1 Dev checkpoint text-to-image |

## Models Required

- **FLUX.2 Klein**: `FLUX.2-klein-9B` or `FLUX.2-klein-4B` (Black Forest Labs)
- **FLUX.2**: `FLUX.2-dev` (Black Forest Labs)
- **FLUX.1 Dev**: `flux1-dev.safetensors` or GGUF equivalent
- Text encoders: `t5xxl_fp16.safetensors`, `clip_l.safetensors`
- VAE: `ae.safetensors`
