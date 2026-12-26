# Zero-DCE Low-Light Image Enhancement

A browser-based workspace for brightening underexposed photos with a Zero-DCE model exported to ONNX. Inference runs locally in the browser with ONNX Runtime Web and WebAssembly.

**[Open the live Hugging Face Space](https://huggingface.co/spaces/arnabdas05/zero-dce-low-light-enhancer)**

## Features

- Upload JPG, PNG, or WebP images up to 20 MB.
- Run Zero-DCE inference in the browser.
- View the original and enhanced photos side by side.
- Adjust enhancement intensity after processing.
- Export the result as a PNG at the original image dimensions.
- Keep the input photo on your device; the app does not upload it to an inference server.

## How it works

1. The app loads the ONNX model with the WebAssembly execution provider.
2. It resizes the image so its longest side is at most 384 pixels for inference.
3. The model output is converted into an estimated gain map, resized to the original dimensions, and applied to the source photo.
4. The intensity control blends the enhanced result with the original.
5. The browser creates the downloadable PNG locally.

Processing time depends on the image size, browser, and device.

## Run locally

You need a modern browser and Python 3 for a small local web server.

1. Clone or download this repository.
2. In the repository folder, start the server:

~~~bash
python -m http.server 8000
~~~

On Windows, you can also use:

~~~powershell
py -m http.server 8000
~~~

3. Open [http://localhost:8000](http://localhost:8000).
4. Choose a low-light photo and select **Enhance image**.
5. Use **Original**, **Enhanced**, or **Compare** to inspect the result, then select **Export PNG**.

Keep index.html and zero_dce_v2.onnx in the same folder. ONNX Runtime Web is loaded from jsDelivr, so the first page load needs an internet connection. Serving the page over HTTP also avoids browser restrictions that can affect model loading from a file:// URL.

## Repository contents

| File | Description |
| --- | --- |
| index.html | User interface and browser-side ONNX inference |
| zero_dce_v2.onnx | ONNX model used by the web app |
| Zero_DCE_Low_Light_Enhancement.ipynb | Training and evaluation notebook |
| training_loss_curve.png | Training loss plot |
| lol_comparison_results_final.png | Saved comparison results |
| LICENSE | Repository license |

## Model and runtime

The app uses the Zero-DCE ONNX model and ONNX Runtime Web 1.19.2 with the WASM execution provider. No Python inference environment, GPU, API server, or account is required to use the hosted app.

## Scope

This project currently focuses on single-image enhancement in the browser. It does not provide batch or video processing, user accounts, a server API, or an in-app model-training workflow. Training and evaluation material is available in the notebook and saved artifacts listed above.

## Troubleshooting

- **The model does not load:** Confirm zero_dce_v2.onnx is beside index.html and that the browser can reach jsDelivr.
- **The page opens but inference does not start:** Use the local HTTP server steps above instead of opening index.html directly.
- **Inference feels slow:** Processing speed varies by device and browser. The app uses a reduced-size image for the model pass.
- **The result looks too bright:** Lower the intensity control after enhancement.

## License

See [LICENSE](LICENSE) for the repository license.