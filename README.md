# AI Virtual Studio

A free-first, browser-based photography and filmmaking workspace.

## Working browser features
- Responsive desktop and mobile interface.
- Live camera preview (HTTPS or localhost and browser permission required).
- Photo capture from the camera.
- Browser video recording with microphone when permission is available; silent recording fallback.
- Upload and preview image and video files.
- Photo looks, brightness, contrast and saturation controls.
- Rotate and flip photo framing.
- Export edited photos locally as PNG.
- Camera, photo edits and recording are processed in the browser; this build does not upload media.

## Not yet implemented
The following are product goals, not working features yet:
- AI-generated or replaced backgrounds and locations.
- Realistic wardrobe, makeup, hairstyle and prop transformations.
- Face/identity-preserving generative editing.
- Long-form AI video transformations, tracking and temporal consistency.
- Guaranteed native 4K output.

These capabilities require an AI inference backend, suitable model licenses, GPU capacity, storage, job processing and quality testing. Upscaling is not equivalent to native 4K detail. No unlimited free GPU rendering is promised.

## Architecture direction
- Frontend: static HTML, CSS and JavaScript.
- Capture: MediaDevices / WebRTC and MediaRecorder.
- Future segmentation: MediaPipe or another suitable model.
- Future media pipeline: FFmpeg/WebCodecs and queued GPU workers.
- Future backend: Firebase Authentication, Firestore, Storage and private job records.
- Keep API keys and service credentials out of browser files.

## Deployment
A GitHub Actions workflow in `.github/workflows/deploy-pages.yml` deploys the static site to GitHub Pages on pushes to `main`. Check the Actions tab for the first deployment result and the repository Pages settings for the published URL.

## Run locally
Open `index.html` through a local development server. Camera access generally requires HTTPS or localhost.
