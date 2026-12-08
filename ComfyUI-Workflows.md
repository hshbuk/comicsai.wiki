**Language:** English | [[עברית|ComfyUI-Workflows-HE]]

# ComfyUI Workflows

All workflows are stored in `workflows/` in **ComfyUI API JSON** format (*Save (API Format)* in the ComfyUI UI).

## Included Workflow Files

| File | Technical Details | Notes & Requirements |
|---|---|---|
| `single_panel_sdxl_api.json` | `CheckpointLoaderSimple` (`sd_xl_base_1.0.safetensors`), `EmptyLatentImage` (`768x768`), `KSampler` (`28` steps, `cfg=6.5`, `euler`) | **Default** (`GenerateRequest.workflow`). No IPAdapter required. |
| `single_panel_sdxl_ipadapter_api.json` | `sd_xl_base_1.0.safetensors` + `IPAdapterUnifiedLoader` (`PLUS (high strength)`) + `IPAdapterAdvanced` (`weight=0.25`, `end_at=0.45`), `512x512`, `20` steps, `cfg=6.0` | Requires IPAdapter custom nodes and a matching CLIP Vision model installed in ComfyUI. Uses `__REFERENCE_IMAGE__`. |
| `h3_single_panel_api.json` | `MiniMaxH3Loader` (`minimax_h3_image.gguf`), `LoadImage` (`__REFERENCE_IMAGE__`), `MiniMaxH3ReferenceSampler` (`832x1216`, `20` steps, `guidance_scale=5.0`) | Optional template; requires MiniMax H3 custom nodes and model installed in ComfyUI. |
| `moss5b_manga_page_api.json` | `MOSSImageUNETLoader` (`moss_image_base_int8_convrot.safetensors`), `MOSSImageCLIPLoader` (`qwen3.5_9b_int8_convrot.safetensors`), `VAELoader` (`flux2-vae.safetensors`), `ModelSamplingSD3` (`shift=5.0`), `SkipLayerGuidanceDiTSimple`, `EmptyFlux2LatentImage` (`__WIDTH__`×`__HEIGHT__`), `KSampler` (`36` steps, `cfg=3.0`) | Optional single-shot full manga page workflow; automatically fed structured `abs_centralized` `yxyx` JSON layouts from `app/manga_layouts.py`. |
| `example_flux_txt2img_api.json` | Minimal skeleton using `CheckpointLoaderSimple` (`YOUR_CHECKPOINT.safetensors`), `768x1024`, `20` steps | Example skeleton only; update the checkpoint name and wire the `model` input on `KSampler` to match your setup. |
| `comic_page_make_api.json` | Uses custom node `Generate Comic` | Kept for reference only; **blocked during panel generation** by `ensure_panel_workflow()` because it generates full pages instead of single panels. |

## Supported Placeholders

`prepare_workflow()` in `app/comfyui_client.py` recursively replaces the following placeholders anywhere in the workflow JSON:

| Placeholder | Replacement |
|---|---|
| `__PROMPT__` | Positive prompt for the panel or asset |
| `__NEGATIVE_PROMPT__` | Negative prompt |
| `__SEED__` | Numeric seed (inserted as an integer when the field equals `"__SEED__"`, or as a string inside text) |
| `__REFERENCE_IMAGE__` | Filename of the reference image uploaded to ComfyUI via `/upload/image` |

## Workflow Validation
Before running generation, click **Validate Workflow** in the UI (or call `GET /api/workflows/{name}/validate`) to verify all `class_type` nodes against ComfyUI `/object_info` and detect any `missing_nodes`.
