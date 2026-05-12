# Conversion tools

These tools are for converting supported model checkpoints into GGUF files.

## Important

`convert.py` currently expects the llama.cpp version of `gguf-py`; the pip `gguf` package may not include the Python quantization code required by the converter.

## Usage

```bash
python tools/convert.py --src /path/to/model.safetensors --dst /path/to/output.gguf
```

Supported input formats include `.safetensors`, `.ckpt`, `.pt`, `.bin`, and `.pth`.

Only convert model files from sources you trust.

## Updating patches

If you need to regenerate the llama.cpp patch from a checkout, run this from the parent directory of the llama.cpp source tree:

```bash
git diff src/llama.cpp > lcpp.patch
```
