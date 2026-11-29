AMD released ROCm 10.X wheels for windows that are significantly faster and more stable than the ancient ROCm 7.2 or even 7.14 wheels.

As of 2026-11-29 [ComfyUI portable STILL uses ancient ROCm 7.2 wheels](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.46.0/ComfyUI_windows_portable_amd.7z) which I find mistyfying.

ComfyUI portable is the easiest and most stable ComfyUI to run because of the local isolated python environment, in my opinion it is a minimum requirement that ComfyUI portable is kept up to date with the latest ROCm stable wheels

Luckily the update script isn't all that difficult, here the script I used to upgrade my local fresh ComfyUI portable to ROCm 10. This scripts uses a local cache for extra stability and avoid re downloading the large wheels if needed

I opened a PR to add a .bat in the ```ComfyUI_windows_portable\update``` folder to update the wheels for my GPU that I tested on my 7900XTX, Windows 11, Adrenaline 26.11.2 rig. You should do testing ensuring compatibility with other AMD GPUs as I don't have them for testing.

```ComfyUI_windows_portable\update\update_ComfyUI_portable_ROCm_102_GFX1100_RX7900XTX.bat```

```bat
@echo off
setlocal EnableExtensions

title ComfyUI - AMD ROCm 10.2.0 Installation

REM ==========================================
REM Configuration
REM ==========================================

set "PYTHON=%~dp0..\python_embeded\python.exe"
set "PIP_CACHE=%~dp0pip_cache"
set "ROCM_INDEX=https://stable.repo.amd.com/rocm/whl-next/"

REM ==========================================
REM Check embedded Python
REM ==========================================

if not exist "%PYTHON%" (
    echo ERROR: Embedded Python not found:
    echo %PYTHON%
    pause
    exit /b 1
)

if not exist "%PIP_CACHE%" mkdir "%PIP_CACHE%"

echo.
echo ==========================================
echo ComfyUI AMD ROCm 10.2.0 - gfx1100
echo ==========================================
echo.
echo Python: %PYTHON%
echo Cache:  %PIP_CACHE%
echo.

REM ==========================================
REM Install matching PyTorch packages
REM ==========================================

echo Installing PyTorch ROCm 10.2.0...
echo.

"%PYTHON%" -m pip install --upgrade ^
    --index-url "%ROCM_INDEX%" ^
    --cache-dir "%PIP_CACHE%" ^
    "torch[device-gfx1100]==2.15.0+rocm10.2.0" ^
    "torchvision[device-gfx1100]==0.29.2+rocm10.2.0" ^
    "torchaudio==2.11.1+rocm10.2.0"

if errorlevel 1 goto INSTALL_FAILED

REM ==========================================
REM Verify installation
REM ==========================================

echo.
echo ==========================================
echo Verifying PyTorch installation
echo ==========================================
echo.

"%PYTHON%" -c "import torch; import torchvision; import torchaudio; print('PyTorch:',torch.__version__); print('Torchvision:',torchvision.__version__); print('Torchaudio:',torchaudio.__version__); print('HIP:',torch.version.hip); print('GPU available:',torch.cuda.is_available()); print('GPU:',torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'NOT DETECTED')"

if errorlevel 1 goto VERIFY_FAILED

echo.
echo ==========================================
echo INSTALLATION SUCCESSFUL
echo ==========================================
echo.
echo ROCm 10.2.0 and PyTorch installed.
echo Local pip cache: %PIP_CACHE%
echo.
pause
exit /b 0

:INSTALL_FAILED
echo.
echo ==========================================
echo INSTALLATION FAILED
echo ==========================================
echo Check the pip error messages above.
echo Your downloaded packages remain in the cache.
echo.
pause
exit /b 1

:VERIFY_FAILED
echo.
echo ==========================================
echo VERIFICATION FAILED
echo ==========================================
echo Check the Python import errors above.
echo.
pause
exit /b 1
```

<details>
<summary>OUTPUT</summary>

```
F:\2026-11_ComfyUI_windows_portable\update>REM ..\python_embeded\python.exe  -m pip install --index-url https://stable.repo.amd.com/rocm/whl-next/ "torch[device-gfx1100]==2.13.0+rocm10.2.0" "torchvision[device-gfx1100]==0.28.0+rocm10.1.0" "torchaudio==2.11.0.2+rocm10.1.0"

F:\2026-11_ComfyUI_windows_portable\update>REM ..\python_embeded\python.exe  -m pip install --index-url https://stable.repo.amd.com/rocm/whl-next/rocm_sdk_device_gfx1100-10.2.0-py3-none-win_amd64.whl

F:\2026-11_ComfyUI_windows_portable\update>REM ..\python_embeded\python.exe -m pip install --index-url https://stable.repo.amd.com/rocm/whl-next/ "rocm[libraries,device-gfx1100]==10.2.0"

==========================================
ComfyUI AMD ROCm 10.2.0 - gfx1100
==========================================

Python: F:\2026-11_ComfyUI_windows_portable\update\..\python_embeded\python.exe
Cache:  F:\2026-11_ComfyUI_windows_portable\update\pip_cache

Installing PyTorch ROCm 10.2.0...

Looking in indexes: https://stable.repo.amd.com/rocm/whl-next/
Collecting torch==2.15.0+rocm10.2.0 (from torch[device-gfx1100]==2.15.0+rocm10.2.0)
  Downloading torch-2.15.0%2Brocm10.2.0-cp312-cp312-win_amd64.whl (117.6 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 117.6/117.6 MB 11.6 MB/s  0:00:10
Collecting torchvision==0.29.2+rocm10.2.0 (from torchvision[device-gfx1100]==0.29.2+rocm10.2.0)
  Downloading torchvision-0.29.2%2Brocm10.2.0-py3-none-win_amd64.whl (860 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 860.4/860.4 kB 9.5 MB/s  0:00:00
Collecting torchaudio==2.11.1+rocm10.2.0
  Downloading torchaudio-2.11.1%2Brocm10.2.0-py3-none-win_amd64.whl (2.1 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2.1/2.1 MB 10.7 MB/s  0:00:00
Requirement already satisfied: filelock in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (4.2.4)
Requirement already satisfied: typing-extensions>=4.13.0 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (4.16.0)
Requirement already satisfied: setuptools>=77.0.3 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (84.2.1)
Requirement already satisfied: sympy>=1.13.3 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (1.14.0)
Requirement already satisfied: networkx>=2.5.1 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (3.7)
Requirement already satisfied: jinja2 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (3.1.6)
Requirement already satisfied: fsspec>=0.8.5 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (2026.9.0)
Requirement already satisfied: rocm~=10.2.0 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from rocm[libraries]~=10.2.0->torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (10.2.0)
Collecting rocm-bootstrap>=0.3.0 (from torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0)
  Downloading rocm_bootstrap-0.3.0-py3-none-any.whl (30 kB)
Requirement already satisfied: numpy in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from torchvision==0.29.2+rocm10.2.0->torchvision[device-gfx1100]==0.29.2+rocm10.2.0) (2.5.4)
Requirement already satisfied: pillow!=8.3.*,>=5.3.0 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from torchvision==0.29.2+rocm10.2.0->torchvision[device-gfx1100]==0.29.2+rocm10.2.0) (13.0.0)
Collecting amd-torch-device-gfx1100==2.15.0+rocm10.2.0 (from torch[device-gfx1100]==2.15.0+rocm10.2.0)
  Downloading amd_torch_device_gfx1100-2.15.0%2Brocm10.2.0-cp312-cp312-win_amd64.whl (50.1 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 50.1/50.1 MB 11.6 MB/s  0:00:04
Collecting amd-torch-device-gfx110x==2.15.0+rocm10.2.0 (from torch[device-gfx1100]==2.15.0+rocm10.2.0)
  Downloading amd_torch_device_gfx110x-2.15.0%2Brocm10.2.0-cp312-cp312-win_amd64.whl (307.0 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 307.0/307.0 MB 11.3 MB/s  0:00:27
Requirement already satisfied: rocm-sdk-device-gfx1100~=10.2.0 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from amd-torch-device-gfx1100==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (10.2.0)
Collecting amd-torchvision-device-gfx1100==0.29.2+rocm10.2.0 (from torchvision[device-gfx1100]==0.29.2+rocm10.2.0)
  Downloading amd_torchvision_device_gfx1100-0.29.2%2Brocm10.2.0-py3-none-win_amd64.whl (137 kB)
Requirement already satisfied: rocm-sdk-core==10.2.0 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from rocm~=10.2.0->rocm[libraries]~=10.2.0->torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (10.2.0)
Requirement already satisfied: rocm-sdk-libraries==10.2.0 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from rocm-sdk-device-gfx1100~=10.2.0->amd-torch-device-gfx1100==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (10.2.0)
Requirement already satisfied: mpmath<1.4,>=1.1.0 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from sympy>=1.13.3->torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (1.3.0)
Requirement already satisfied: MarkupSafe>=2.0 in F:\2026-11_ComfyUI_windows_portable\python_embeded\Lib\site-packages (from jinja2->torch==2.15.0+rocm10.2.0->torch[device-gfx1100]==2.15.0+rocm10.2.0) (3.0.4)
Installing collected packages: rocm-bootstrap, torch, torchvision, torchaudio, amd-torch-device-gfx110x, amd-torch-device-gfx1100, amd-torchvision-device-gfx1100
  WARNING: The script rocm-bootstrap-detect.exe is installed in 'F:\2026-11_ComfyUI_windows_portable\python_embeded\Scripts' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
  Attempting uninstall: torch
    Found existing installation: torch 2.9.1+rocm7.2.1
    Uninstalling torch-2.9.1+rocm7.2.1:
      Successfully uninstalled torch-2.9.1+rocm7.2.1
   ━━━━━╸━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1/7 [torch]  WARNING: The scripts torchfrtrace.exe and torchrun.exe are installed in 'F:\2026-11_ComfyUI_windows_portable\python_embeded\Scripts' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
  Attempting uninstall: torchvision
    Found existing installation: torchvision 0.24.1+rocm7.2.1
    Uninstalling torchvision-0.24.1+rocm7.2.1:
      Successfully uninstalled torchvision-0.24.1+rocm7.2.1
  Attempting uninstall: torchaudio
    Found existing installation: torchaudio 2.9.1+rocm7.2.1
    Uninstalling torchaudio-2.9.1+rocm7.2.1:
      Successfully uninstalled torchaudio-2.9.1+rocm7.2.1
Successfully installed amd-torch-device-gfx1100-2.15.0+rocm10.2.0 amd-torch-device-gfx110x-2.15.0+rocm10.2.0 amd-torchvision-device-gfx1100-0.29.2+rocm10.2.0 rocm-bootstrap-0.3.0 torch-2.15.0+rocm10.2.0 torchaudio-2.11.1+rocm10.2.0 torchvision-0.29.2+rocm10.2.0

==========================================
Verifying PyTorch installation
==========================================

PyTorch: 2.15.0+rocm10.2.0
Torchvision: 0.29.2+rocm10.2.0
Torchaudio: 2.11.1+rocm10.2.0
HIP: 7.17.26434
GPU available: True
GPU: AMD Radeon RX 7900 XTX

==========================================
INSTALLATION SUCCESSFUL
==========================================

ROCm 10.2.0 and PyTorch installed.
Local pip cache: F:\2026-11_ComfyUI_windows_portable\update\pip_cache

Press any key to continue . . .

```

</details>

<b>NOTE: This is for the RX7900XTX, which uses GX1100 wheels. If you use another card, use it's GX number as per [compatibility matrix](https://rocm.docs.amd.com/en/docs-10.0.0/install/rocm.html?fam=radeon&w=compute&os=windows&i=pip&gfx=gfx1100&gpu=amd-radeon-pro-w7900&windows-ver=11). I ONLY tested this on my Windows 11 7900XTX to amazing results. </b>

# PERFORMANCE

Here a Moss workflow (Workflow inside the PNG) that uses the turbo lora

![](https://github.com/OrsoEric/HOWTO-ComfyUI/raw/Master/workflow-png/Moss-Turbo-TXT2IMG.png)

Here the ComfyUI launch flags I used

```.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --disable-api-nodes```

On my rig, on this workflow, performance nearly doubled.

| RUNTIME | MODEL | CLIP | VAE | LoRa | Load + Prompt + Diffusion [s] | Prompt + Diffusion [s] | Load + Diffusion [s] | Diffusion [s] | NOTE |
|-|-|-|-|-|-|-|-|-|-|
| [Portable ROCm 7.2](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.46.0/ComfyUI_windows_portable_amd.7z) | INT8 CONVROT SAFETENSOR | W4A8 SAFETENSOR | 240M FP32 SAFETENSOR | - | - | 44.34 | - | 35.77 | ComfyUI Template is unstable like Ideogram |
| [Portable ROCm 7.2](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.46.0/ComfyUI_windows_portable_amd.7z) | INT8 CONVROT SAFETENSOR | W4A8 SAFETENSOR | 360M FP32 SAFETENSOR | 4STEP | - | 10.74 | 11.64 | 3.49 | |
| [Portable ROCm 7.2](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.46.0/ComfyUI_windows_portable_amd.7z) | INT8 CONVROT SAFETENSOR | INT8 CONVROT SAFETENSOR | 360M FP32 SAFETENSOR | 4STEP | 14.08 | 9.98 | - | - | |
| [Portable ROCm 7.2](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.46.0/ComfyUI_windows_portable_amd.7z) | BF16 SAFETENSOR | INT8 CONVROT SAFETENSOR | 360M FP32 SAFETENSOR | 4STEP | - | 20.21 | - | 9.86 | improves finer details and hand details |
| [ROCm 10.2](https://stable.repo.amd.com/rocm/core/whl-next/rocm-sdk-device-gfx1100/) | BF16 SAFETENSOR | INT8 CONVROT SAFETENSOR | 360M FP32 SAFETENSOR | 4STEP | 21.21 | 13.09 | - | 5.29 |  |
| [ROCm 10.2](https://stable.repo.amd.com/rocm/core/whl-next/rocm-sdk-device-gfx1100/) | BF16 SAFETENSOR | INT8 CONVROT SAFETENSOR | 240M FP32 SAFETENSOR | 4STEP | 16.52 | 10.73 | - | 3.36 |  |




