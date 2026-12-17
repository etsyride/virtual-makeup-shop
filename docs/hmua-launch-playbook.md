# HMUA Booking App: Philippine launch playbook

Written 2026-12-17. A step-by-step plan for building and launching the separate HMUA booking app in the Philippines.
It goes with the business plan in [hmua-booking-plan.md](hmua-booking-plan.md).
Prices, fees and legal steps below are planning estimates: confirm current requirements with DTI, BIR, your LGU, the NPC and an accountant or lawyer.

## The big picture (about 6 months)

| When | Stage | Goal | Decision at the end |
|---|---|---|---|
| Weeks 1–2 | Foundations | Name, business registration started, accounts | — |
| Weeks 1–6 | Validate (concierge) | Prove clients book and artists show up, matched by hand | Go / no-go to build |
| Weeks 7–14 | Build the MVP | Working Android app (iPhone right after) | Ready for beta |
| Weeks 15–16 | Closed beta | 10 artists + 30 clients test real bookings | Fix and launch |
| Months 4–6 | Launch in one city | 30+ artists, steady weekly bookings | Expand or adjust |

## Stage 1: Foundations (weeks 1–2)

1. **Choose a name.** Short, easy to say in Taglish, works as a web address and social handle. Check:
   - IPOPHL trademark search (free online), and file a trademark when ready;
   - DTI business name availability;
   - Facebook, Instagram, TikTok handles and a domain (.ph or .com).
2. **Register the business** (sole proprietorship is cheapest to start; switch to a corporation with SEC when you take investors or partners):
   - **DTI** business name registration (online, fee depends on scope: barangay to national);
   - **Barangay clearance** and **Mayor's / business permit** from your city or municipality;
   - **BIR** registration (Certificate of Registration, books of accounts, invoices) — ask an accountant whether to choose the 8% income tax option.
3. **Money accounts:** a business bank account and a business GCash/Maya account.
4. **Payments provider:** apply to **PayMongo** or **Xendit** (they handle GCash, Maya and cards; they need your DTI and BIR papers).
5. **Data privacy:** write a privacy notice, name yourself as Data Protection Officer, and check with the **National Privacy Commission** rules whether you must register (you will handle IDs and addresses, so treat data carefully).
6. **Accounts for the app:** Google account for Google Play ($25 once), Apple Developer ($99 / year, can wait until iPhone launch), Supabase (free to start), a project email.

## Stage 2: Validate with a concierge test (weeks 1–6)

Before building, run the service by hand. It costs almost nothing and proves people will book.

### Talk to people (weeks 1–2)
- **15 artists** (makeup and hair): How do you get clients now? How much do you charge? What goes wrong (no-shows, haggling, late payments, scams)? Would you pay 10–15% for guaranteed, prepaid bookings?
- **20 clients:** When did you last book an HMUA? How did you find them? What worried you? How much did you pay, and would you pay a deposit in an app?

### Recruit founding artists (weeks 2–4)
- **Where:** HMUA Facebook groups (where you already posted), Instagram and TikTok (#hmuaph, #makeupartistph), beauty and cosmetology schools, TESDA beauty-care graduates, small salons.
- **Offer:** "Founding Artist" badge, **0% commission for the first 3 months**, free profile photos/portfolio help, top placement at launch.
- **Collect** with a simple form: name, city, services, prices, home service yes/no, travel areas, portfolio link, government ID (PhilSys, driver's license, UMID or passport).
- **Target:** 20–30 artists in **one city** (choose where you live; Metro Manila cities like Quezon City or Manila, or Cebu or Davao).

### Run concierge bookings (weeks 3–6)
- A simple booking-request page (I can build it, also as a "Book an artist for this look" button in Virtual Makeup & Shop).
- You match each request to 2–3 artists via Messenger/Viber, the client picks, pays a deposit by GCash to the business account, you confirm, and after the service you pay the artist minus commission.
- Track everything in a spreadsheet: request, artist, price, deposit, completed, rating, would rebook.

### Go / no-go checklist (end of week 6)
- At least **30 booking requests** and **15 completed bookings**.
- At least **20 active artists** who replied quickly and showed up.
- Clients accept paying a **deposit**; artists accept the **commission**.
- If not: adjust (price, city, service type, e.g. focus on bridal or debut) and run 4 more weeks before building.

## Stage 3: Build the MVP (weeks 7–14)

Low-cost approach: one web app wrapped for Android and iPhone (Capacitor), Supabase backend, PayMongo/Xendit payments. Android first.

| Weeks | What gets built |
|---|---|
| 7–8 | Phone-number login (OTP), client and artist accounts, artist onboarding with ID and portfolio upload |
| 9–10 | Search by city/area, service, date and price; artist profiles; services and prices; availability calendar |
| 11–12 | Request to book, deposit payment (GCash/Maya/card), booking statuses, reminders, chat |
| 13 | Reviews, cancellations and refunds by policy, admin page (verify artists, refunds, payouts) |
| 14 | Testing, privacy policy and terms pages, in-app account deletion (both app stores require it), store listings |

**What you provide:** the app name and logo, the store and payments accounts, the policies (cancellation, deposits, commission), the first artists' data, and testing on your phone.

**App store notes:** booking real-world services can use your own payment provider (no Apple/Google in-app purchase cut for services done outside the app). Both stores need a privacy policy link and account deletion. Google Play needs a closed test with testers before public release for new personal developer accounts; Apple uses TestFlight. Allow 1–2 weeks for reviews.

## Stage 4: Closed beta (weeks 15–16)
- 10 founding artists and 30 invited clients use the real app for real bookings.
- Watch every booking; fix problems daily; collect feedback.
- Prepare launch content: artist reveal videos, before-and-after posts, how-to-book video.

## Stage 5: Launch in one city (months 4–6)

### Marketing that works in the Philippines
- **Facebook groups:** wedding planning, debut, prom and graduation groups; mom and barkada groups; community buy-and-sell groups (follow each group's rules).
- **TikTok and Reels:** artists' transformations booked through the app, tagged with the app.
- **Partnerships:** event coordinators, wedding and debut venues, photographers and photo studios, schools for graduation and prom seasons.
- **Events:** wedding expos and bazaars with a booking QR code.
- **Promos:** first-booking discount (₱100–₱200 off, paid by you), referral rewards for clients and artists.
- **Seasons to plan for:** wedding season, prom (around February), graduation (March–April), Christmas parties and New Year (December).

### Operations
- **Support:** Messenger page with set hours; reply within an hour during the day.
- **Artist verification:** valid ID, selfie check, portfolio review; NBI clearance encouraged for home service (a trust badge).
- **Payouts:** weekly to GCash or bank, with a payout report for each artist.
- **Disputes:** clear policies, photos before and after, deposits held until the service is done.
- **Weather and traffic:** a typhoon / force-majeure rule (free reschedule when a storm signal is raised), and travel-time buffers between bookings.

### Targets by month 6
- 30–50 active artists in the city, at least 4.5 average rating.
- 50+ completed bookings a month and growing.
- At least 25% of clients book again within 3 months.
- Then decide: start commission, add a second city, or add bridal packages.

## Budget estimate (lean)

| Item | Estimate |
|---|---|
| DTI, barangay, Mayor's permit, BIR setup | about ₱3,000–₱15,000 (depends on your LGU) |
| Trademark filing (IPOPHL) | a few thousand pesos per class |
| Google Play / Apple Developer | $25 once / $99 per year |
| Supabase, domain, email | ₱0–₱2,000 / month at the start |
| Payment fees | about 2–4% per transaction (check PayMongo/Xendit rates) |
| Marketing and promos (first 3 months) | ₱15,000–₱50,000 |
| Development | built together with Claude; budget extra if you hire a freelancer for testing or design |

## Your weekly routine (during validation and launch)
- Monday: review last week's numbers (requests, bookings, ratings, problems).
- Daily: answer messages, match or confirm bookings, check new artist sign-ups.
- 3–5 social posts a week, one partnership outreach a week.
- Friday: pay artists, collect feedback, plan fixes.

## What Claude can do for you
1. Build the concierge booking-request page and the "Book an artist for this look" button (Stage 2).
2. Prepare the artist sign-up form, interview questions and tracking spreadsheet.
3. Draft the privacy notice, terms and booking policies for a lawyer to review.
4. Build the MVP app (Stage 3) and the store listings.
