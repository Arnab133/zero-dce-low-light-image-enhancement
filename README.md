# Zero-DCE Low-Light Image Enhancement

A lightweight, browser-based tool for enhancing underexposed photos with a Zero-DCE ONNX model. Images are processed locally in your browser; the app does not upload them to an inference server.

**Live demo:** [Open the Hugging Face Space](https://huggingface.co/spaces/arnabdas05/zero-dce-low-light-enhancer)

## What it does

- Runs Zero-DCE inference in the browser with ONNX Runtime Web (WASM).
- Accepts a low-light image and shows the original and enhanced result side by side.
- Lets you adjust enhancement intensity after inference.
- Exports the result as a PNG.
- Runs without Python packages, a GPU, or a backend service.

The model is evaluated on a reduced image (up to 384 px on its longest side) for responsive inference. Its estimated gain map is then upscaled and applied to the original resolution, preserving the input image dimensions.

## Run locally

You need Python 3 (only to start a local static web server) and a modern browser.

1. Clone or download this repository.
2. From the repository directory, start a local server:

   ```bash
   python -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) in your browser.
4. Upload an image, choose an intensity, and select **Enhance Image**.
5. Select **Download PNG** to save the result.

Keep `index.html` and `zero_dce_v2.onnx` in the same directory. The page loads ONNX Runtime Web from jsDelivr, so an internet connection is needed on first load unless you change the runtime script reference to a locally hosted copy.

## Repository contents

| Path | Purpose |
| --- | --- |
| `index.html` | Browser interface and ONNX inference code |
| `zero_dce_v2.onnx` | ONNX model used by the web app |
| `Zero_DCE_Low_Light_Enhancement.ipynb` | Training and evaluation notebook |
| `training_loss_curve.png` | Training loss visualization |
| `lol_comparison_results_final.png` | Saved comparison visualization |
| `LICENSE` | Project license |

## How inference works

The page loads the ONNX model with the WebAssembly execution provider. It resizes the image for model inference, converts the model output into a gain map, upsamples that map, and applies it to the full-resolution input. The intensity control blends the enhanced output with the original.

All image processing happens client-side. The only external runtime dependency is ONNX Runtime Web, loaded from jsDelivr.

## Current scope

This repository currently provides single-image enhancement in a browser. It does not include a server API, batch processing, video enhancement, user accounts, or a model-training interface. The notebook is provided separately from the browser app.

## Troubleshooting

- **The model does not load:** confirm `zero_dce_v2.onnx` is beside `index.html`, and that the browser can reach jsDelivr.
- **Opening the HTML directly fails:** use the local HTTP server steps above; browsers can restrict model loading from `file://` pages.
- **Inference is slow:** performance depends on your browser and device. The app uses a reduced-resolution pass to keep the browser responsive.
- **The output is too strong:** lower the intensity slider after inference.

## License

See [LICENSE](LICENSE) for the terms that apply to this repository.
