# How This System Works

## 1. What It Does

This is a web page that tells you what is in a picture. The unusual part: there is no server doing the thinking. The AI model is downloaded into the browser tab and runs on the visitor's own computer.

**Input → What the system does → Final output**

- **Input:** an image file from your disk, and optionally a box you drag over part of it.
- **What it does:** cuts out the chosen region and runs an image-classification model on it, inside the tab.
- **Final output:** a ranked list of guesses with confidence percentages (for example `tiger: 72.2%`), plus a status line saying how long it took, which engine ran it, and how big the region was.

The image is never uploaded. The only network traffic is the page fetching the library and the model.

The whole app is one file, `index.html`. There is no backend, no build step, and no database.

## 2. The Whole Process in 60 Seconds

1. The page loads. The file picker is disabled.
2. The page checks whether the browser has WebGPU (graphics card access). If yes, it uses the GPU. If no, it uses the CPU.
3. The page downloads the model (about 15 MB) and prepares it. When ready, the file picker unlocks.
4. You pick an image. The browser reads it straight from disk and paints it on a canvas.
5. The page immediately classifies the whole image.
6. You drag a box on the image. A red rectangle follows your pointer.
7. When you let go, the page copies just that box into a separate hidden picture and gives it to the model.
8. The model returns its guesses. The page lists them and reports the timing.
9. Click the image without dragging to go back to classifying the whole image.

```
 page opens
     |
     v
 pick engine ---------> WebGPU if available, else CPU (WASM)
     |
     v
 download + prepare model -----> fails? show error, picker stays locked
     |
     v
 user picks image --> decode --> paint on canvas
     |                               |
     |                               v
     |                     classify WHOLE image
     v
 user drags on canvas
     |
     +-- tiny movement (a click) --> region = whole image
     +-- real drag ----------------> region = the box
     |
     v
 crop region --> run model --> show guesses + timing
```

## 3. The Major Jobs

### Job 1: Choose an Engine

**What happens:** The page decides where the math will run.

**Why:** A model is a large pile of arithmetic. A graphics card does it much faster than a CPU, but not every browser exposes the graphics card.

**How:** One check. If the browser has `navigator.gpu`, the engine is `webgpu`. Otherwise it is `wasm` (WebAssembly, which is fast compiled code running on the plain CPU).

**Important rule:** The decision is made once, at page load, and only by checking that the feature exists. There is no retry on the CPU if the GPU later fails.

**Output:** The engine name. It goes to the model loader, and it is shown in every status message.

### Job 2: Download and Prepare the Model

**What happens:** The page fetches the model and builds a ready-to-call "classifier".

**Why:** Nothing can be classified until the model is in memory. This is the slow, one-time cost.

**How:** The page imports the Transformers.js library from a CDN and asks it for an `image-classification` pipeline, naming the model and the engine. The library downloads the model files from Hugging Face, caches them in the browser, and returns a single function: give it a picture, get back guesses.

**Important rules:**

- The file picker starts disabled and only unlocks after the model loads. This stops anyone from asking a question before there is a model to answer it.
- If loading fails, the error message is shown and the picker stays locked. The page is then a dead end until reloaded.
- The page waits for the model before wiring up any of the image handling.

**Output:** The classifier function. Every later classification uses it.

### Job 3: Bring the Image In

**What happens:** The chosen file becomes a picture the page can draw and cut up.

**Why:** A file on disk is just bytes. The page needs decoded pixels, at full resolution, to show the image and to crop from it.

**How:**

1. The browser makes a temporary local link to the file. This is a link to the file on your own machine, not an upload.
2. The page loads that link into an image object and waits for it to decode.
3. The temporary link is thrown away, whether decoding worked or not.
4. The canvas is resized to the image's true pixel dimensions and the image is painted on it.

**Important rules:**

- The canvas keeps the image at full size. CSS shrinks it to fit the page. So what you see may be smaller than what the canvas actually holds. Job 4 has to account for this.
- If the file is not a readable image, the status line says so and nothing else changes.

**Output:** A full-size image held in memory and shown on the canvas. The page then immediately asks for a classification of the whole image, so you get an answer without doing anything else.

### Job 4: Turn a Drag Into a Region

This is the main piece of custom logic in the app.

**What happens:** Your pointer movements on screen are converted into a rectangle measured in real image pixels.

**Why:** The model must be given exact pixels from the original image. But your pointer reports positions on the screen, and the image on screen is often shrunk. A point 100 pixels across the displayed image may be 400 pixels across the real one.

**How:**

- **Convert each pointer position.** The page compares the canvas's real width with its displayed width to get a scale (image pixels per screen pixel). It subtracts the canvas's position on the page, multiplies by the scale, and rounds. The result is clamped so it can never fall outside the image.
- **Remember where the drag began.** On pointer down, the starting point is stored. The canvas also "captures" the pointer, so the drag keeps working even if you move off the edge of the image.
- **Build a box from two corners.** The box is the rectangle between the start point and the current point. It takes the smaller x and y as the top-left corner and the absolute differences as width and height. This makes a drag work in any direction, including up and to the left.
- **Show the box while dragging.** On every pointer move, the image is repainted and a red outline is drawn over it. The line thickness grows with the image size so it stays visible on large images.

**The key decision, on pointer up:** If the box is narrower or shorter than 5 image pixels, it is treated as a click, not a drag. The red box is erased and the region becomes the whole image. Otherwise the region is the box.

**Output:** A region: `x`, `y`, `width`, `height` in image pixels. It goes to Job 5.

### Job 5: Crop the Region and Ask the Model

**What happens:** The page cuts the region out of the image, hands it to the model, and times the answer.

**Why:** The model answers the question "what is this picture?" for whatever picture it is given. To ask about one region, the page must give it a picture containing only that region.

**How:**

1. A hidden off-screen canvas is created at exactly the region's size.
2. The matching rectangle is copied onto it from the full-size original image. It is copied from the original, not from the visible canvas, so the red outline never ends up in the crop.
3. The crop is turned into an image blob and given a temporary local link.
4. The link is passed to the classifier. A timer runs around this call only.
5. The temporary link is thrown away.

Inside the classifier, the library does the model-specific work: resizing the crop to the size the model expects, running the model on the chosen engine, and turning the raw output into labels with scores. That part lives in the library, not in this code.

**Important rule: one question at a time.** A "busy" flag is set while the model is working. If another request arrives during that time, it is silently dropped. So if you drag a second box while the first is still being processed, the box is drawn but no new answer appears.

**Output:** A list of guesses, each with a `label` and a `score` between 0 and 1, plus the elapsed time in milliseconds.

### Job 6: Show the Answer

**What happens:** The guesses become a numbered list on the page.

**How:** The old list is cleared and the status changes to "Thinking..." when a request starts. When the model answers, each guess becomes one list line, with the score turned into a percentage with one decimal place. The status line then reports the time, the engine, and the region size, for example `Done in 34 ms on webgpu. Region: 190 x 130 pixels.`

**Important rules:**

- The code does not ask for a specific number of guesses, so the library's default applies (Transformers.js returns the top five for image classification).
- If the model throws an error, the status line shows `Model failed:` and the reason. The busy flag is always released afterward, so the page stays usable.

**Output:** What the user reads. This is the end of the pipeline.

## 4. How the Pieces Work Together

- **Engine choice feeds the model loader.** The loader builds the classifier for that engine. The same engine name is reused in status messages.
- **The model loader gates everything.** No image can be picked until it finishes.
- **The image is the shared source of truth.** Job 3 stores it once at full size. Job 4 uses its dimensions to scale and clamp pointer positions. Job 5 crops from it.
- **Everything speaks image pixels.** Whether the request is "whole image" or "this box", it is the same four numbers. The crop-and-classify job does not know or care which one it got. This is why the automatic first classification, the click, and the drag all share one code path.
- **The visible canvas is display only.** It shows the image and the red box. The model never sees it.

## 5. Important External Pieces

- **Transformers.js (version 4.3.2, loaded from the jsDelivr CDN).** The library that runs AI models in a browser. It downloads the model, caches it, prepares the input picture, runs the model, and labels the output. The version is pinned so a library update cannot silently change behavior.
- **Hugging Face.** The site the model files are downloaded from, on first visit.
- **The model: MobileNetV4 (small).** A compact image classifier, about 15 MB, in ONNX format (a standard file format for models). It was trained on ImageNet, so it can only answer with one of 1,000 everyday categories. Swapping the model means changing one line.
- **WebGPU and WebAssembly.** The two engines. WebGPU runs the model on the graphics card. WebAssembly runs it on the CPU as a fallback.
- **Browser canvas APIs.** Used to display the image, draw the selection box, and cut out the crop.
- **A static file server.** The README uses `python3 -m http.server`. It only hands over `index.html`. It never sees an image.

## 6. End-to-End Example

This follows the test recorded in the README: a 612 x 408 photo of a tiger, in Chrome with WebGPU.

1. **Page opens.** Chrome has WebGPU, so the engine is `webgpu`. Status: `Loading model...`
2. **Model loads.** Status: `Model ready (running on webgpu). Pick an image.` The picker unlocks.
3. **User picks the tiger photo.** It decodes. The canvas becomes 612 x 408 and shows the photo.
4. **Automatic first run.** The region is the whole image: `x 0, y 0, 612 x 408`. It is copied to a hidden canvas and given to the model. The top guess comes back as `tiger: 61.5%`. Status: `Done in 1122 ms on webgpu. Region: 612 x 408 pixels.` This first run is slow because it includes warm-up.
5. **User drags a box over the face.** Each pointer position is scaled to image pixels. A red outline follows the pointer.
6. **User lets go.** The box is 190 x 130. That is larger than 5 pixels both ways, so it counts as a real drag.
7. **Crop and classify.** A 190 x 130 hidden canvas gets just the face. The model answers with top guess `tiger: 72.2%`. Status: `Done in 34 ms on webgpu. Region: 190 x 130 pixels.`
8. **User clicks the image without dragging.** The box is under 5 pixels, so the red outline is erased and the whole image is classified again.

## 7. The Simplest Mental Model

It takes a picture from your disk, lets you point at part of it, cuts that part out, and hands it to a small AI model that was downloaded into the browser tab. The model runs on your own graphics card and replies with its best guesses and how sure it is. The server's only job is to deliver the page. All the thinking happens on your machine, and the picture never leaves it.

<br>
