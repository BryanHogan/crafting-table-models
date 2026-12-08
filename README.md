# SigLIP 2 image model for CraftingTable

The image half of Google's SigLIP 2 (base, patch 16, 224 px), as ONNX with int8 weights. CraftingTable uses it to tag images on the device, from a fixed vocabulary; images never leave the device.

- **File:** `siglip2-base-patch16-224-vision-int8.onnx` (94,553,333 bytes)
- **SHA-256:** `0dd31785a2713f1113ef2272472165c69d580473dae38d7b47568ac587795e70`
- **Source:** `onnx/vision_model_int8.onnx` from https://huggingface.co/onnx-community/siglip2-base-patch16-224-ONNX, an ONNX export of https://huggingface.co/google/siglip2-base-patch16-224. Unchanged apart from the file name.
- **Input:** 224 × 224 RGB, values scaled to 0–1, then normalized with mean 0.5 and standard deviation 0.5 per channel (`preprocessor_config.json`).
- **Licence:** Apache License 2.0 (`LICENSE.txt`), as stated for the original model and the ONNX export.
