# Moss Image

It's a slightly unstable model.

It needs a long prompt to work well, short prompts result in bad generation.

It uses Qwen 3.5 so CLIP is strong

Best result I got with the turbo LORA 4 step. COmfyUI template is really bad, it barely works


# Models

## Diffusion Model

- [Moss_INT8CR_5G0.safetensor](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_int8_convrot.safetensors)
- [moss_image_sft_bf16.safetensors](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_bf16.safetensors)

## LORA

- [Moss_lvladikov_4step_580M.safetensor](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA/resolve/main/moss_sft_4step_rank_64_lora_comfyui.safetensors)

## CLIP (CLIP + PROMT ENCHANCER)

- [Qwen35_9B_W4A8_7G2.safetensors](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_w4a8_gptq.safetensors)
- [Qwen35_9B_INT8CR_9G5.safetensors](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors)

## VAE

- [Flux2_small_vae_FP32_250M.safetensors](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae_small.safetensors)
- [Flux2_vae_FP32_336M.safetensors](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae_small.safetensors)

# Execution Time

| MODEL | CLIP | VAE | LoRa | Prompt Enchancer First [s] / Repeat [s]| No Prompt Enchancer First [s] / Repeat [s] | NOTE |
|-|-|-|-|-|-|-|
| INT8 CONVROT SAFETENSOR | W4A8 SAFETENSOR | FP32 SAFETENSOR | - | - / 44.34 | - / 35.77 | ComfyUI Template is unstable like Ideogram |
| INT8 CONVROT SAFETENSOR | W4A8 SAFETENSOR | FP32 SAFETENSOR | 4STEP | - / 10.74 | 11.64 / 3.49 | |
| INT8 CONVROT SAFETENSOR | INT8 CONVROT SAFETENSOR | FP32 SAFETENSOR | 4STEP | 14.08 / 9.98 | - | changed CLIP quant, little effect |
| BF16 SAFETENSOR | INT8 CONVROT SAFETENSOR | FP32 SAFETENSOR | 4STEP | - / 20.21 | - / 9.86 | improves finer details and hand details |

no difference between VAE and VAE small?

# ComfyUI Template

Pretty bad. It's unstable with sampler and scheduler. It's around same speed as Krea 2.

![](/workflow-png/Moss-txt2img-int8cr-bad.png)

Short prompts cause many artefacts, most obvious is split image on wide aspect ratio, and generally unble to follow the short ptompt and a tendency to ignore style and default to anime

![](/images/Moss%20Image/ComfyUI_temp_nfdqa_00004_.png)

# [Turbo Lora ](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA) 

This works very well. Better sampler and scheduler and more stable. Very fast, diffuses in 3.5s on repeat without prompt enchancer on 7900XTX.

![](/workflow-png/Moss-Turbo-TXT2IMG.png)

Key to make this model work is to make long prompts.

It has very good prompt adherence thanks to Qwen 3.5 as clip, generation is fairly varied vcarying seed, with varying degree of quality

![](/images/Moss%20Image/Moss.jpg)

![](/images/Moss%20Image/Moss_Turbo.png)

# BF16 CLIP

makes more accurate finer details

![](/images/Moss%20Image/Moss%20BF16.jpg)


# Performance ROCm 10.2

| Model | Steps | Time |
|-|-|-|
| INT8 CR | 8 | 6.8 |
| INT8 CR | 6 | 5.32 |
| INT8 CR | 4 | 4.98 |
| BF16 | 8 | 9.09 |
| BF16 | 6 | 7.76 |
| BF16 | 4 | 5.84 |

# LORA STEP

Modified the workflow to have a standard scheduler. It was cosine anyway so simple it's good.

You can decrease Turbo LORA strength and increase STEP to cook the image better at same seed.

CFG also works.

Added negative prompts

Changing the LORA will slightly change the image, increase step will change image little sinche it's the tail end of the denoise value of the scheduler

## INT8 CR

### LORA = 1.0 Steps = 4 Time = 4.98s

![](images/Moss%20Image/Moss%20LORA%2010%20S4.jpg)

### LORA = 1.0 Steps = 6 Time = 5.32s

![](images/Moss%20Image/Moss%20LORA%2010%20S6.jpg)

### LORA = 0.75 Steps = 6

![](images/Moss%20Image/Moss%20LORA%20075%20S6.jpg)

### LORA = 0.75 Steps = 8 Time = 6.80s

![](images/Moss%20Image/Moss%20LORA%20075%20S8.jpg)

## BF16

The higher quant model looks just better, the penality has shrunk a lot with ROCm 10.2

### LORA = 1.0 Steps = 4 Time = 5.84s

![](/images/Moss%20Image/Moss%20BF16%20LORA%2010%20S4.jpg)

### LORA = 0.9 Steps = 6 Time = 7.76s

![](/images/Moss%20Image/Moss%20BF16%20LORA%2009%20S6.jpg)

### LORA = 0.7 Steps = 8 Time = 9.09s

![](/images/Moss%20Image/Moss%20BF16%20LORA%2007%20S8.jpg)


# TODO

