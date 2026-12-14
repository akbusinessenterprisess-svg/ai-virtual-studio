# AI Virtual Studio

A free-first, browser-based AI photography and filmmaking studio.

## Product direction
- Mobile and desktop responsive web app.
- Live camera preview and capture, plus post-production photo/video workflows.
- Preserve the subject's identity as a core quality requirement.
- Target 4K export where the selected model and processing hardware support native 4K; upscaling is not equivalent to native detail.
- Start with browser-native capture and editing foundations. Add AI generation workers as separate, replaceable services.

## Current MVP scope
1. Responsive studio interface.
2. Camera access and photo capture (browser permission required).
3. Photo/video upload preview.
4. Basic non-generative image adjustments and export.
5. Clear separation between available browser tools and future AI-powered transformations.

## Planned architecture
- Frontend: HTML/CSS/JavaScript initially; migrate to a component framework when justified.
- Capture: MediaDevices / WebRTC.
- Media processing: FFmpeg/WebCodecs where supported.
- Segmentation and tracking: MediaPipe or other suitable open models.
- Generative workflows: modular ComfyUI/API workers, selected after license and GPU-cost review.
- Backend later: Firebase Authentication, Firestore, Storage, and a job queue.

## Important limitations
The initial browser MVP does not claim to perform photorealistic AI outfit, location, makeup, hairstyle, prop, or long-video transformations. Those require dedicated models and compute. Free GPU capacity is limited; no unlimited free 4K rendering is promised.

## Run locally
Open `index.html` through a local development server. Camera access generally requires HTTPS or localhost.

## Deployment
The project can be deployed as a static site on GitHub Pages or Firebase Hosting. Do not put API keys or service credentials in frontend files.