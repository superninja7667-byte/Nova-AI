# Nova — AI workspace

Nova is a browser-based AI workspace with a Capacitor Android wrapper. Its on-device model runtime uses WebLLM and WebGPU; local inference does not require an AI inference API, but the first model download requires internet access and a compatible GPU.

## Website

The app source is bundled into `app/parts/` as a gzip/base64 payload. The root `index.html` unpacks it in modern browsers. This keeps the repository upload lightweight while leaving the full source available to the Android build.

GitHub Pages URL (after Pages is enabled for this repository):
https://superninja7667-byte.github.io/Nova-AI/

## Build an Android APK

1. Open **Actions → Build Nova APK**.
2. Run the workflow (it also runs automatically after updates to `main`).
3. When successful, open the run and download the **Nova-APK** artifact.
4. Extract `app-debug.apk` and install it on Android / Meta Quest using SideQuest, Meta Quest Developer Hub, or ADB.

The workflow decompresses the exact app source into Capacitor's `www` folder, creates the Android project, and builds the debug APK. The launcher icon is generated from the pixel-art hat in `assets/icon.png.b64`.

## Sonic / local model notes

- WebGPU must be available in the browser or Android WebView.
- The first model load downloads model weights and runtime resources.
- Model weights are managed by WebLLM and are not embedded in this repository.
- WebGPU support inside Quest's Android WebView has not yet been verified; use the HTTPS website in Quest Browser if the native wrapper does not expose WebGPU.

## Development

Edit the source payload and build workflow as needed. The APK workflow reads all `app/parts/part-*.b64` segments in lexical order.
