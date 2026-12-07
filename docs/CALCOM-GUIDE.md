# Cal.com Guide — online booking

[Cal.com](https://cal.com) lets customers pick a free slot and book themselves. The
**free Individuals plan** covers a single owner/clinic: unlimited event types and bookings,
calendar sync, a website embed, automatic email/SMS confirmations and reminders,
cancel/reschedule links, booking questions, and Stripe/PayPal payments.

Paid **Teams** (~$12–16/user/month) adds: multiple staff with round-robin, removing
Cal.com branding, customised reminder text, routing forms, redirect after booking, and
recurring events. Check https://cal.com/pricing — features change.

## When to use Cal.com vs alternatives

| Option | Best for | Cost |
|---|---|---|
| **Cal.com** | Self-booking on your website, overseas/timezone customers, video consults | Free |
| Zoho Calendar (manual) | Front desk books calls/walk-ins | Free with Zoho Mail |
| Zoho Bookings | Already all-in on Zoho; multiple staff | Free tier limited |
| WhatsApp-only | Very small, personal touch | Free |

A common combo: **Cal.com on the website** + **WhatsApp form fallback** + front desk uses
the same calendar for phone bookings.

## 1. Create the account

1. Sign up at https://app.cal.com/signup using the **business email**
   (e.g., `contact@yourdomain.com`), not a personal one — makes handover easy.
2. Pick a **username** — it becomes your link: `cal.com/<username>`. Use the business
   name (e.g., `yourclinic`), not a personal name. You can change it later in
   *Settings → My Account* (old links then break, so do it before embedding).
3. Set **timezone** (e.g., *Asia/Kolkata*) in *Settings → General*. Visitors see slots
   converted to **their** timezone automatically.

## 2. Connect a calendar (prevents double-booking)

*Apps → Calendar*:
- **Google Calendar** — easiest, one click.
- **CalDAV** — for Zoho Calendar or others. Zoho's CalDAV details are in Zoho Calendar
  *Settings → Calendars → CalDAV* (may require an app-specific password). Test it: create
  a busy event in Zoho and check the slot disappears in Cal.com.
- If you can't connect, set availability carefully and have the front desk block time in
  Cal.com directly (*Availability → Date overrides*).

Set which calendar new bookings are **added to** (so the front desk sees them).

## 3. Set availability

*Availability → Working hours*: e.g., Mon–Sat 10:00–13:00 and 16:00–20:00. Add
**date overrides** for holidays/leave.

## 4. Create event types

*Event Types → New*. Suggested set:

| Event | Length | Location | Notes |
|---|---|---|---|
| In-clinic consultation | 30 min | In person (address) | Main booking type |
| Free video consult (overseas/NRI) | 15–20 min | Google Meet / Zoom / WhatsApp video | Good for remote planning |
| Follow-up / review | 15 min | In person | Optional; can be a **private link** |

For each event set:
- **Description**: what to expect, what to bring, cancellation policy.
- **Location**: *In person* with the full address, or a video app.
- **Booking questions** (*Advanced → Booking questions*): make **Phone number (WhatsApp)**
  required; add "Reason for visit" (short text) and "Preferred language".
- **Limits**: buffer 10 min before/after, minimum notice 2–4 hours, limit future bookings
  to ~60 days, max bookings per day if needed.
- **Requires confirmation** if you want to approve each booking first.
- **Payments** (optional): connect Stripe for advance deposits. Many local customers
  prefer paying at the clinic; keep it off to start.

## 5. Notifications & reminders

- Free plan sends **confirmation, reschedule, cancellation and reminder emails**
  automatically to you and the customer.
- *Workflows* — set a reminder e.g. 24 h before (email/SMS). Custom message text needs
  the paid plan.
- WhatsApp reminders: keep using the manual WhatsApp templates (FRONT-DESK-GUIDE), or later
  use **webhooks / Zapier / Make** → a WhatsApp Business API provider
  (AiSensy / Wati / Interakt) for automatic messages.
- Set a **reply-to** address (business email) so replies reach the front desk.

## 6. Branding

*Settings → Appearance*: brand colour, light/dark theme, profile photo, short bio.

## 7. Embed on your website

*Event type → ⋯ → Embed* generates the code. Three styles:

| Style | Looks like | Use for |
|---|---|---|
| **Inline** | Calendar inside the page | A "Book" section |
| **Popup on click** | Any button opens the calendar | Hero "Book now" button |
| **Floating button** | Bubble in the corner | Always-visible booking |

The starter site uses the inline embed with a WhatsApp fallback:

```html
<div id="cal-embed" style="width:100%;min-height:600px;overflow:auto"></div>
<script>
  const CAL_LINK = "<username>/<event-slug>";   // e.g. "yourclinic/consultation"
  (function (C, A, L) { let p = function (a, ar) { a.q.push(ar); }; let d = C.document; C.Cal = C.Cal || function () { let cal = C.Cal; let ar = arguments; if (!cal.loaded) { cal.ns = {}; cal.q = cal.q || []; d.head.appendChild(d.createElement("script")).src = A; cal.loaded = true; } if (ar[0] === L) { const api = function () { p(api, arguments); }; const namespace = ar[1]; api.q = api.q || []; if (typeof namespace === "string") { cal.ns[namespace] = cal.ns[namespace] || api; p(cal.ns[namespace], ar); p(cal, ["initNamespace", namespace]); } else p(cal, ar); return; } p(cal, ar); }; })(window, "https://app.cal.com/embed/embed.js", "init");
  Cal("init", "booking", { origin: "https://cal.com" });
  Cal.ns.booking("inline", { elementOrSelector: "#cal-embed", calLink: CAL_LINK,
    config: { layout: "month_view", theme: "light" } });
  Cal.ns.booking("ui", { cssVarsPerTheme: { light: { "cal-brand": "#1f6feb" } } });
</script>
```

Popup on any button:
```html
<button data-cal-namespace="booking" data-cal-link="<username>/<event-slug>"
        data-cal-config='{"layout":"month_view"}'>Book now</button>
```
(The loader script above must be on the page.)

Prefer the code Cal.com generates for you — it stays current.

## 8. Share the link everywhere

- Google Business Profile → *Edit profile → Booking/Appointment link* → your Cal.com URL
  (adds a **Book** button on Google).
- WhatsApp Business profile website / quick replies.
- Instagram/Facebook bio, email signature, QR code at the front desk.

## 9. Day-to-day

- **Cal.com Companion app** (iOS/Android) to see and manage bookings.
- Front desk can **reschedule/cancel** from *Bookings*; the customer is notified.
- Walk-ins/phone bookings: add them to the connected calendar so the slot is blocked.
- **No-shows**: a day-before WhatsApp reminder fixes most of them.

## 10. Test before launch

- [ ] Book a test slot from your phone (as a customer) — check both emails arrive
- [ ] Event lands in the connected calendar
- [ ] Busy time in calendar hides the slot in Cal.com
- [ ] Reschedule and cancel links work
- [ ] Timezone looks right when viewed with a different timezone (e.g., a friend abroad)
- [ ] Embed displays well on mobile

## Handover

If the account was created with a personal email, change the account email to a business
one (*Settings → My Account*) before handing over, and record the username in TRACKER.md.
