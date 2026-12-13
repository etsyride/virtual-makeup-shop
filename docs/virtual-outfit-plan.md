# Virtual Outfit: feature plan (saved for later)

Status: **parked**. Saved on 2026-12-13 to pick up later.

## The idea
A "Virtual Outfit" feature: the user picks a full-body avatar, her made-up head from the Virtual Makeup Studio is placed on it, and she dresses it with gowns, dresses, shirts, polos, shorts, pants and shoes.

## Why it is worth doing
- A complete look in one place: makeup, hair, accessories and outfit. Fits the app's event focus (wedding guest, graduation, date night).
- Very shareable ("outfit of the day" images and videos).
- More affiliate income: clothes, shoes and bags on Shopee and Lazada.
- Builds on existing features: Match My Outfit, occasion looks, My Colors, reveal videos.

## Challenges
1. Putting a real head on an avatar body: lighting, angle, neck and skin tone must match or it looks like a sticker. The app already has face mesh, hair segmentation and skin tone (My Colors) to help.
2. Clothes need artwork for every body type and pose.
3. Photo-real try-on of real shop clothes needs a server-side AI model: costs money per image, takes 10–30 s, and photos leave the phone.

## Options

| | A. Fashion-illustration avatar (recommended first) | B. Realistic model photos | C. AI try-on of real products |
|---|---|---|---|
| Look | Illustrated body + her real made-up face | Realistic model body + her head | Photo-real, actual product |
| Outfits | Drawn in code (SVG/canvas), any color | One photo per outfit × body × pose | Any real product photo |
| Speed | Instant, offline | Instant | 10–30 s per image |
| Cost | Free to run | Many images to produce | Paid per image + server |
| Privacy | On-device | On-device | Photo sent to a server |
| Effort | Medium | High (assets) | High (server + API) |

## Recommended approach

### Phase 1: illustrated "Style Me" avatar (option A)
1. **Pick a body:** a few shapes (slim, average, curvy, plus-size); optionally male/female. Avatar skin tone auto-matched from My Colors.
2. **Her head on top:** cut out face + hair from the made-up photo (face mesh + hair mask), place on the avatar neck; pinch/drag to adjust size and position.
3. **Outfits by category:** gown, dress, top, shirt/polo, shorts, pants/skirt, shoes. About 6–8 styles per category, drawn parametrically so any color fits any body. Colors from her season palette with "★ Suits you" badges.
4. **Save, share, reveal video**, plus **"Shop this outfit"** buttons that search Shopee/Lazada (affiliate), e.g. "pink satin midi dress".

Build steps (testable one by one):
1. Avatar bodies + skin-tone matching
2. Head cut-out and placement
3. Outfit drawings and color system
4. Outfit screen, save/share/shop

### Phase 2: real-product try-on (option C), only if Phase 1 is popular
Use an AI virtual try-on service so she sees the actual Shopee/Lazada item on herself. Costs per image, so a candidate for a premium feature.

## Open questions to answer before starting
1. Women only, or men too (polo, shorts)?
2. Fashion-illustration style (recommended) or realistic from the start?
3. Should outfits link to Shopee/Lazada searches (affiliate)?
