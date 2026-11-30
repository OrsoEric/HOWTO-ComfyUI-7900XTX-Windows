# Model

https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy


Care NOT to use base model. Use Heretic CLIP if there are refusal in the instructions, its overly censored.

1MP doesn't work well, it needs 1.5MP to gain clarity.

15 steps is ok, not the 50 of the template.

# Workflow


| Runtime | Model | Clip | VAE | Resolution | Steps | Diffusion Time [s] | NOTES |
|-|-|-|-|-|-|-|-|
| ROCm 10.2 | 5.6B INT8CR | 4B FP8 | FP32 | 1MP | 50 | 127 | way too many steps |
| ROCm 10.2 | 5.6B INT8CR | 4B FP8 | FP32 | 1.5MP | 15 | 71.42s  | |


![](/workflow-png/Flux3K-img2edit2img.png)

![](/images/Flux%203%20Klein/Flux%203%20Klein%20edit.jpg)