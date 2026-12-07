# <BUSINESS NAME> — Setup & Purchase Log

Private log for the <BUSINESS NAME> website, domain, email, and tools.

> ⚠️ **Never store passwords, OTPs, or full card numbers here.** Keep secrets in a
> password manager. This log is only for *what* was set up, *where*, *when*, cost,
> and renewal dates.

Last updated: <YYYY-MM-DD>

---

## 1. Decisions

| Item | Decision |
|---|---|
| Domain | `<yourdomain.com>` |
| Registrar | Namecheap |
| Website hosting | Netlify (free) |
| DNS management | Namecheap Advanced DNS |
| Business email | Zoho Mail — Forever Free |
| Appointment booking | Zoho Calendar / Cal.com |
| Local discovery | Google Business Profile |

---

## 2. Purchase & subscription log

| Date | Item | Provider | Cost | Billing cycle | Renews on | Notes |
|---|---|---|---|---|---|---|
|  | Domain: `<yourdomain.com>` | Namecheap |  |  |  | WHOIS privacy ON |
|  | Website hosting | Netlify | 0 | Free | — |  |
|  | Business email | Zoho Mail | 0 | Free | — | Forever Free plan |

---

## 3. Accounts & where things live

| Service | Login (email/username) | URL | Notes |
|---|---|---|---|
| Namecheap | `<username>` | namecheap.com | Registrar + DNS |
| Netlify | `<email>` | app.netlify.com | Site: `<site>.netlify.app` |
| Zoho Mail (account login) | `<email>` | mail.zoho.com | Super Admin: `<admin@yourdomain.com>` |
| — Mailbox 1 | `contact@<yourdomain.com>` | mail.zoho.com | Front desk / public address |
| — Mailbox 2 | `<owner>@<yourdomain.com>` | mail.zoho.com | Owner |
| Google Search Console | `<email>` | search.google.com/search-console | Domain property, DNS TXT verified |
| Google Business Profile | `<email>` | business.google.com | Status: |
| Cal.com | `<business email>` | cal.com/`<username>` | Event types: |
| WhatsApp Business | `<phone>` | wa.me/`<number>` | On business phone |
| Analytics (optional) | `<email>` |  |  |

(Passwords: stored in password manager — NOT here.)

---

## 3b. DNS records (Namecheap → Advanced DNS)

| Type | Host | Value | Purpose |
|---|---|---|---|
| A | @ | 75.2.60.5 | Apex → Netlify (confirm current IP in Netlify docs) |
| CNAME | www | `<site>.netlify.app` | www → Netlify |
| TXT | @ | `google-site-verification=<...>` | Search Console verification |
| TXT | @ | `zoho-verification=<...>.zmverify.zoho.com` | Zoho domain verification |
| TXT | @ | `v=spf1 include:zoho.com ~all` | SPF (only ONE SPF record allowed) |
| TXT | zmail._domainkey | `v=DKIM1; k=rsa; p=<...>` | DKIM (copy from Zoho) |
| TXT | _dmarc | `v=DMARC1; p=none; rua=mailto:contact@<yourdomain.com>` | DMARC |
| MX | @ | mx.zoho.com (10) | Set via "Mail Settings → Custom MX" |
| MX | @ | mx2.zoho.com (20) |  |
| MX | @ | mx3.zoho.com (30/50) |  |

_Use the Zoho datacenter shown in your Zoho console (e.g., `zoho.com` vs `zoho.in`)._

---

## 4. Setup checklist

- [ ] Content gathered: bio, services, prices, photos, logo, hours, map link
- [ ] Buy domain (WHOIS privacy on)
- [ ] Website built from `starter-site/` (WhatsApp number, estimator, map, schema, favicon, OG image)
- [ ] Privacy page filled in
- [ ] Deploy website to Netlify
- [ ] Point domain to Netlify (A + CNAME), confirm HTTPS 🔒
- [ ] Update site URLs (canonical / OG / sitemap / robots) to the real domain
- [ ] Zoho Mail: verify domain, create mailboxes, add MX + SPF + DKIM + DMARC
- [ ] Test send/receive; mark first emails "Not spam"
- [ ] Google Search Console: verify domain, submit sitemap
- [ ] Google Business Profile: create, verify, add phone + website + hours + photos
- [ ] GBP opening date set to the real (past) date so reviews are enabled
- [ ] Collect first 5–10 genuine reviews
- [ ] Cal.com: account (business email), calendar connected, availability, event types, booking questions
- [ ] Cal.com link added to website embed + Google Business Profile booking link
- [ ] Test booking made and cancelled
- [ ] Pre-launch checklist passed (WEBSITE-BUILD-GUIDE §12)
- [ ] WhatsApp Business set up (profile, greeting, away message, quick replies)
- [ ] Listed on Bing Places, Apple Business Connect, local/industry directories
- [ ] Front-desk handover doc written and shared
- [ ] Real content: photos, team, testimonials, registration numbers

---

## 5. Key business info

| Field | Value |
|---|---|
| Business name |  |
| Owner / lead |  |
| Address |  |
| Phone / WhatsApp |  |
| Landline |  |
| Google Maps link |  |
| Map coordinates |  |
| Hours |  |
| Public email | contact@<yourdomain.com> |
| Live site | https://<yourdomain.com> |
| Google review link |  |

---

## 6. Renewal reminders

- Domain: `<date>` (set a reminder 2 weeks before)
- Anything paid: `<date>`

---

## 7. Handover plan

If the setup was done using someone's personal account (e.g., a personal Gmail as the Zoho
login), plan to move ownership to a business-owned address later:
- Zoho Admin → change Super Admin login to a business address → transfer Super Admin.
- Add the owner as a manager/owner on Google Business Profile and Search Console.
- Transfer the Netlify site / registrar account or add the owner as a team member.
