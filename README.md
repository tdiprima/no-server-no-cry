## No Server No Cry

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

Crop-a-region added to `no-server-no-cry/index.html`. Tested in Chrome on WebGPU, works.

## Use
drag box on image, model answers for that region only. Click image (no drag), model answers for whole image.

Test, tiger sample photo:

- Whole image (612 x 408): tiger 61.5%, 1122 ms (first run, warm-up).
- Dragged box (190 x 130, tiger's face): tiger 72.2%, 34 ms.
  
Not tested: touch drag, WASM fallback, very large images.

Limit: box needs a pointer (mouse or touch). Keyboard-only users get whole image only.

<br>
