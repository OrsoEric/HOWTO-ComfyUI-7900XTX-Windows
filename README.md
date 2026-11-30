# ComfyUI

The scope of this repository is to document how to run Comfy UI with ROCm acceleration with a AMD 7900XTX under Windows.

## Value Proposition

Nvidia and CUDA works better. But Nvidia makes you pay a significant premium for VRAM, and VRAM is critical to machine learning.

When choosing how to upgrade in 2025-01 my choices were
- AMD 7900XTX 24GB: 940€
- Nvidia 3090 24GB 4 years old used: 750€
- Nvidia 4090 24GB: 2500 €
- Nvidia 5090 32GB: 3500 €

In my region the 7900XTX still goes for 850€ to 950€ at the time of update 2025-12-09, and in my opinion this is amazing value to accelerate ComfyUI generation and local LLMs.

16GB cards are more affordable, but those 8GB extra go a long way in inference.

## Hardware 

- AMD RX 7900 XTX 24GB <--- The GOAT
- Intel 13700F
- DDR5 4x16GB 64GB 6400 CL32

[ComfyUI has a portable release ROCm 7.1](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.10.0).

[Building it pip works better for me, as I can build with ROCm 7.2](/install-comfyui-adrenaline26_1_1-rocm7_2-p3_12.bat.bat). Read the script and what it does.


## ROCm under Windows is bad

The achille's heel of AMD card, is the stack. It's bad. As of  ROCm has windows binaries for pytorch that works to an extent with decent performance with ComfyUI.

AMD ROCm is Linux first, and barely even works under windows.

ROCm barely even works, if you have access to Vulkan accelerated runtimes they work a lot better, it'll be often faster than the ROCm runtimes because the Adrenaline team knows what they are doing and are windows first.

The first Windows binaries were released in 2026-01-25, before that, windows required WSL to do Linux emulation of the drivers with passthrough and catastrophic penalties

[First windows binaries in Driver 26.1.1](https://www.amd.com/en/resources/support-articles/release-notes/RN-RAD-WIN-26-1-1.html) Make sure you install Pytorch option in the AI tab of adrenaline.

To underscore how incompetent and unfit for duty ROCm is, my new Intel laptop with 358H and B390 with LPCAMM2 100GB/s can pull 1/3 of the speed of my 7900XTX ROCm, despite having 1/9 of compute and bandwidth. It's an humiliating difference, especially considering Intel is much newer to the whole AI stack, and it has much more competent binaries and painless installation.

Multiple times I regret not spending 4X the price to get a Nvidia card that would just work painlessly.

You CAN get models to accelerate. Some things will work out of the box, if they are older, and the binaries happens to accelerate them vaguely well. It's just you need to be prepared for the Linux experience of having to be a degree of developer to get it to work. it is Linux first, and this include the typical Linux thing of having a deep understanding of the underlying substrate to get it to work.

## ROCm FLAGS

ROCm does not and cannot handle memory properly, you need to test and add mitigations to get it to run twice in a row [2026-07-26 testing](/logs/2026-07-26b-dynamic-memory-flag.md)

ROCm is useless at Conv3D, which makes a big difference on the VAE Decode stages. An operation that is nearly instant under CUDA, will take time and crash the driver for OOM without proper flags

```--windows-standalone-build``` core flag to make ROCm work

```--disable-api-nodes``` remove the useless node that need cloud APIs to work

```--enable-dynamic-vram``` weird interaction with ROCm, on big models cause timeouts

```--enable-manager``` core flag to enable the manager. can omit it to load somewhat faster

```--use-pytorch-cross-attention``` ??? I think it's not needed as it's already inside

```--disable-smart-memory``` Important, ComfyUI crashes on repeated executions without it

# INSTALLATION

## INSTALLATION PORTABLE (what I use now)

At some point AMD took ComfyUI somewhat more seriously, and contributes to make a portable version.

This is fairly easy to run, download the zip, expand it, and run the scripts and it will start and diffuse.

You still need to do some work to install the manager, and add extensions to the scripts since the defaults will make the driver crash if you vaguely push it. ROCm is still brittle and incompetently made it needs care to run without crashing the driver or run multiple times.

[INSTRUCTIONS PORTABLE](/README-PORTABLE.md)

## INSTALLATION WSL (DEPRECATED)

Before 2026, AMD didn't even have pytorch binaries for windows.

It was barely possible to run ComfyUI using WSL Linux emulation, it took months of effort to configure it.

Zluda had a fork to do a translation layer that lost half performance on top of ROCm and AMD performance losses.

It was incredibly brittle, with extreme limitations. I advise against using it.

## INSTALLATION PIP (DEPRECATED)

In 2026-01-25 released the first binaries for pytorch. They are bad, lots of primitives still crash the drivers and are incredibly slow, lots of optimization and libraries aren't there, and never will be. But it's possible to build a pytorch environment that gets something running at some performance

This installation requires:
- setting up a UV Python
- installing the PIP ROCm packages
- the ComfyUI dependencies

[INSTRUCTIONS UV PIP](/README-PIP.md)

# ComfyUI Improvements

## External Model Folder 

It is convenient to move the models outside the ComfyUI folder, so that when I rebuild, the models are all there. This also allows multiple local env to all access models without duplication.

It is convenient to remap checkpoints, diffusion_models and unet to a single folder, and clip, text_encoders to clip, so you don't need to find what folders the node needs. 

```extra_model_paths.yaml```

```yaml
comfyui:
    # Go up to the parent folder, and look for the model folder there
    base_path: ..\..\ComfyUI-Models
    # Model Folder
    checkpoints: models\
    clip: clip\
    clip_vision: clip_vision\
    text_encoders: clip\
    configs: configs\
    controlnet: controlnet\
    diffusion_models: models\
    embeddings: embeddings\
    loras: loras\
    upscale_models: upscale_models\
    vae: vae\
    background_removal: background_removal\
    unet: models\
    # custom vibevoice node dumps here
    vibevoice: vibevoice\
```

## ComfyUI manager

Have two scripts, one to launch ComfyUI without manager, one with.

The manager lets you install missing nodes and look for nodes conveniently

Follow the instruction in the appropriate readme to make the two scripts that will launch ComfyUI with the performance flags and manager

# Diffusion Components

Diffusion have two dimensions, first the model, then the type of workflow

## VAE

Think of VAE as image compression, it's an auto encoder.

The VAE encode will translate a RGB(A) image into a latent image.

The VAE decode will reverse translate a latent image into RGB(A).

VAE can be fine tuned to have different color palette, or resolve the latents with more or less sharpness and so on.

The diffusion model works on the latent image, some models may have separated diffusion and refiner stages.

## CLIP

Model that takes care of translating text into latent coordinates

## txt2img

This is the simplest workflow.

It works by having a CLIP translate a text into a latent coordinates.

After that, a ksampler will load the diffusion model, take an empty latent image, and diffuse using the coordinates as guidance 

The resulting latent image is reverse translated into RGB by the VAE decode stage

## img2txt

CLIP models can reverse translate image into a description of the image

Newer models just use LLMs like Qwen 3 VL


## img2img

It is possible to feed input images to diffusion and have them be modified, images can be fed at several points in the pipeline

### img2img - Input Latent

You feed an input image through a VAE Encode

The model starts from the existing latent image, and will diffuse through a new image. Denoise controls how much of the original image is preserved.

### img2img - Input Clip

Stronger models use LLM that support input images in the toikenizer stage.

You feed the image to the CLIP

### img2img - Control net

Some models support control nets, that allow to guide the diffusion according to a control net

- control net depth: feed a depth map of the image 
- control net pose: feed poses, the model will try to diffuse characters complying with the pose

---

# Diffusion Parameters

## [Scheduler - Sigmas](/README-Sigmas.md)

It's a vector of integer length STEP+1 with the denoise at each step. Usually a cosine shape starting at 1 (full noise), decaying slowly then quickly to non zero value (little noise added)

# WORKFLOWS


## Test VAE Decode

VAE Decode stage is hideously bugged under ROCm Windows on the 7900XTX. This is a convenient workflow to test it and debug which flags can let you run it at all.

![](/workflow-png/ZTEST-VAE-DECODE.png)

## Background Removal

It's a small model native to ComfyUI now, doesn't need third party packages

![](/workflow-png/Remove-Background-IMG2IMG.png)

## Tiling and Untiling

It's a workflow to upscale and split an image in four tiles and remerge the tiles. It's meant to allow diffusion models to do diffusion upscale.

![](/workflow-png/img2img-tile-untile.png)


## Zimage

![](/images/Zimage/2026-08-30b%20Zimage.jpg)

| MODEL | SIZE |
|-|-|
| [qwen_3_4b.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/text_encoders/qwen_3_4b.safetensors) | |
| [Zimage Q4 GGUF](https://huggingface.co/jayn7/Z-Image-Turbo-GGUF/resolve/main/z_image_turbo-Q4_K_M.gguf) | |
| [ae.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/vae/ae.safetensors) | |


| MODEL | CLIP | VAE | First Load [s] | Second Repeat [s] | Third Change Prompt [s] |
|-|-|-|-|-|-|
| Q4 GGUF | Q4 GGUF | SAFETENSOR | 30s | 16s | 18s |
| INT8 CONVROT SAFETENSOR | INT8 CONVROT SAFETENSOR | SAFETENSOR | N.A. | N.A. | N.A. |

[Zimage](/README-Zimage.md)

## Qwen Edit 2511

![](/images/QwenEdit/2026-08-30%20QwenEdit.jpg)

Editing models are great at complying with editing instructions.

Qwen Edit 2511 Relies on an older Qwen 2.5 LLM as CLIP

| | FP32 Saferensor | BF16 Safetensor | INT8 SAFETENSOR | Q8 GGUF | Q4 GGUF |
|-|-|-|-|-|-|
| Diffusion Model | | | | [Qwen Image Edit 2511](https://huggingface.co/unsloth/Qwen-Image-Edit-2511-GGUF/resolve/main/qwen-image-edit-2511-Q8_0.gguf) |  ||
| Turbo Lora |  | [4 Step Turbo Lora BF16](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning/resolve/main/Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors) | |
| CLIP | |  || [Qwen 2.5 VL 7B](https://huggingface.co/lmstudio-community/Qwen2.5-VL-7B-Instruct-GGUF/resolve/main/Qwen2.5-VL-7B-Instruct-Q8_0.gguf) | [Qwen 2.5 V -7B](https://huggingface.co/PatataAliena/Qwen2.5-VL-7B-Instruct-Q4_K_M-GGUF/resolve/main/qwen2.5-vl-7b-instruct-q4_k_m.gguf)|
| VAE  |  | [Qwen Image VAE](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/resolve/main/split_files/vae/qwen_image_vae.safetensors) | | |

[>>>Qwen Edit<<<](/README-QwenEdit.md)

## Krea 2

Stable model. Longer prompts work better.

![](/images/Krea2/Krea2%20INT8%20Long%20Prompt.png)

| RUNTIME | MODEL | CLIP | VAE | First Load [s] | Second Repeat [s] | Third Change Prompt [s] | NOTE |
|-|-|-|-|-|-|-|-|
| ROCm 7.2 | FP8 SAFETENSOR | FP8 SAFETENSOR | BF16 SAFETENSOR | 39.96 | 28.37 | 29.84 | |
| ROCm 7.2 | Q4 GGUF | FP8 SAFETENSOR | BF16 SAFETENSOR | 35.19s | 30.38 | 32.75 | |
| ROCm 10.2 | FP8 SAFETENSOR | FP8 SAFETENSOR | BF16 SAFETENSOR | 36.79 | 23.93 | - | |
| ROCm 10.2 | INT8 SAFETENSOR | FP8 SAFETENSOR | BF16 SAFETENSOR | 30.08 |  20.15 | - | - |
| ROCm 10.2 | INT8 CONVROT SAFETENSOR | FP8 SAFETENSOR | BF16 SAFETENSOR | - | - | - | FAIL TO RUN|

### [>>>Krea 2 Workflows<<<](/README-Krea2.md)

## Ideogram 4

![](/images/Ideogram4/Ideogram4%20(5).jpg)

| MODEL | CLIP | VAE | LoRa | Prompt Enchancer First [s] / Repeat [s]| No Prompt Enchancer First [s] / Repeat [s] | NOTE |
|-|-|-|-|-|-|-|
| INT8 CONVROT SAFETENSOR | W4A8 SAFETENSOR | FP32 SAFETENSOR | - | - / 175.77 | - / 103.86 | Unstable model, needs json bboxes and a large number of them to work |

### [>>>Ideogram4 Workflows<<<](/README-Ideogram4.md)

## [Moss](https://huggingface.co/Comfy-Org/MOSS-Image)

Moss with Turbo Lora is a fast model. It's not as good as Krea 2 but is much faster.

![](/images/Moss%20Image/Moss_Turbo.jpg)

| RUNTIME | MODEL | CLIP | VAE | LoRa | Load + Prompt + Diffusion [s] | Prompt + Diffusion [s] | Load + Diffusion [s] | Diffusion [s] | NOTE |
|-|-|-|-|-|-|-|-|-|-|
| [Portable ROCm 7.2](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.46.0/ComfyUI_windows_portable_amd.7z) | INT8 CONVROT SAFETENSOR | W4A8 SAFETENSOR | 240M FP32 SAFETENSOR | - | - | 44.34 | - | 35.77 | ComfyUI Template is unstable like Ideogram |
| [Portable ROCm 7.2](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.46.0/ComfyUI_windows_portable_amd.7z) | INT8 CONVROT SAFETENSOR | W4A8 SAFETENSOR | 360M FP32 SAFETENSOR | 4STEP | - | 10.74 | 11.64 | 3.49 | |
| [Portable ROCm 7.2](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.46.0/ComfyUI_windows_portable_amd.7z) | INT8 CONVROT SAFETENSOR | INT8 CONVROT SAFETENSOR | 360M FP32 SAFETENSOR | 4STEP | 14.08 | 9.98 | - | - | |
| [Portable ROCm 7.2](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.46.0/ComfyUI_windows_portable_amd.7z) | BF16 SAFETENSOR | INT8 CONVROT SAFETENSOR | 360M FP32 SAFETENSOR | 4STEP | - | 20.21 | - | 9.86 | improves finer details and hand details |
| [ROCm 10.2](https://stable.repo.amd.com/rocm/core/whl-next/rocm-sdk-device-gfx1100/) | BF16 SAFETENSOR | INT8 CONVROT SAFETENSOR | 360M FP32 SAFETENSOR | - (25 step) | - | - | 51.58 | 30.61 |  |
| [ROCm 10.2](https://stable.repo.amd.com/rocm/core/whl-next/rocm-sdk-device-gfx1100/) | BF16 SAFETENSOR | INT8 CONVROT SAFETENSOR | 360M FP32 SAFETENSOR | 4STEP | 21.21 | 13.09 | - | 5.29 |  |
| [ROCm 10.2](https://stable.repo.amd.com/rocm/core/whl-next/rocm-sdk-device-gfx1100/) | INT8CR CONVROT SAFETENSOR | W4A8 CONVROT SAFETENSOR | 240M FP32 SAFETENSOR | 4STEP | 16.52 | 10.73 | - | 3.36 |  |

### [>>>Moss Image Workflows<<<](/README-Moss.md)


## [Qwen Image 2.1 Edit](/README-QwenEdit21.md)

![](/images/QwenImageEdit21/QwenImageEdit21.jpg)

| RUNTIME | MODEL | CLIP | VAE | LoRa  | Load + Diffusion [s] | Diffusion [s] | NOTE |
|-|-|-|-|-|-|-|-|
| [ROCm 10.2](https://stable.repo.amd.com/rocm/core/whl-next/rocm-sdk-device-gfx1100/) | INT8 CONVROT SAFETENSOR | INT8 CONVROT SAFETENSOR | 659M BF16 SAFETENSOR | - | - | 34.19 |  |

## [Flux 3 Klein Edit](/README-Flux3-Klein-Edit.md)

![](/images/Flux%203%20Klein/Flux%203%20Kelin%20Edit%20extract%20character.jpg)

| Runtime | Model | Clip | VAE | Resolution | Steps | Diffusion Time [s] | NOTES |
|-|-|-|-|-|-|-|-|
| ROCm 10.2 | 5.6B INT8CR | 4B FP8 | FP32 | 1MP | 50 | 127 | way too many steps |
| ROCm 10.2 | 5.6B INT8CR | 4B FP8 | FP32 | 1.5MP | 15 | 71.42s  | |

## Minimax 3 Music

![](workflow-png/MinimaxMusic3-txt2audio-safetensor-fp16.png)

[Generated Music Sample](/outputs/2026-08-14a_minimax_music3_test.mp3)

## Hunyuan 3D

[Hunyuan 3D](/README-Hunyuan3D.md)

## Trellis 2

Finally ROCm supports Trellis 2!

TODO: I should look for multiview conditioning as the models have hard time with the back.
TODO: I think mesh refinent before upscale could do good
TODO: Ideally I would have a toggle for fast and high resolution

![](/workflow-png/Trellis2-img2stl-geometry-only.png)

## Pixal3D

![](/workflow-png/Pixal3D-img2stl-geometry-only.png)

## D&D NPC Card Node 

Sample

[D&D Workflows](/README-DnD-Workflows.md)

# EOL



<details>
<summary>Performance</summary>

```cmd
xxx
```

| | FP32 Safetensor | BF16 Safetensor | FP8 Saferensor | INT8 Safetensor | Q8 GGUF | Q4 GGUF |
| - | - | - | - | - | - | - |
| Model | . | . | . | . | . | . |
| CLIP | . | . | . | . | . | . |
| VAE | . | . | . | . | . | . |

</details>