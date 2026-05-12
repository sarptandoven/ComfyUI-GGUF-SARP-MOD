# ComfyUI GGUF SARP MOD

ComfyUI custom nodes for loading GGUF diffusion models, GGUF text encoders, and local GGUF LLMs through `llama-cpp-python`.

This repository is based on City96's Apache-2.0 GGUF custom-node work and includes local SARP modifications for LLM loading/inference.

## Features

- GGUF UNet/diffusion model loader
- GGUF CLIP loaders: single, dual, and triple CLIP
- Advanced GGUF loader options for dequantization and patching dtype
- Local GGUF LLM CUDA loader and inference nodes backed by `llama-cpp-python`

## Installation

Clone this repository into your ComfyUI custom nodes directory:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/sarptandoven/ComfyUI-GGUF-SARP-MOD.git
cd ComfyUI-GGUF-SARP-MOD
python -m pip install -r requirements.txt
```

Restart ComfyUI after installation.

For the LLM CUDA nodes, install a CUDA-enabled `llama-cpp-python` build that matches your system. The plain pip wheel may be CPU-only on some platforms.

## Model placement

- Diffusion GGUF files: place with your ComfyUI diffusion model / UNet files.
- CLIP GGUF files: place with your ComfyUI text encoder / CLIP files.
- LLM GGUF files: place under the ComfyUI `models/LLM` folder unless your ComfyUI folder paths are configured differently.

Large model files are intentionally ignored by `.gitignore`; do not commit checkpoints or GGUF weights.

## Conversion tools

The `tools/` directory contains helper scripts and llama.cpp patches used for converting compatible model weights to GGUF.

See `tools/README.md` for details.

## Safety notes

The conversion tool loads local model files from disk. Only convert model files from sources you trust.

No API keys or external services are required by these nodes.
