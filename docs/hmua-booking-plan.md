# HMUA Booking Marketplace: business and product plan

Status: **parked**, saved on 2026-12-13, updated 2026-12-17. Figures are planning assumptions to validate, not quotes.

**Decisions:** a **separate app**, focused only on booking between HMUAs and clients · makeup artists **and** hairstylists · **home service and salon** bookings · **Android and iPhone** app · **low-cost MVP**.

### Separate app (decided 2026-12-17)
The booking marketplace is its own app with its own name, separate from Virtual Makeup & Shop.
- **Why:** each app stays simple and does one job well; the booking app can speak to artists as a business tool; an issue in one app (payments, reviews) does not affect the other; each can be marketed to its own audience.
- **What it means:** its own repository, store listings, branding and accounts. It does not include makeup try-on.
- **The two apps stay connected:** Virtual Makeup & Shop gets a "Book an artist for this look" button that opens the booking app (or its website) with the saved look attached as a link, and artists can share their profile link in the try-on app later. This is a cross-promotion, not shared code.
- **Shared later, if useful:** the same login provider and the look-link format, so a client's saved look opens in both apps.

## 1. The concept
"Find, compare and book a trusted hair and makeup artist (HMUA), at home or at a salon." A dedicated booking app for clients and artists. Clients who used Virtual Makeup & Shop can attach their virtual look as the reference.

**Our edge over Facebook groups and Instagram DMs:**
- An optional virtual look (from Virtual Makeup & Shop) or reference photos as the brief: no more "I want something natural" misunderstandings.
- Verified artists, real reviews from real bookings, clear prices.
- Deposits protected by the app, with cancellation and no-show rules.
- One place to compare, chat, pay and rebook.

## 2. Business model

### Customers (two sides)
| Side | Who | What they get |
|---|---|---|
| Clients | Women 18–40 booking for events (weddings, debuts, graduations, proms, photoshoots, parties) and everyday glam | Easy discovery, trusted artists, transparent prices, look-based brief, payment protection |
| Pros | Freelance MUAs, hairstylists, HMUA teams, small salons | A steady flow of bookings, booking/calendar tools, deposit protection, reviews, a portfolio page |

### Service types
- **Home service:** the artist travels to the client; a travel fee by zone.
- **Salon / studio:** the client goes to the artist's place.
- **Packages:** bridal (with trial), entourage, debut, graduation, photoshoot.

### How money flows
1. The client pays a **deposit** in the app (e.g. 20–30% for normal bookings, 50% for bridal).
2. The artist confirms; the deposit is held.
3. After the service, the balance is paid in the app (or in cash at first, with commission taken from the deposit).
4. The platform keeps its **commission**; the artist is paid out weekly.

## 3. Revenue strategy

| Stream | When | How | Example |
|---|---|---|---|
| **Booking commission** (main) | From launch, after a free period | % of each booking, paid by the artist | 10–15% (0% for the first 3 months to attract artists) |
| **Client booking fee** | After traction | Small fixed fee per booking | ₱29–₱49 |
| **Artist Pro plan** | Month 4+ | More portfolio space, calendar sync, analytics, priority listing | ₱299–₱499 / month |
| **Featured listings** | Month 4+ | Top of search for an area or date | ₱99–₱299 / week |
| **Product affiliate** | Already built | "Products your artist used": Shopee/Lazada links after the booking | 5–12% of product sales |
| **Salon software (B2B)** | Year 2 | Booking tools for salons with several stylists | ₱999+ / month |

### Example unit economics (to validate)
- Average booking: ₱2,500 (everyday/event); bridal ₱10,000–₱25,000.
- Commission 12% of ₱2,500 = ₱300; payment fees about ₱60–₱90 → **about ₱210–₱240 net per booking**.
- 500 bookings a month ≈ **₱105,000–₱120,000 net** before marketing and staff.
- A few bridal bookings a month raise this a lot.

### Keeping bookings on the app (leakage)
Marketplaces lose money when clients and artists move to cash and DMs. Reduce it with value, not just rules:
- Reviews and ratings only from app bookings.
- Deposits and no-show protection only for app bookings.
- Contact details shared only after a deposit is paid.
- A low commission and the free starter period.
- Artist tools (calendar, reminders, client history) that make the app worth it.

## 4. App structure

### Client side
1. **Home:** search bar (service, date, area), categories (Makeup, Hair, HMUA package, Bridal), featured artists near you.
2. **Search results:** filters for service, date and time, home or salon, area, price range, rating, specialties (bridal, Korean look, mature skin, etc.).
3. **Artist profile:** photos and portfolio, services with prices, travel fee by area, availability calendar, reviews, response time, verified badge.
4. **Booking flow:** choose service and add-ons → date and time → home address or salon → add reference photos or a Virtual Makeup & Shop look link, and notes → pay deposit → booking request.
5. **My bookings:** upcoming, past, status, reschedule or cancel by policy.
6. **Chat:** with the artist, per booking.
7. **Review:** stars, photos and text after a completed booking.
8. **Profile:** saved artists, payment methods, addresses.

### Artist side (same app, "Pro mode")
1. **Onboarding and verification:** ID, selfie check, portfolio (at least 6 photos), services, areas served, payout account (GCash or bank).
2. **Profile and services:** prices, durations, add-ons, packages, travel fees.
3. **Calendar and availability:** working hours, blocked dates, buffer time for travel.
4. **Booking requests:** accept or decline within a set time; see the client's virtual look.
5. **Chat, reminders and client notes.**
6. **Earnings:** completed bookings, commission, upcoming payouts.

### Admin (web dashboard)
Verify artists, manage bookings and disputes, refunds, payouts, featured listings, promo codes and reports.

### Booking status flow
Requested → Accepted (or Declined/Expired) → Deposit paid = Confirmed → Completed → Reviewed.
Side paths: Cancelled by client, Cancelled by artist, No-show, Disputed.

### Main data
Users · Artist profiles · Services · Availability · Bookings · Payments · Payouts · Reviews · Messages · Saved looks.

## 5. Policies (draft)
- **Client cancellation:** full refund 72+ hours before; 50% of deposit 24–72 hours; no refund under 24 hours.
- **Artist cancellation:** full refund to the client plus a credit; repeated cancellations lower ranking or suspend.
- **No-show:** the artist keeps the deposit; the client gets a strike.
- **Home-service safety:** verified IDs on both sides for home bookings, booking details shared in the app, an emergency contact and a report button.

## 6. Low-cost tech plan
| Part | MVP choice | Why |
|---|---|---|
| Apps | A new web app wrapped as Android and iPhone apps with **Capacitor** (same approach and design style as Virtual Makeup & Shop) | One codebase for both phones; low cost; reuses our know-how, not the makeup code |
| Backend | **Supabase** (database, phone-number login, file storage for portfolios, realtime chat) | Free tier to start, then about $25 / month |
| Payments | **PayMongo** or **Xendit** (GCash, Maya, cards) | Licensed Philippine payment providers; we never touch card data |
| Payouts | Weekly manual payouts to GCash/bank at first | No complex automation until volume needs it |
| Notifications | Firebase Cloud Messaging | Free push notifications |
| Maps | Not at first: areas from a list (city / barangay) | Avoids map API costs |
| Admin | Supabase dashboard + a simple admin page | No separate admin app needed |

**Rough fixed costs at launch:** Google Play $25 once, Apple Developer $99 / year, Supabase free → $25 / month, domain about ₱700 / year. Payment fees per transaction. Development is the main cost.

## 7. Development roadmap

### Phase 0: validate (weeks 1–4, almost free)
- Interview 15 artists and 20 clients: prices, how they book now, biggest problems.
- Recruit 20–30 artists in **one city** (e.g. Quezon City or your home city).
- **Concierge test:** a simple booking-request page (or a "Book an artist for this look" button in Virtual Makeup & Shop that opens it); you match clients with artists by hand through Messenger/Viber. Count requests and completed bookings.
- Choose the booking app's name and check that it is free as a trademark (IPOPHL) and as app-store and social handles.
- Register the business (DTI or SEC), BIR, and prepare a privacy notice (Data Privacy Act).

### Phase 1: MVP (weeks 5–12)
- Accounts with phone OTP, client and Pro modes.
- Artist onboarding, verification by hand, profiles, services, areas.
- Search and filters, artist profiles, reviews.
- **Request to book** (artist accepts) with deposit payment.
- Booking chat, reminders, my bookings, cancellations.
- Admin: verify artists, bookings, refunds, payouts.
- Link from Virtual Makeup & Shop: "Book an artist for this look" opens the booking app with the look attached.
- **Android first**, then iPhone (App Store review takes longer).

### Phase 2: launch one city (months 3–4)
- Launch with the recruited artists, 0% commission for 3 months.
- Marketing: artist reveal videos, TikTok/Reels, wedding and debut Facebook groups, school graduation season.
- Track the numbers below every week.

### Phase 3: grow (months 4–9)
- Commission starts; Artist Pro plan and featured listings.
- Instant booking for trusted artists, packages (bridal with trial, entourage).
- Calendar sync, automatic payouts, maps and travel distance.
- Rebook and referral rewards.

### Phase 4: scale (months 9–18)
- New cities; salon accounts with several stylists; B2B salon tools.
- Smart matching: suggest artists whose portfolio matches the client's virtual look.

## 8. Numbers to track
- Supply: active artists, verified artists, response time, acceptance rate.
- Demand: searches, booking requests, request-to-booking conversion.
- Quality: completion rate, cancellations, average rating, disputes.
- Money: bookings per week, average booking value, take rate, payment fees.
- Health: repeat booking rate, leakage reports, cost to get a client and an artist.

## 9. Main risks and how to handle them
| Risk | Plan |
|---|---|
| Chicken-and-egg (no artists, no clients) | Start with artists in one city; concierge bookings; free period |
| Leakage to cash/DMs | Deposit protection, reviews only in-app, low commission, artist tools |
| Safety on home service | ID verification, in-app details, report button, ratings |
| Quality and disputes | Portfolio review before approval, clear policies, deposit holds |
| Regulations | Licensed payment provider, business registration, BIR receipts, Data Privacy Act compliance, clear terms that artists are independent professionals |
| Seasonality (wedding/graduation peaks) | Everyday glam, photoshoot and corporate event packages |

## 10. Next steps
1. Interview artists and clients (Phase 0).
2. Pick a name for the booking app; add a "Book an artist for this look" interest button to Virtual Makeup & Shop that opens a simple request form, to measure demand.
3. Recruit the first 20–30 artists in one city.
4. Then build the Phase 1 MVP.
