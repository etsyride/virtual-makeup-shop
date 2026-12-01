# Virtual Makeup & Shop

Try on makeup on a photo or live with your camera, then buy every product used in the look.

- Live try-on (AR) with the front camera, or upload / take a photo
- Lipstick and lip liner (with overlining), blush, eyeshadow, eyeliner, eyelash extensions, brows, contour & highlight, color contacts, freckles & glitter, hair color, earrings and accessories
- **My Colors**: skin tone, undertone, eye and hair color, seasonal palette, and "Suits you" badges on every shade (white balance corrected using the whites of the eyes)
- **Face shape guide**: glasses, earrings, contour placement and hairstyle ideas for your shape
- **Match my outfit**: makeup colors that go with your clothes
- **Compare looks** side by side, and swipe across the photo to try the next shade
- **Step-by-step tutorials** drawn on your own face
- **Reveal videos** (before → after) and live video clips for TikTok / Reels
- **Share a look by link** so friends can try it on their own face
- **Surprise Me** random look spinner (currently hidden), a 6-question **Style Quiz** with a beauty persona, and a **Look of the Day**
- **Occasion looks** (everyday, interview, wedding guest, graduation, date night, festival)
- **My Makeup Bag**: mark what you own, build looks from it, skip it at checkout
- Lively design: screen transitions, sparkle and confetti moments, animated welcome, tap feedback and vibration (with an on/off switch; follows the phone's Reduce Motion setting)
- Lighting preview (daylight, office, golden hour, evening, flash)
- "Buy all used products" → cart → checkout → order confirmation (demo store, no payment taken)

Open the app: https://etsyride.github.io/virtual-makeup-shop/

Face tracking: [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) (Apache 2.0), with [face-api](https://github.com/vladmandic/face-api) (MIT) as a fallback. Hair detection: MediaPipe hair segmenter (Apache 2.0). All processing happens on the device.
