## Built

- **Folder:** `no-server-no-cry/`
- **File:** `index.html`

## What It Does

- Pick an image.
- MobileNetV4 classifies it in the browser tab.
- Shows top guesses and processing time.
- Uses WebGPU if the browser supports it; otherwise, falls back to CPU (WASM).
- Image never leaves the machine.

## Run

```bash
cd "no-server-no-cry"
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Testing Status

**Not tested in a real browser yet.**

### What Was Verified

- Page serves successfully (HTTP 200).
- Pinned library `@huggingface/transformers@4.3.2` loads from CDN.
- Model has ONNX files.
- Code follows the library's own WebGPU documentation example.

## Skipped

- **WebGL:** The library offers WebGPU and WASM only.
- **Your own models:** Demo uses a public one. Swap the `MODEL` line for any compatible ONNX image-classification model on Hugging Face.
- **Region select:** Whole image only.

## Risks and Limitations

- First load requires an internet connection (library plus ~15 MB model).
- Resources are cached afterward.
- Actual browser-based inference remains unverified.

<br>
