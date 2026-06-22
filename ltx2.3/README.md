# LTX Video 2.3 Workflows

ComfyUI workflow JSONs for LTX Video 2.3 — Lightricks' open-source video generation model.

## Sources

- [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates/tree/main/templates) — official ComfyUI template workflows
- [Lightricks/ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo/tree/master/example_workflows/2.3) — official Lightricks example workflows

## Files

### Video Generation (from Comfy-Org templates)
| File | Description |
|------|-------------|
| `ltx2_3_t2v.json` | Text-to-video generation |
| `ltx2_3_i2v.json` | Image-to-video generation |
| `ltx2_3_id_lora.json` | ID/face LoRA video generation |
| `ltx2_3_style_transition.json` | Style transition between clips |

### Video Editing with LoRA (from Comfy-Org templates)
| File | Description |
|------|-------------|
| `ltx2_3_lora_video_outpainting.json` | Outpaint/extend video with LoRA |
| `ltx2_3_lora_restore_archival_footage.json` | Restore archival/degraded footage |
| `ltx2_3_lora_googly_eyes.json` | Add googly eyes effect (demo LoRA) |
| `ltx2_3_remove_subtitles.json` | Remove subtitles from video |
| `ltx2_3_remove_watermark.json` | Remove watermarks from video |
| `ltx2_3_remove_object.json` | Remove objects from video (Obscura LoRA) |

### From Lightricks Official Repo
| File | Description |
|------|-------------|
| `LTX-2.3_ICLoRA_Outpaint_Distilled.json` | IC-LoRA outpainting (two-stage distilled) |

## Models Required

- **LTX Video 2.3**: `ltx-video-2b-v0.9.5.safetensors` or newer 2.3 checkpoint
- **VAE**: bundled with model or `ltxv-vae.safetensors`
- **Text encoder**: `t5xxl_fp16.safetensors`
- **LoRA files** (for LoRA workflows): available from Lightricks HuggingFace

## Custom Nodes Required

- [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo)
