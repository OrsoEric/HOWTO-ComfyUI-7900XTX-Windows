#

https://github.com/patientx-cfz/comfyui-rocm/releases

https://github.com/patientx-cfz/comfyui-rocm

# Performance

| Model | Step | First [s] | Second [s] |
|-|-|-|-|
| Moss | 25 | 50.34 | 33.80 |
| Moss Turbo | 4 | 9.81 | 5.03 |
| Moss Turbo | 15 | 69.87 | 69.07 |


##

```

[*] Saving installation log to: F:\User\comfyui-rocm-comfyui-rocm-112226\install_log_2026-12-11_18-44-06.txt


===================================================
       comfyui-rocm - Automatic Installer
  [AMD GCN5/Vega * RDNA1 * RDNA2 * RDNA3 * RDNA4]
====================================================

[*] [1/7] Downloading Python 3.12 Embeddable...
[*] [2/7] Downloading Python development files...
[*] [3/7] Extracting Python runtime...
[*] [4/7] Installing development components...
[*] [5/7] Copying headers and libraries...
[*] - Headers copied
[*] - Libraries copied
[*] [6/7] Configuring Python...
[*] [7/7] Installing Pip and build tools...

[*] Detecting GPU...
[*] Detected GPU architecture: gfx1100
[*] Using AMD stable repo for gfx1100
[*] Initializing rocm-sdk...

[*] Installing comfyui-rocm...
[*] Installing extensions...
[*] Installing triton (v3.7.0.post26) ...
[*] Installing sage-attention (v2.2) ...
[*] Installing bitsandbytes if available...
[*] Installing bitsandbytes...
[*] Installing flash-attention (aiter triton backend)...

[*] Verifying installation...

------------------------------------------------------------
  PYTORCH CONFIGURATION
------------------------------------------------------------
  PyTorch Version: 2.15.0+rocm10.2.0
  ROCm Available: True
  HIP Version: 7.17.26434
  Device Count: 1
  Device Name: AMD Radeon RX 7900 XTX
  GPU Architecture: gfx1100
  Status: Ready for use

====================================================
  Installation Complete
  Running comfyui-rocm-updater.bat once is recommended
  Run "comfyui-user.bat" to start comfyui-rocm
====================================================
```

##

# Moss 25 steps

```
[INFO] Initializing rocm-sdk...
[INFO] Detecting GPU architecture...
[INFO] GPU arch: gfx1100
[INFO] Syncing tracked packages from requirements.txt...
[INFO] [comfyui-rocm] unknown starting with: [ disable-partner-nodes cache-lru 20 disable-smart-memory disable-pinned-memory enable-manager enable-manager-legacy-ui disable-triton-backend enable-dynamic-vram ]

[INFO] setup plugin alembic.autogenerate.schemas
[INFO] setup plugin alembic.autogenerate.tables
[INFO] setup plugin alembic.autogenerate.types
[INFO] setup plugin alembic.autogenerate.constraints
[INFO] setup plugin alembic.autogenerate.defaults
[INFO] setup plugin alembic.autogenerate.comments
[INFO] setup plugin alembic.ext.checkconstraint_byname
[WARNING] On windows we are currently forcing single GPU mode in ComfyUI due to a Nvidia related issue, if you want to disable this use: --cuda-device all
[INFO] Adding extra search path checkpoints F:\ComfyUI-Models\models
[INFO] Adding extra search path clip F:\ComfyUI-Models\clip
[INFO] Adding extra search path clip_vision F:\ComfyUI-Models\clip_vision
[INFO] Adding extra search path text_encoders F:\ComfyUI-Models\clip
[INFO] Adding extra search path configs F:\ComfyUI-Models\configs
[INFO] Adding extra search path controlnet F:\ComfyUI-Models\controlnet
[INFO] Adding extra search path diffusion_models F:\ComfyUI-Models\models
[INFO] Adding extra search path embeddings F:\ComfyUI-Models\embeddings
[INFO] Adding extra search path loras F:\ComfyUI-Models\loras
[INFO] Adding extra search path upscale_models F:\ComfyUI-Models\upscale_models
[INFO] Adding extra search path vae F:\ComfyUI-Models\vae
[INFO] Adding extra search path background_removal F:\ComfyUI-Models\background_removal
[INFO] Adding extra search path unet F:\ComfyUI-Models\models
[INFO] Adding extra search path geometry_estimation F:\ComfyUI-Models\clip
[INFO] Adding extra search path vibevoice F:\ComfyUI-Models\vibevoice
[WARNING]

To use the `--enable-manager` feature, the `comfyui-manager` package must be installed first.
command:
        F:\User\comfyui-rocm-comfyui-rocm-112226\python_env\python.exe -m pip install -r F:\User\comfyui-rocm-comfyui-rocm-112226\manager_requirements.txt
or using uv:
        uv pip install -r F:\User\comfyui-rocm-comfyui-rocm-112226\manager_requirements.txt

[START] Security scan
[DONE] Security scan
## ComfyUI-Manager: installing dependencies done.
** ComfyUI startup time: 2026-12-11 18:59:23.421
** Platform: Windows
** Python version: 3.12.9 (tags/v3.12.9:fdb8142, Feb  4 2025, 15:27:58) [MSC v.1942 64 bit (AMD64)]
** Python executable: F:\User\comfyui-rocm-comfyui-rocm-112226\python_env\python.exe
** ComfyUI Path: F:\User\comfyui-rocm-comfyui-rocm-112226
** ComfyUI Base Folder Path: F:\User\comfyui-rocm-comfyui-rocm-112226
** User directory: F:\User\comfyui-rocm-comfyui-rocm-112226\user
** ComfyUI-Manager config path: F:\User\comfyui-rocm-comfyui-rocm-112226\user\__manager\config.ini
** Log path: F:\User\comfyui-rocm-comfyui-rocm-112226\user\comfyui.log
[INFO]
Prestartup times for custom nodes:
[INFO]    1.4 seconds: F:\User\comfyui-rocm-comfyui-rocm-112226\custom_nodes\ComfyUI-Manager
[INFO]
[INFO] Found comfy_kitchen backend cuda: {'available': True, 'disabled': True, 'unavailable_reason': None, 'capabilities': ['adaln', 'apply_rope', 'apply_rope1', 'apply_rope1_', 'apply_rope_', 'apply_rope_split_half', 'apply_rope_split_half1', 'apply_rope_split_half1_', 'apply_rope_split_half_', 'closest_hit_on_mesh', 'closest_point_on_mesh', 'connected_components', 'convrot_w4a4_linear', 'delaunay3d', 'dequantize_convrot_w4a4_weight', 'dequantize_int8_convrot_weight', 'dequantize_int8_convrot_weight_dtype', 'dequantize_int8_simple', 'dequantize_int8_simple_dtype', 'dequantize_nvfp4', 'dequantize_per_tensor_fp8', 'dequantize_w4a8_int8_weight', 'edge_collapse_checks', 'fp16_conv3d', 'fp16_conv3d_out', 'fp16_linear', 'gemv_awq_w4a16', 'group_norm_silu_pad3d', 'group_norm_silu_pad3d_out', 'group_norm_stats3d', 'mesh_bvh', 'min_cut', 'na3d', 'prepare_int4_weight_for_int8_linear', 'quantize_and_rotate_rowwise', 'quantize_convrot_w4a4_weight', 'quantize_int8_convrot_weight', 'quantize_int8_rowwise', 'quantize_int8_tensorwise', 'quantize_mxfp8', 'quantize_nvfp4', 'quantize_per_tensor_fp8', 'quantize_svdquant_w4a4', 'quantize_w4a8_int8_weight', 'rms_adaln', 'rms_rope', 'rms_rope1', 'rms_rope1_', 'rms_rope_', 'rms_rope_split_half', 'rms_rope_split_half1', 'rms_rope_split_half1_', 'rms_rope_split_half_', 'rotate_int8_convrot_weight', 'scaled_mm_svdquant_w4a4', 'sol_attn', 'stochastic_rounding_fp8', 'w4a8_int8_linear', 'w4a8_packed_linear', 'window_attention']}
[INFO] Found comfy_kitchen backend ascend: {'available': False, 'disabled': False, 'unavailable_reason': "torch-npu is not installed: No module named 'torch_npu'", 'capabilities': []}
[INFO] Found comfy_kitchen backend hip: {'available': True, 'disabled': False, 'unavailable_reason': None, 'capabilities': ['adaln', 'apply_rope', 'apply_rope1', 'apply_rope1_', 'apply_rope_', 'apply_rope_split_half', 'apply_rope_split_half1', 'apply_rope_split_half1_', 'apply_rope_split_half_', 'closest_hit_on_mesh', 'closest_point_on_mesh', 'connected_components', 'convrot_w4a4_linear', 'delaunay3d', 'dequantize_convrot_w4a4_weight', 'dequantize_int8_convrot_weight_dtype', 'dequantize_int8_simple_dtype', 'dequantize_per_tensor_fp8', 'dequantize_w4a8_int8_weight', 'edge_collapse_checks', 'fp16_conv3d', 'fp16_conv3d_out', 'fp16_linear', 'gemv_awq_w4a16', 'group_norm_silu_pad3d', 'group_norm_silu_pad3d_out', 'group_norm_stats3d', 'int8_linear', 'int8_linear_modulated', 'int8_linear_rms_modulated', 'int8_linear_tiled_weight', 'mesh_bvh', 'min_cut', 'na3d', 'quantize_and_rotate_rowwise', 'quantize_convrot_w4a4_weight', 'quantize_int8_convrot_weight', 'quantize_int8_rowwise', 'quantize_int8_tensorwise', 'quantize_per_tensor_fp8', 'quantize_svdquant_w4a4', 'quantize_w4a8_int8_weight', 'rms_adaln', 'rms_gated_residual', 'rms_rope', 'rms_rope1', 'rms_rope1_', 'rms_rope_', 'rms_rope_split_half', 'rms_rope_split_half1', 'rms_rope_split_half1_', 'rms_rope_split_half_', 'scaled_mm_svdquant_w4a4', 'sol_attn', 'stochastic_rounding_fp8', 'w4a8_int8_linear', 'window_attention']}
[INFO] Found comfy_kitchen backend triton: {'available': True, 'disabled': True, 'unavailable_reason': None, 'capabilities': ['adaln', 'apply_rope', 'apply_rope1', 'apply_rope1_', 'apply_rope_', 'apply_rope_split_half', 'apply_rope_split_half1', 'apply_rope_split_half1_', 'apply_rope_split_half_', 'dequantize_nvfp4', 'dequantize_per_tensor_fp8', 'int8_linear', 'na3d', 'quantize_and_rotate_rowwise', 'quantize_int8_rowwise', 'quantize_mxfp8', 'quantize_nvfp4', 'quantize_per_tensor_fp8', 'rms_adaln', 'rms_rope', 'rms_rope1', 'rms_rope1_', 'rms_rope_', 'rms_rope_split_half', 'rms_rope_split_half1', 'rms_rope_split_half1_', 'rms_rope_split_half_', 'w4a8_int8_linear']}
[INFO] Found comfy_kitchen backend eager: {'available': True, 'disabled': False, 'unavailable_reason': None, 'capabilities': ['adaln', 'apply_rope', 'apply_rope1', 'apply_rope1_', 'apply_rope_', 'apply_rope_split_half', 'apply_rope_split_half1', 'apply_rope_split_half1_', 'apply_rope_split_half_', 'convrot_w4a4_linear', 'dequantize_convrot_w4a4_weight', 'dequantize_int8_convrot_weight', 'dequantize_int8_convrot_weight_dtype', 'dequantize_int8_embedding', 'dequantize_int8_simple', 'dequantize_int8_simple_dtype', 'dequantize_mxfp8', 'dequantize_nvfp4', 'dequantize_per_tensor_fp8', 'dequantize_w4a8_int8_weight', 'fp16_conv3d', 'fp16_conv3d_out', 'fp16_linear', 'gemv_awq_w4a16', 'group_norm_silu_pad3d', 'group_norm_silu_pad3d_out', 'group_norm_stats3d', 'int8_linear', 'int8_linear_modulated', 'int8_linear_rms_modulated', 'na3d', 'prepare_int4_weight_for_int8_linear', 'quantize_and_rotate_rowwise', 'quantize_convrot_w4a4_weight', 'quantize_int8_convrot_weight', 'quantize_int8_rowwise', 'quantize_int8_tensorwise', 'quantize_mxfp8', 'quantize_nvfp4', 'quantize_per_tensor_fp8', 'quantize_svdquant_w4a4', 'quantize_w4a8_int8_weight', 'rms_adaln', 'rms_gated_residual', 'rms_rope', 'rms_rope1', 'rms_rope1_', 'rms_rope_', 'rms_rope_split_half', 'rms_rope_split_half1', 'rms_rope_split_half1_', 'rms_rope_split_half_', 'rotate_int8_convrot_weight', 'scaled_mm_mxfp8', 'scaled_mm_nvfp4', 'scaled_mm_svdquant_w4a4', 'sol_attn', 'stochastic_rounding_fp8', 'w4a8_int8_linear', 'w4a8_packed_linear', 'window_attention']}
[INFO] Checkpoint files will always be loaded safely.
[INFO] Total VRAM 24560 MB, total RAM 65367 MB
[INFO] pytorch version: 2.15.0+rocm10.2.0
[INFO] Set: torch.backends.cudnn.enabled = False for better AMD performance.
[INFO] AMD arch: gfx1100
[INFO] ROCm version: (7, 17)
[INFO] Set vram state to: NORMAL_VRAM
[INFO] Disabling smart memory management
[INFO] Device: cuda:0 AMD Radeon RX 7900 XTX : native
[INFO] Using async weight offloading with 2 streams
W1211 18:59:27.332000 17372 Lib\site-packages\torch\_inductor\heuristics\template\triton.py:197] ROCm origami GEMM selection is not supported on ROCm 10.0+ (detected 10.2); origami disabled.
[aiter] Windows: CK and HIP ops are not available. Triton ops only.
[INFO] Using pytorch attention
[INFO] aimdo: src-win/cuda-detour.c:38:INFO:aimdo_setup_hooks: installing 6 hooks
[INFO] aimdo: src-win/shmem-detect.c:76:INFO:comfy-aimdo DXCore adapter match: AMD Radeon RX 7900 XTX runtime_luid=00000000:000185a8
[INFO] aimdo: src-win/shmem-detect.c:112:INFO:comfy-aimdo WDDM adapter match: AMD Radeon RX 7900 XTX runtime_luid=00000000:000185a8 dxgi_luid=00000000:000185a8
[INFO] aimdo: src/control.c:284:INFO:comfy-aimdo inited for GPU: AMD Radeon RX 7900 XTX (VRAM: 24560 MB)
[INFO] DynamicVRAM support detected and enabled
[INFO] Python version: 3.12.9 (tags/v3.12.9:fdb8142, Feb  4 2025, 15:27:58) [MSC v.1942 64 bit (AMD64)]
[INFO] ComfyUI version: 0.46.0
[INFO] comfy-aimdo version: 0.6.0
[INFO] comfy-kitchen version: 0.2.42
[INFO] comfyui-frontend-package version: 1.59.11
[INFO] comfyui-workflow-templates version: 0.11.114
[INFO] comfyui-embedded-docs version: 0.5.17
[INFO] comfy-aimdo version: 0.6.0
[INFO] comfy-kitchen version: 0.2.42
[INFO] [Prompt Server] web root: F:\User\comfyui-rocm-comfyui-rocm-112226\python_env\Lib\site-packages\comfyui_frontend_package\static
[INFO] Asset seeder disabled
[INFO] No OpenGL_accelerate module loaded: No module named 'OpenGL_accelerate'
[CFZ MIOpen] Startup: no saved config at F:\User\comfyui-rocm-comfyui-rocm-112226\custom_nodes\CFZ-Caching\miopen_config.json — skipped
[INFO] [comfyui-int8-fast-rocm] detected gfx1100 (RDNA3/RDNA4), which has working WMMA/hipBLASLt INT8 GEMM -- leaving kitchen's native int8_linear untouched. If int8_convrot/int8_tensorwise still fails on this card, set ROCM_INT8_KITCHEN_PATCH=force to try this pack's kernel.
[INFO] ### Loading: ComfyUI-Manager (V3.45)
[INFO] [ComfyUI-Manager] network_mode: public
[INFO] [ComfyUI-Manager] ComfyUI per-queue preview override detected (PR #11261). Manager's preview method feature is disabled. Use ComfyUI's --preview-method CLI option or 'Settings > Execution > Live preview method'.
[INFO] ### ComfyUI Revision: UNKNOWN (The currently installed ComfyUI is not a Git repository)
[INFO]
Import times for custom nodes:
[INFO]    0.0 seconds: F:\User\comfyui-rocm-comfyui-rocm-112226\custom_nodes\CFZ-SwitchMenu
[INFO]    0.0 seconds: F:\User\comfyui-rocm-comfyui-rocm-112226\custom_nodes\websocket_image_save.py
[INFO]    0.0 seconds: F:\User\comfyui-rocm-comfyui-rocm-112226\custom_nodes\comfyui-h3-sla-attention-rocm
[INFO]    0.0 seconds: F:\User\comfyui-rocm-comfyui-rocm-112226\custom_nodes\CFZ-Caching
[INFO]    0.0 seconds: F:\User\comfyui-rocm-comfyui-rocm-112226\custom_nodes\ComfyUI-Manager
[INFO]    0.2 seconds: F:\User\comfyui-rocm-comfyui-rocm-112226\custom_nodes\ComfyUI-INT8-Fast-ROCM
[INFO]    0.3 seconds: F:\User\comfyui-rocm-comfyui-rocm-112226\custom_nodes\ComfyUI-HFRemoteVae
[INFO]
[INFO] [ComfyUI-Manager] default cache updated: https://raw.githubusercontent.com/ltdrdata/ComfyUI-Manager/main/model-list.json
[INFO] [ComfyUI-Manager] default cache updated: https://raw.githubusercontent.com/ltdrdata/ComfyUI-Manager/main/github-stats.json
[INFO] Using LRU cache
[INFO] ComfyUI is developed by Comfy Org. We also offer commercial products to deploy ComfyUI as scalable cloud endpoints. Visit platform.comfy.org/ascii for more information.
[INFO] Starting server

[INFO] To see the GUI go to: http://127.0.0.1:8188
[INFO] [ComfyUI-Manager] default cache updated: https://raw.githubusercontent.com/ltdrdata/ComfyUI-Manager/main/extension-node-map.json
[INFO] [ComfyUI-Manager] default cache updated: https://raw.githubusercontent.com/ltdrdata/ComfyUI-Manager/main/custom-node-list.json
[CFZ Load] No cache files found
[CFZ Load] No cache files found
[CFZ Load] No cache files found
[CFZ Load] No cache files found
[WARNING] [DEPRECATION WARNING] Detected import of deprecated legacy API: /scripts/ui.js. This is likely caused by a custom node extension using outdated APIs. Please update your extensions or contact the extension author for an updated version.
[WARNING] [DEPRECATION WARNING] Detected import of deprecated legacy API: /extensions/core/groupNode.js. This is likely caused by a custom node extension using outdated APIs. Please update your extensions or contact the extension author for an updated version.
[WARNING] [DEPRECATION WARNING] Detected import of deprecated legacy API: /scripts/ui/components/buttonGroup.js. This is likely caused by a custom node extension using outdated APIs. Please update your extensions or contact the extension author for an updated version.
[WARNING] [DEPRECATION WARNING] Detected import of deprecated legacy API: /scripts/ui/components/button.js. This is likely caused by a custom node extension using outdated APIs. Please update your extensions or contact the extension author for an updated version.
[INFO] got prompt
[ERROR] Failed to validate prompt for output 18:13:
[ERROR] * CLIPLoader 18:2:
[ERROR]   - Value not in list: clip_name: 'Qwen35_9B_w4a8_7G2.safetensors' not in ['MinimaxMusic3_clip_BF16_15G5.safetensors', 'MinimaxMusic3_clip_INT8CR.safetensors', 'Moge2_fov_Pixal3D_FP16_646M.safetensors', 'Qwen35_9B_INT8CR_9G5.safetensors', 'Qwen35_9B_QwenImage21INT8CR_8G82.safetensors', 'Qwen35_9B_W4A8_7G2.safetensors', 'Qwen3VL-Heretic-4B-FP8.safetensors', 'Qwen3VL_4B_FP8_5G1.safetensors', 'Qwen3VL_4B_INT8CR.safetensors', 'Qwen3VL_8B_INT8CR_8G7.safetensors', 'flux-clip_l-240M.safetensors', 'flux-text-encoder-t5xxl-fp16-9G5.safetensors', 'mistral_3_small_flux2_fp8.safetensors', 'qwen3VL_8b_FP8_ideogram_10G4.safetensors', 'qwen3_4b_7G8.safetensors', 'qwen_0B6_ace15_FP8.safetensors', 'qwen_1B7_ace15_FP8.safetensors', 'qwen_2.5_vl_7b_fp8_scaled.safetensors', 'qwen_3_4b_int8_convrot-4G20.safetensors', 'qwen_4B_ace15_FP8.safetensors']
[ERROR] Output will be ignored
[ERROR] Failed to validate prompt for output 26:
[ERROR] Output will be ignored
[WARNING] invalid prompt: {'type': 'prompt_outputs_failed_validation', 'message': 'Prompt outputs failed validation', 'details': '', 'extra_info': {}}
[INFO] got prompt
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\vae\\Flux2s_vae_FP32_243M.safetensors']
[INFO] Using split attention in VAE
[INFO] Using split attention in VAE
[INFO] VAE load device: cuda:0, offload device: cpu, dtype: torch.float16
[INFO] Found quantization metadata version 1
[INFO] Using MixedPrecisionOps for text encoder
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\clip\\Qwen35_9B_INT8CR_9G5.safetensors']
[INFO] CLIP/text encoder model load device: cuda:0, offload device: cpu, current: cpu, dtype: torch.float16
[INFO] Requested to load MOSSImageTEModel_
[INFO] Model MOSSImageTEModel_ prepared for dynamic VRAM loading. 9295MB Staged. 0 patches attached. Force pre-loaded 222 weights: 822 KB.
[INFO] Found quantization metadata version 1
[INFO] Detected mixed precision quantization
[INFO] Using mixed precision operations
[INFO] Native ops: asym_w4a8_int8, int8_tensorwise, w6a8_int8, convrot_w4a4 , emulated ops: nvfp4, mxfp8, float8_e4m3fn, float8_e5m2
[INFO] model weight dtype torch.bfloat16, manual cast: torch.bfloat16
[INFO] model_type FLOW
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\models\\Moss_INT8CR_5G0.safetensors']
[INFO] Model MOSSImageTEModel_ prepared for dynamic VRAM loading. 9295MB Staged. 0 patches attached. Force pre-loaded 222 weights: 822 KB.
Generating tokens:   7%|████▎                                                       | 297/4096 [00:06<01:20, 47.39it/s]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Model MOSSImageTEModel_ prepared for dynamic VRAM loading. 9295MB Staged. 0 patches attached. Force pre-loaded 222 weights: 822 KB.
[INFO] Requested to load MOSSImage
[INFO] Model MOSSImage prepared for dynamic VRAM loading. 5162MB Staged. 0 patches attached. Force pre-loaded 177 weights: 559 KB.
100%|██████████████████████████████████████████████████████████████████████████████████| 25/25 [00:34<00:00,  1.39s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Requested to load AutoencoderKL
[INFO] Model AutoencoderKL prepared for dynamic VRAM loading. 118MB Staged. 0 patches attached. Force pre-loaded 110 weights: 161 KB.
[INFO] Prompt executed in 50.34 seconds
[INFO] got prompt
[INFO] Requested to load MOSSImage
[INFO] Model MOSSImage prepared for dynamic VRAM loading. 5162MB Staged. 0 patches attached. Force pre-loaded 177 weights: 559 KB.
100%|██████████████████████████████████████████████████████████████████████████████████| 25/25 [00:33<00:00,  1.33s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Requested to load AutoencoderKL
[INFO] Model AutoencoderKL prepared for dynamic VRAM loading. 118MB Staged. 0 patches attached. Force pre-loaded 110 weights: 161 KB.
[INFO] Prompt executed in 33.80 seconds
```


# Moss Turbo

```
[INFO] got prompt
[INFO] model weight dtype torch.bfloat16, manual cast: None
[INFO] model_type FLOW
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\models\\Moss_BF16_9G9.safetensors']
[INFO] Requested to load MOSSImageTEModel_
[INFO] Model MOSSImageTEModel_ prepared for dynamic VRAM loading. 9295MB Staged. 0 patches attached. Force pre-loaded 222 weights: 822 KB.
[INFO] Model MOSSImageTEModel_ prepared for dynamic VRAM loading. 9295MB Staged. 0 patches attached. Force pre-loaded 222 weights: 822 KB.
[INFO] Requested to load MOSSImage
[INFO] Model MOSSImage prepared for dynamic VRAM loading. 9693MB Staged. 168 patches attached. Force pre-loaded 177 weights: 559 KB.
100%|████████████████████████████████████████████████████████████████████████████████████| 4/4 [00:03<00:00,  1.33it/s]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Requested to load AutoencoderKL
[INFO] Model AutoencoderKL prepared for dynamic VRAM loading. 118MB Staged. 0 patches attached. Force pre-loaded 110 weights: 161 KB.
[INFO] Prompt executed in 9.81 seconds
[INFO] got prompt
[INFO] Requested to load MOSSImage
[INFO] Model MOSSImage prepared for dynamic VRAM loading. 9693MB Staged. 168 patches attached. Force pre-loaded 177 weights: 559 KB.
100%|████████████████████████████████████████████████████████████████████████████████████| 4/4 [00:02<00:00,  1.36it/s]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Requested to load AutoencoderKL
[INFO] Model AutoencoderKL prepared for dynamic VRAM loading. 118MB Staged. 0 patches attached. Force pre-loaded 110 weights: 161 KB.
[INFO] Prompt executed in 5.03 seconds
```

# Flux 3 Klein

```
[INFO] got prompt
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\vae\\Flux2_vae_FP32_320M.safetensors']
[INFO] Using split attention in VAE
[INFO] Using split attention in VAE
[INFO] VAE load device: cuda:0, offload device: cpu, dtype: torch.float16
[INFO] Found quantization metadata version 1
[INFO] Using MixedPrecisionOps for text encoder
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\clip\\Qwen3VL-Heretic-4B-FP8.safetensors']
[INFO] CLIP/text encoder model load device: cuda:0, offload device: cpu, current: cpu, dtype: torch.float16
[INFO] Requested to load Flux3TEModel_
[INFO] Model Flux3TEModel_ prepared for dynamic VRAM loading. 4607MB Staged. 0 patches attached. Force pre-loaded 249 weights: 627 KB.
[INFO] Model Flux3TEModel_ prepared for dynamic VRAM loading. 4607MB Staged. 0 patches attached. Force pre-loaded 249 weights: 627 KB.
[INFO] Requested to load AutoencoderKL
[INFO] Model AutoencoderKL prepared for dynamic VRAM loading. 160MB Staged. 0 patches attached. Force pre-loaded 110 weights: 187 KB.
[INFO] Found quantization metadata version 1
[INFO] Detected mixed precision quantization
[INFO] Using mixed precision operations
[INFO] Native ops: asym_w4a8_int8, int8_tensorwise, w6a8_int8, convrot_w4a4 , emulated ops: nvfp4, mxfp8, float8_e4m3fn, float8_e5m2
[INFO] model weight dtype torch.bfloat16, manual cast: torch.bfloat16
[INFO] model_type FLUX
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\models\\Flux3K-INT8CR-5G69.safetensors']
[INFO] Requested to load Flux3
[INFO] Model Flux3 prepared for dynamic VRAM loading. 5557MB Staged. 0 patches attached. Force pre-loaded 86 weights: 60 KB.
100%|██████████████████████████████████████████████████████████████████████████████████| 15/15 [00:56<00:00,  3.76s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Requested to load AutoencoderKL
[INFO] Model AutoencoderKL prepared for dynamic VRAM loading. 160MB Staged. 0 patches attached. Force pre-loaded 110 weights: 187 KB.
[INFO] Prompt executed in 69.87 seconds
[INFO] got prompt
[INFO] Requested to load Flux3
[INFO] Model Flux3 prepared for dynamic VRAM loading. 5557MB Staged. 0 patches attached. Force pre-loaded 86 weights: 60 KB.
100%|██████████████████████████████████████████████████████████████████████████████████| 15/15 [00:59<00:00,  3.96s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Requested to load AutoencoderKL
[INFO] Model AutoencoderKL prepared for dynamic VRAM loading. 160MB Staged. 0 patches attached. Force pre-loaded 110 weights: 187 KB.
[INFO] Prompt executed in 69.09 seconds
```


# E O L

```

```