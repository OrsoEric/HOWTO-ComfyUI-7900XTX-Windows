



### Launch without Manager

Remove API nodes, but disables the manager

Uses ROCm workaround that prevent driver crashes

```cmd
set COMFYUI_ENABLE_MIOPEN=1
set MIOPEN_FIND_MODE=2
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --disable-smart-memory --disable-api-nodes
```

### Launch with Manager

The Manager needs the API to run

Uses ROCm workaround that prevent driver crashes

```cmd
set COMFYUI_ENABLE_MIOPEN=1
set MIOPEN_FIND_MODE=2
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --disable-smart-memory --enable-manager
```

# Update from 7.2 to 10.1

As 2026-11-29 the official ComfyUI uses ROCm 7.2 ???

There are wheels for [ROCm 10](https://stable.repo.amd.com/rocm/core/whl-next/rocm-sdk-device-gfx1100/)

[>>Logs<<](/logs/2026-11-29%20ROCm%2010.md)

```

```