# Website Build Guide — from zero to a live site

You don't need to be a developer. A small business site is **one or two HTML pages**.
Start from [`starter-site/`](../starter-site/), edit the text, and deploy to Netlify.

## 1. Decide what the site must do

For a clinic or local service business, the site has three jobs:

1. **Build trust**: who you are, qualifications, photos, reviews.
2. **Answer questions**: services, rough prices, location, hours.
3. **Convert**: one tap to **book**, **WhatsApp**, **call**, or get **directions**.

Everything else is optional.

## 2. Gather content first (the slowest part)

| Content | Notes |
|---|---|
| Business name, tagline | One-line promise, e.g. "Gentle dental care in <City>" |
| Logo | PNG/SVG. A clean text logo is fine to start. |
| Owner/doctor bio | Qualifications, registration number, years of experience |
| Services list | 6–10 items, 1–2 lines each |
| Price ranges (optional) | "From ₹X" builds trust; check your professional council's advertising rules |
| Photos | Exterior (helps people find you), reception, treatment room, team. Real > stock. |
| Address, map link, coordinates | Copy the Google Maps share link; right-click the pin for lat/long |
| Phone, WhatsApp, email, hours | Use international format for links (e.g., `91XXXXXXXXXX`) |
| Reviews/testimonials | Only real ones, with permission |
| FAQs | Parking, payment methods, insurance, first-visit process |

## 3. Page structure (single page is fine)

```
Header / nav        → logo + Book button
Hero                → headline, subline, [Book] [WhatsApp] buttons
About               → owner photo + bio + credentials
Services            → cards
Prices / Estimator  → optional
Reviews             → 3–5 quotes + link to Google reviews
Booking             → Cal.com embed + WhatsApp form fallback
Contact             → address, map, hours, call/WhatsApp/email buttons
Footer              → name, address, phone, privacy link, ©
```

Add a second page only for a distinct audience (e.g., `/nri/` for overseas visitors with a
cost estimator in their currency).

## 4. Ways to build it

| Option | Good for | Cost |
|---|---|---|
| **Edit `starter-site/index.html`** (recommended) | Full control, fast, free hosting | Free |
| Ask an AI assistant (Copilot/ChatGPT) to restyle the starter | Custom look without coding | Free |
| Website builders (Wix, Squarespace, Hostinger builder) | Drag-and-drop | ~₹300–1,500/mo |
| WordPress | Blogs, lots of pages | Hosting + plugins |

Tips for editing: use **VS Code** (free), open the folder, edit text between tags, and
preview by double-clicking `index.html`.

## 5. Must-have features (all in the starter)

### Click-to-WhatsApp and click-to-call
```html
<a href="https://wa.me/91XXXXXXXXXX?text=Hi%2C%20I%27d%20like%20an%20appointment">WhatsApp us</a>
<a href="tel:+91XXXXXXXXXX">Call</a>
```
Use the number with country code, without `+`, spaces or a leading 0.

### WhatsApp booking form (no backend needed)
A form that opens WhatsApp with the patient's details already typed:
```js
const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(text)}`;
window.open(url, '_blank');
```

### Online booking calendar
Embed Cal.com — see [`CALCOM-GUIDE.md`](CALCOM-GUIDE.md).

### Map
Google Maps → your place → **Share → Embed a map** → paste the `<iframe>`. Also link the
"Directions" button to your Maps share link.

### Contact form (optional)
Netlify Forms: add `data-netlify="true"` and a `name` to a `<form>`. Submissions appear in
the Netlify dashboard and can be emailed to you (free tier has a monthly limit).

### Price / cost estimator (optional)
A small JS object of services → price ranges, checkboxes, and a total. The starter has a
simple version. Mark figures as **indicative**; final cost after consultation.

## 6. SEO basics (how Google understands your site)

- `<title>`: `Business Name, City | Main service` (≤ 60 chars).
- `<meta name="description">`: 1–2 sentences with city + services (≤ 155 chars).
- `<link rel="canonical" href="https://yourdomain.com/">`.
- Open Graph tags (`og:title`, `og:description`, `og:image` 1200×630) for nice
  WhatsApp/Facebook link previews.
- **Structured data (JSON-LD)**: `LocalBusiness` or a specific type (`Dentist`,
  `MedicalClinic`, `BeautySalon`, …) with name, address, geo, phone, hours. Test at
  https://search.google.com/test/rich-results
- `robots.txt` and `sitemap.xml` at the site root (templates in the starter).
- Use **one `<h1>`**, descriptive headings, and `alt` text on every image.
- Mention the city/area naturally in text ("dentist in <Area>, <City>").
- Keep the **name, address, phone (NAP)** identical on the website, Google Business
  Profile and directories.

## 7. Speed, mobile & accessibility

- Most visitors are on phones; test at different widths (browser DevTools → device toolbar).
- Compress photos (squoosh.app) to < 200 KB; use `loading="lazy"` on images below the fold.
- Run **PageSpeed Insights** (pagespeed.web.dev) and aim for 90+.
- Good colour contrast, buttons ≥ 44 px tall, readable font sizes (≥ 16 px).
- Add a favicon (`favicon.ico` / `favicon.png`) — generate one at realfavicongenerator.net.

## 8. Legal & trust

- **Privacy policy** page if you collect any data (forms, bookings, analytics). Free
  generators exist; keep it simple and honest.
- Health businesses: avoid guarantees ("painless", "100% success") and before/after
  claims your council doesn't allow. Show registration number.
- Only use photos you own or have licence to use.

## 9. Analytics (optional, free)

| Tool | Notes |
|---|---|
| Google Search Console | Search queries & indexing (already in setup) |
| Google Analytics 4 | Detailed; requires cookie/privacy notice |
| Cloudflare Web Analytics | Free, privacy-friendly, one script tag |
| Google Business Profile → Performance | Calls, direction requests, website clicks |

## 10. Version control & backups

- Keep the site in its **own Git repo** (private is fine) so every change is saved and
  reversible. Netlify can auto-deploy on every push.
- Or keep a dated zip of the folder before each change.

## 11. Deploy

```sh
npm install -g netlify-cli
netlify login
netlify deploy --dir=.          # preview URL — check it
netlify deploy --prod --dir=.   # go live
```
Or connect the Git repo in Netlify → **Add new site → Import from Git** (auto-deploys).

## 12. Pre-launch test checklist

- [ ] Every button works on a phone: Book, WhatsApp, Call, Directions, Email
- [ ] Booking test: make a real test booking in Cal.com, then cancel it
- [ ] WhatsApp form opens with the right number and message
- [ ] Map shows the correct pin
- [ ] No placeholder text left (`<...>`, "Lorem ipsum", "TODO")
- [ ] Spelling, phone numbers and hours double-checked
- [ ] HTTPS padlock on both `yourdomain.com` and `www.yourdomain.com`
- [ ] Link preview looks right when pasted in WhatsApp
- [ ] Rich Results test passes; sitemap submitted in Search Console
- [ ] PageSpeed mobile score acceptable
