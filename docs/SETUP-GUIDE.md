# Setup Guide — step by step

Do these in order. Each step lists the gotchas that cost us time.

## 1. Pick and buy a domain

- Check availability on **namecheap.com**. If the exact name is taken, add the city
  (e.g., `<name><city>.com`) — clear and good for local search.
- Prefer `.com`. Turn on the free **WHOIS privacy**.
- Buying 2–3 years up front avoids surprise renewals.

## 2. Host the website (Netlify, free)

- Build the site first using [`WEBSITE-BUILD-GUIDE.md`](WEBSITE-BUILD-GUIDE.md) and the
  [`starter-site/`](../starter-site/) template.
- A static site (HTML/CSS/JS) is enough for most small businesses.
- Deploy: drag-and-drop the site folder at app.netlify.com, or `netlify deploy --prod --dir=.`
- In Netlify: **Domain management → Add custom domain** → `<yourdomain.com>`.

## 3. Point the domain to Netlify (Namecheap → Advanced DNS)

| Type | Host | Value |
|---|---|---|
| A | @ | 75.2.60.5 *(confirm in Netlify's current docs)* |
| CNAME | www | `<site>.netlify.app` |

- Delete Namecheap's default parking records (URL redirect / parking CNAME).
- HTTPS is issued automatically by Netlify once DNS resolves (minutes to a few hours).
- Check propagation: `dig +short <yourdomain.com>` and `dig +short www.<yourdomain.com>`.
- Update canonical/OG tags, `sitemap.xml` and `robots.txt` to the real domain.

## 4. Business email (Zoho Mail Forever Free)

- Sign up for the **Forever Free** plan (up to 5 users, 5 GB each). Look for it on the
  pricing page — the sign-up flow often pushes paid plans first.
- Free-plan limit: **webmail + Zoho Mail app only** (no IMAP/POP, so no Gmail/Outlook app).
- Add your domain **without** `www.`.
- Verify the domain with the TXT record Zoho gives you (Host `@`).
- Create mailboxes, e.g. `contact@` (front desk/public) and one per person.
- DNS for mail:
  - **MX** in Namecheap: *Mail Settings → Custom MX* (not in Host Records). Use the three
    Zoho servers with increasing priority.
  - **SPF**: `v=spf1 include:zoho.com ~all` — only **one** SPF record may exist.
  - **DKIM**: generate in Zoho Admin → Domains → Email configuration → DKIM; add TXT at
    `zmail._domainkey`.
  - **DMARC**: TXT at `_dmarc` → `v=DMARC1; p=none; rua=mailto:contact@<yourdomain.com>`.
- Click **Verify** in Zoho for each record.

**Gotchas**
- First emails from a new domain often land in **spam**. Normal. Fix: SPF+DKIM+DMARC,
  ask recipients to click "Not spam", reply back and forth, avoid "test" subject lines,
  and warm up over a couple of weeks.
- Signing in to Zoho with a personal Gmail and landing in `contact@` is expected — the
  Gmail is the *account login*, the mailbox is separate. Plan to move admin ownership to
  a business address later (see TRACKER §7).

## 5. Google Search Console

- Add a **Domain** property, verify via DNS TXT (Host `@`).
- Submit `https://<yourdomain.com>/sitemap.xml` and request indexing of key pages.

## 6. Google Business Profile (Maps listing)

- business.google.com → create → category (e.g., "Dental clinic") → address & map pin.
- Verify (video/phone/postcard). Once it shows "You manage this Business Profile", it's live.
- Add: **phone, website, hours, photos (5–10), services**. Skip the Ads credit offer unless
  you plan to advertise.

**Gotchas**
- When signed in as the manager, Google shows an admin view. Check the public view in an
  **incognito window**.
- If the listing says **"Opens <future date>"**, reviews are disabled and visibility is
  limited. If you're already operating, set the **opening date** to a past date
  (Edit profile → About → Opening date).
- Owners/managers **cannot review their own business**.
- Phone numbers shown with a leading `0` (e.g., `0984…`) are just India's domestic format.

## 7. Reviews

- Get the short review link from **"Ask for reviews"** in the profile.
- Share it on WhatsApp with genuine customers right after a visit.
- Space them out; ask for 1–2 real sentences. Never pay or offer discounts for reviews.
- Reviews from close family can be filtered by Google as conflicts of interest.

## 8. Appointments & reminders

- **Online self-booking:** Cal.com — full setup in [`CALCOM-GUIDE.md`](CALCOM-GUIDE.md).
  Add the Cal.com link to Google Business Profile so a **Book** button appears on Google.
- **Phone/walk-in bookings:** front desk uses the same calendar (below).

**Phase 1 (free, start here)**
1. Front desk logs into `contact@` → **Zoho Calendar** → New event:
   `Patient/Client Name — Service`, add their email as a guest, phone in notes.
2. Zoho emails the invite and reminders automatically.
3. Send WhatsApp confirmation + day-before reminder using **WhatsApp Business quick replies**
   (templates in `FRONT-DESK-GUIDE.md`).

**Phase 2 (when volume grows)**
- **Zoho Bookings** for self-booking from the website and Google profile.
- **Zoho Flow** + a WhatsApp Business API provider (AiSensy / Wati / Interakt) to send
  WhatsApp reminders automatically when an appointment is created.

## 9. After launch

See [`LAUNCH-AND-GROWTH.md`](LAUNCH-AND-GROWTH.md): WhatsApp Business, reviews, directories,
social, metrics and maintenance.

## 10. Handover

- Write the front-desk guide (template in `docs/`) as a Google Doc and share privately.
- Move ownership of accounts from personal emails to business ones (see TRACKER §7).
