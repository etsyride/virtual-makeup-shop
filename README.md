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
- **Shop this look**: every product has Buy buttons for Shopee and Lazada (affiliate links; TikTok Shop is switched off for now), plus a saved Shopping List

Open the app: https://etsyride.github.io/virtual-makeup-shop/

Face tracking: [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) (Apache 2.0), with [face-api](https://github.com/vladmandic/face-api) (MIT) as a fallback. Hair detection: MediaPipe hair segmenter (Apache 2.0). All processing happens on the device.

## Adding your affiliate links

All store links live in [`products.json`](products.json). Each entry is one product in the app:

```json
"lip|Matte|Rose Pink": {
  "app_product": "Matte Lipstick – Rose Pink",
  "brand": "Brand X",
  "name": "Velvet Lip 05 Rose",
  "price": "₱299",
  "shopee": "https://s.shopee.ph/your-affiliate-link",
  "lazada": "https://c.lazada.com.ph/your-affiliate-link",
  "tiktok": ""
}
```

- Paste the **affiliate link** you create in each store's affiliate dashboard. Links must start with `https://`.
- Leave a link empty and the app shows a **"Find on …"** button that searches the store for that shade instead (no commission).
- `brand`, `name` and `price` are optional and shown under the product.
- `country` (`ph`, `my`, `sg`, `id`, `th`, `vn`) picks which Shopee/Lazada site searches use.
- Edit the file on GitHub (pencil icon) and commit; the live app picks it up within a few minutes.

### Matching the try-on to the real product

Add the real product's color as a hex code and the try-on uses it instead of the app's built-in shade:

- `"hex": "#b0303a"` for lipstick, lip liner, blush, eyeliner, brows, hair color and contacts (one lipstick shade is shared by all finishes);
- `"hex"` (contour) and `"hex2"` (highlighter) for contour duos;
- `"hexes": ["#d18f84", "#ef7fa6", ...]` for an eyeshadow palette (up to 5 colors, in the app's order).

Invalid values are ignored.

The app shows an affiliate disclosure on the product and shopping-list screens. Track clicks and sales in each store's affiliate dashboard.


## Usage stats

Anonymous usage is counted with [GoatCounter](https://vmakeup.goatcounter.com) (no cookies, no personal data, photos never leave the phone). It runs on the public site only. Besides visits it counts actions such as `photo-ready`, `tool-lips`, `applied-lips`, `quiz-done`, `see-final-look`, `shop-this-look` and `buy-shopee-link` / `buy-shopee-search`. Add `?ref=name` to a shared link (for example `?ref=hmua-group1`) to see which post brought visitors.

## Future plans

- [Virtual Outfit](docs/virtual-outfit-plan.md): full-body avatar with your made-up face and outfits (parked).
- [HMUA Booking Marketplace](docs/hmua-booking-plan.md): a separate app for booking makeup artists and hairstylists, home service or salon, linked from this app (parked).
- [HMUA launch playbook](docs/hmua-launch-playbook.md): step-by-step plan to build and launch the booking app in the Philippines.
