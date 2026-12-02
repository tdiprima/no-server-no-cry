# No Server, No Cry

An image classifier that runs entirely in a browser tab, on your own GPU, with no backend at all.

## Why send an image to a server just to ask what it is?

Running a model on an image usually means standing up a GPU server, building an upload API, and paying for both. It also means the image leaves the user's machine, which is a hard sell for sensitive data such as medical images. And if you only care about one small region of the image, you still upload and process the whole thing.

## The model comes to the image

This project flips that around. The page downloads a small vision model once, then runs it inside the tab:

- **WebGPU acceleration.** The model runs on the visitor's graphics card. If the browser has no WebGPU, it falls back to the CPU through WebAssembly, so it still works everywhere.
- **Nothing is uploaded.** The image is read from disk straight into the page. It never touches a network.
- **Ask about a region.** Drag a box on the image and the model classifies only that crop. Click the image to classify all of it.
- **One file.** The whole app is a single `index.html` with no build step, no framework, and one pinned dependency ([Transformers.js](https://huggingface.co/docs/transformers.js) 4.3.2).

The model is [MobileNetV4](https://huggingface.co/onnx-community/mobilenetv4_conv_small.e2400_r224_in1k), about 15 MB, trained on the 1,000 ImageNet categories. The browser caches it after the first visit.

## A tiger, two ways

Tested in Chrome on WebGPU with a 612 x 408 photo of a tiger:

| What was asked | Top guess | Time |
| --- | --- | --- |
| Whole image | tiger, 61.5% | 1122 ms (first run, includes warm-up) |
| A 190 x 130 box dragged over the face | tiger, 72.2% | 34 ms |

The status line under the picker reports the time, the engine used, and the size of the region for every run.

## Try it

You need Python 3 (only to serve the file) and a current browser. The first load needs an internet connection to fetch the library and the model.

```
cd no-server-no-cry
python3 -m http.server 8000
```

Open <http://localhost:8000>, then:

1. Wait for "Model ready".
2. Pick an image. The model classifies the whole image right away.
3. Drag a box on the image to classify just that region.
4. Click the image, without dragging, to go back to the whole image.

To try a different model, change the `MODEL` line near the top of the script in `index.html` to any image-classification model on Hugging Face that ships ONNX files.

## Known limits

- Drawing a box needs a mouse or a touch screen. With a keyboard alone you can only classify the whole image.
- Touch dragging, the CPU fallback, and very large images have not been tested.
- The model answers with everyday ImageNet labels. It is a demonstration of the technique, not a domain-specific tool.

## Motivation
- **Instant answers while looking at the image.** Drag a box, get a result in ~34 ms. No upload, no job queue, no wait for a shared GPU. Handy for a small region.
- **Privacy.** Image never leaves the workstation, so no patient data in transit to review.
- **Nothing to install or request.** Open a URL and it works. No account, no VPN, no server allocation. Good for demos
and for sharing a model with collaborators outside the university.
- **Servers stay free.** Small interactive questions run on the viewer's own GPU. Big batch jobs keep the cluster.
- **Scales by itself.** Each user brings their own GPU, so 100 users cost the same as 1.

<br>
