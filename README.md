# Virtual Makeup & Shop

Try on makeup on a photo or live with your camera, then buy every product used in the look.

- Live try-on (AR) with the front camera, or upload / take a photo
- Lipstick, blush, eyeshadow, eyeliner and eyelash extensions, hair color, earrings and accessories
- Before/after compare, save, download and share
- "Buy all used products" → cart → checkout → order confirmation (demo store, no payment taken)

Open the app: https://etsyride.github.io/virtual-makeup-shop/

Face tracking: [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) (Apache 2.0), with [face-api](https://github.com/vladmandic/face-api) (MIT) as a fallback. Hair detection: MediaPipe hair segmenter (Apache 2.0). All processing happens on the device.
