# Small Business / Clinic Launch Kit

A reusable, step-by-step kit for getting a small business (clinic, shop, studio) online —
domain, website, business email, Google listing, appointments and reminders — **cheaply
(mostly free)** and without prior website experience.

Built from a real launch of a dental clinic in India. All personal details have been
removed; replace every `<PLACEHOLDER>` with your own.

## What's inside

| File | Use it for |
|---|---|
| [`docs/SETUP-GUIDE.md`](docs/SETUP-GUIDE.md) | **Start here.** Accounts & infrastructure in order: domain, hosting, DNS, email, Google, reviews, bookings. |
| [`docs/WEBSITE-BUILD-GUIDE.md`](docs/WEBSITE-BUILD-GUIDE.md) | Planning content, page structure, WhatsApp/booking/map/estimator features, SEO, speed, legal, analytics, deploy, pre-launch tests. |
| [`starter-site/`](starter-site/) | Ready-to-edit one-page website (mobile-friendly) with WhatsApp booking form, Cal.com embed, cost estimator, map, SEO/schema, `robots.txt`, `sitemap.xml`, privacy page. |
| [`docs/CALCOM-GUIDE.md`](docs/CALCOM-GUIDE.md) | Cal.com end to end: account, calendar sync, availability, event types, reminders, embed, Google "Book" button, testing. |
| [`docs/LAUNCH-AND-GROWTH.md`](docs/LAUNCH-AND-GROWTH.md) | After launch: WhatsApp Business, completing Google profile, reviews, directories, social, QR codes, metrics, maintenance. |
| [`docs/FRONT-DESK-GUIDE.md`](docs/FRONT-DESK-GUIDE.md) | Handover guide for the owner/receptionist: email login, booking, WhatsApp templates. |
| [`TRACKER.md`](TRACKER.md) | Your private setup & purchase log (accounts, DNS, costs, renewals). Fill it in as you go. |

## How to use

1. Click **"Use this template"** on GitHub → create **your own private repo**.
2. Follow the roadmap below; record everything in `TRACKER.md` as you go.
3. When ready to hand over to staff, copy `docs/FRONT-DESK-GUIDE.md` into a Google Doc and fill it in.

## End-to-end roadmap (≈ 1–3 weeks)

| Phase | Do | Guide |
|---|---|---|
| 1. Plan (day 1–3) | Pick name & domain, gather content/photos/prices | WEBSITE-BUILD-GUIDE §1–3 |
| 2. Buy & host (day 1) | Buy domain, create Netlify site | SETUP-GUIDE §1–3 |
| 3. Build (day 2–7) | Edit `starter-site/`, set WhatsApp number, estimator, map | WEBSITE-BUILD-GUIDE §4–9 |
| 4. Email (day 2) | Zoho Mail free + MX/SPF/DKIM/DMARC | SETUP-GUIDE §4 |
| 5. Booking (day 3) | Cal.com account, event types, embed link in site | CALCOM-GUIDE |
| 6. Launch (day 7) | Deploy, run pre-launch tests | WEBSITE-BUILD-GUIDE §11–12 |
| 7. Get found (day 7+) | Search Console, Google Business Profile (verification can take days) | SETUP-GUIDE §5–6 |
| 8. Grow (ongoing) | Reviews, WhatsApp Business, directories, social | LAUNCH-AND-GROWTH |
| 9. Hand over | Front-desk guide, move accounts to business emails | FRONT-DESK-GUIDE, TRACKER §7 |

Tip: start Google Business Profile early — verification is the slowest step.

> ⚠️ **Never commit passwords, OTPs or card numbers.** Keep secrets in a password manager.
> Keep your copy of this repo **private** — it will contain account emails and business details.

## Recommended stack (and approximate cost)

| Need | Tool | Cost |
|---|---|---|
| Domain name | Namecheap (WHOIS privacy free) | ~$10–15/yr |
| Website hosting | Netlify (static site) | Free |
| DNS | Registrar DNS (e.g., Namecheap Advanced DNS) | Free |
| Business email | Zoho Mail **Forever Free** (up to 5 users, 5 GB each) | Free |
| Search visibility | Google Search Console | Free |
| Local listing / Maps | Google Business Profile | Free |
| Website template | `starter-site/` in this repo | Free |
| Online booking | Cal.com (free Individuals plan) | Free |
| Front-desk calendar | Zoho Calendar (included with Zoho Mail) | Free |
| Reminders | Calendar email invites (auto) + WhatsApp Business quick replies (manual) | Free |
| Later: automated WhatsApp | Zoho Bookings + WhatsApp API provider (AiSensy / Wati / Interakt) | ~₹1,000–2,500/mo |

Total to launch: **just the domain**.
