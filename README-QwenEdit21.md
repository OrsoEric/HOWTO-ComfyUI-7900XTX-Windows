# Qwen Edit 2.1

ROCm 10.2


# Workflow

![](/workflow-png/QwenImageTurbo21-img2edit2img.png)

## Default Workflow

469.01s

<details>
<summary>Output</summary>

```
[INFO] got prompt
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\vae\\QwenImage21_VAE_BF16_659M.safetensors']
[INFO] Using split attention in VAE
[INFO] Using split attention in VAE
[INFO] VAE load device: cuda:0, offload device: cpu, dtype: torch.bfloat16
[INFO] Found quantization metadata version 1
[INFO] Using MixedPrecisionOps for text encoder
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\clip\\Qwen3VL_8B_INT8CR_8G7.safetensors']
[INFO] CLIP/text encoder model load device: cuda:0, offload device: cpu, current: cpu, dtype: torch.float16
[INFO] Requested to load WanVAE
[INFO] Model WanVAE prepared for dynamic VRAM loading. 644MB Staged. 0 patches attached. Force pre-loaded 68 weights: 102 KB.
[INFO] Requested to load QwenImage21TEModel_
[INFO] Model QwenImage21TEModel_ prepared for dynamic VRAM loading. 8916MB Staged. 0 patches attached. Force pre-loaded 255 weights: 849 KB.
[INFO] Model QwenImage21TEModel_ prepared for dynamic VRAM loading. 8916MB Staged. 0 patches attached. Force pre-loaded 255 weights: 849 KB.
[INFO] Found quantization metadata version 1
[INFO] Detected mixed precision quantization
[INFO] Using mixed precision operations
[INFO] Native ops: asym_w4a8_int8, w5a8_int8, convrot_w4a4, int8_tensorwise, w6a8_int8, w3a8_int8 , emulated ops: nvfp4, float8_e5m2, mxfp8, float8_e4m3fn
[INFO] model weight dtype torch.bfloat16, manual cast: torch.bfloat16
[INFO] model_type FLUX
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\models\\QwenImage21_INT8CR_7G1.safetensors']
[INFO] Requested to load QwenImage21
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Requested to load KVCacheModel
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Model KVCacheModel prepared for dynamic VRAM loading. 8585MB Staged. 0 patches attached.
100%|████████████████████████████████████████████████████████████████████████████████| 8/8 [04:16<00:00, 32.05s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Model WanVAE prepared for dynamic VRAM loading. 644MB Staged. 0 patches attached. Force pre-loaded 68 weights: 102 KB.
[INFO] Prompt executed in 469.01 seconds
```

</details>



```
[INFO] got prompt
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Requested to load KVCacheModel
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Model KVCacheModel prepared for dynamic VRAM loading. 4086MB Staged. 0 patches attached.
100%|████████████████████████████████████████████████████████████████████████████████| 9/9 [00:26<00:00,  2.94s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Model WanVAE prepared for dynamic VRAM loading. 644MB Staged. 0 patches attached. Force pre-loaded 68 weights: 102 KB.
[INFO] Prompt executed in 33.94 seconds
[INFO] Seeder start (roots=('output',), phase=full)
[INFO] [assets-event] seeder.scan_started phase=full root=output
[INFO] Asset scan [output] directories: ['F:\\2026-11_ComfyUI_windows_portable\\ComfyUI\\output']
[INFO] Fast scan complete: 0.002s total (created=0, skipped=9, total_paths=10)
[INFO] Scan(('output',), full) done 0.006s: created=0 enriched=0 skipped=9
[INFO] [assets-event] seeder.scan_completed cpu_ms=0 created=0 dirs_listed_count=1 elapsed_ms=6 enrich_failed=0 enriched=0 files_statted_count=1 hash_failed=0 missing_marked_count=0 paused_ms=0 permission_denied=0 phase=full recovered_count=0 root=output skipped=9
[INFO] got prompt
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Requested to load KVCacheModel
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Model KVCacheModel prepared for dynamic VRAM loading. 4086MB Staged. 0 patches attached.
100%|████████████████████████████████████████████████████████████████████████████████| 9/9 [00:26<00:00,  2.93s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Model WanVAE prepared for dynamic VRAM loading. 644MB Staged. 0 patches attached. Force pre-loaded 68 weights: 102 KB.
[INFO] Prompt executed in 34.19 seconds
```


```
[INFO] got prompt
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\vae\\QwenImage21_VAE_BF16_659M.safetensors']
[INFO] Using split attention in VAE
[INFO] Using split attention in VAE
[INFO] VAE load device: cuda:0, offload device: cpu, dtype: torch.bfloat16
[INFO] Found quantization metadata version 1
[INFO] Detected mixed precision quantization
[INFO] Using mixed precision operations
[INFO] Native ops: asym_w4a8_int8, w5a8_int8, convrot_w4a4, int8_tensorwise, w6a8_int8, w3a8_int8 , emulated ops: nvfp4, float8_e5m2, mxfp8, float8_e4m3fn
[INFO] model weight dtype torch.bfloat16, manual cast: torch.bfloat16
[INFO] model_type FLUX
[INFO] Model storage policy: fast_disk=True paths=['F:\\ComfyUI-Models\\models\\QwenImage21_INT8CR_7G1.safetensors']
[INFO] Requested to load WanVAE
[INFO] Model WanVAE prepared for dynamic VRAM loading. 644MB Staged. 0 patches attached. Force pre-loaded 68 weights: 102 KB.
[INFO] Model QwenImage21TEModel_ prepared for dynamic VRAM loading. 8916MB Staged. 0 patches attached. Force pre-loaded 255 weights: 849 KB.
[INFO] Model QwenImage21TEModel_ prepared for dynamic VRAM loading. 8916MB Staged. 0 patches attached. Force pre-loaded 255 weights: 849 KB.
[INFO] Requested to load QwenImage21
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Requested to load KVCacheModel
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Model KVCacheModel prepared for dynamic VRAM loading. 6174MB Staged. 0 patches attached.
100%|████████████████████████████████████████████████████████████████████████████████| 4/4 [00:04<00:00,  1.18s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Model WanVAE prepared for dynamic VRAM loading. 644MB Staged. 0 patches attached. Force pre-loaded 68 weights: 102 KB.
[INFO] Prompt executed in 69.69 seconds
[INFO] Seeder start (roots=('output',), phase=full)
[INFO] [assets-event] seeder.scan_started phase=full root=output
[INFO] Asset scan [output] directories: ['F:\\2026-11_ComfyUI_windows_portable\\ComfyUI\\output']
[INFO] Fast scan complete: 0.001s total (created=0, skipped=9, total_paths=10)
[INFO] Scan(('output',), full) done 0.002s: created=0 enriched=0 skipped=9
[INFO] [assets-event] seeder.scan_completed cpu_ms=0 created=0 dirs_listed_count=1 elapsed_ms=2 enrich_failed=0 enriched=0 files_statted_count=1 hash_failed=0 missing_marked_count=0 paused_ms=0 permission_denied=0 phase=full recovered_count=0 root=output skipped=9
[INFO] got prompt
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Requested to load KVCacheModel
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Model KVCacheModel prepared for dynamic VRAM loading. 6174MB Staged. 0 patches attached.
100%|████████████████████████████████████████████████████████████████████████████████| 9/9 [00:30<00:00,  3.36s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Model WanVAE prepared for dynamic VRAM loading. 644MB Staged. 0 patches attached. Force pre-loaded 68 weights: 102 KB.
[INFO] Prompt executed in 42.99 seconds
[INFO] Seeder start (roots=('output',), phase=full)
[INFO] [assets-event] seeder.scan_started phase=full root=output
[INFO] Asset scan [output] directories: ['F:\\2026-11_ComfyUI_windows_portable\\ComfyUI\\output']
[INFO] Fast scan complete: 0.005s total (created=0, skipped=9, total_paths=10)
[INFO] Scan(('output',), full) done 0.010s: created=0 enriched=0 skipped=9
[INFO] [assets-event] seeder.scan_completed cpu_ms=0 created=0 dirs_listed_count=1 elapsed_ms=10 enrich_failed=0 enriched=0 files_statted_count=1 hash_failed=0 missing_marked_count=0 paused_ms=0 permission_denied=0 phase=full recovered_count=0 root=output skipped=9
[INFO] got prompt
[INFO] Model WanVAE prepared for dynamic VRAM loading. 644MB Staged. 0 patches attached. Force pre-loaded 68 weights: 102 KB.
[INFO] Model QwenImage21TEModel_ prepared for dynamic VRAM loading. 8916MB Staged. 0 patches attached. Force pre-loaded 255 weights: 849 KB.
[INFO] Model QwenImage21TEModel_ prepared for dynamic VRAM loading. 8916MB Staged. 0 patches attached. Force pre-loaded 255 weights: 849 KB.
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Requested to load KVCacheModel
[INFO] Model QwenImage21 prepared for dynamic VRAM loading. 6920MB Staged. 0 patches attached. Force pre-loaded 65 weights: 63 KB.
[INFO] Model KVCacheModel prepared for dynamic VRAM loading. 6178MB Staged. 0 patches attached.
100%|████████████████████████████████████████████████████████████████████████████████| 9/9 [00:25<00:00,  2.88s/it]
[INFO] Comfy model compiler graph breaks: 0, rogues: 0
[INFO] Model WanVAE prepared for dynamic VRAM loading. 644MB Staged. 0 patches attached. Force pre-loaded 68 weights: 102 KB.
[INFO] Prompt executed in 83.05 seconds
```


# EOL

<details>
<summary>Output</summary>

```
xxx
```

</details>