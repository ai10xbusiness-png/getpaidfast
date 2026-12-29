# GetPaidFast — Free Sample

Clients paying late and invoices stuck in chats? This free, single-file toolkit for freelancers, small agencies and small hotels to invoice clients/guests, calculate what late payment costs, and chase payment politely but firmly.

**By AI 10X Business.** No backend, no account, no build step — open `index.html` in any modern browser (or serve it as a static page) and it works. Tracked invoices are stored only in the visitor's own browser (`localStorage`).

## What's inside

### 0. Your invoice branding
- Set your own business/hotel name, email, phone/WhatsApp, address, logo, design
  (**Simple** or **Premium**) and accent colour once — saved in this browser
  (`localStorage`), so every invoice goes out in your name
- Live preview updates as you type; branding applies to the freelancer invoice,
  hotel guest bill and partner statement PDF (logo included in the PDF)
- Invoice number, issue date and due date auto-filled and editable

### 1. Invoice generator — Freelancer mode
- Business name, client name/email, currency (USD / GBP / AUD / INR / SAR)
- Line items with description, quantity and rate — add/remove rows
- Discount %, tax %, issue date, due date, auto-generated invoice number
- Live preview with subtotal, discount, tax and total due
- **Download PDF** directly; browser Print also works (only the clean invoice sheet prints)
- **Send to customer**: Send on WhatsApp (mobile share sheet with PDF attached where supported; otherwise PDF downloads and WhatsApp opens with the message ready), Send by Email (mail app opens with subject/message ready — attach the downloaded PDF), Copy message

### 2. Invoice generator — Hotel mode
- Hotel/property name, guest name, room number, currency (SAR default; USD / GBP / AUD / INR also available)
- Check-in / check-out dates with **nights calculated automatically**
- Rate per night, extra charges (food, laundry, other)
- Tax/VAT %, advance paid, and **balance due calculated automatically**
  (room charge + extras + tax − advance = balance due)
- Download PDF, and save to the tracker (guest, room, balance, status)

### 2b. Hotel mode — Partner Ledger
For the common small-hotel case: your hotel is full, so a partner hotel takes your guest at an agreed rate.
- Partner hotel name, guest name, room type/number, check-in/check-out with nights auto-counted
- Partner rate per night, extra charges, tax/VAT %, advance paid to partner
- **Balance payable** auto-calculated (nights × partner rate + extras + tax − advance)
- Optional your selling rate/night → internal **profit and margin %** auto-calculated
- Selling rate/profit are internal only: they never appear on the partner PDF or WhatsApp hisab
- **Download partner PDF** (partner statement) and **Copy WhatsApp hisab** for the partner hotel
- Tracker keeps partner entries in their own group with paid/pending status and
  **total balance payable / paid to partners** summary

### 3. Money calculators
- **Late-fee calculator** — amount, due date, monthly rate % → days late, fee (pro-rated daily), total now due
- **Hourly & project rate calculator** — target monthly income, billable hours/week, weeks/month, expenses, tax % → hourly rate, day rate, project quote helper
- **Tax set-aside calculator** — income, tax % → amount to set aside and amount safe to keep

### 4. Invoice tracker (free, up to 5)
- Save freelancer invoices, hotel guest bills and Partner Ledger entries in `localStorage` (partner entries shown separately)
- Status is automatic: **paid / unpaid / overdue** from the due date (check-out date for hotels)
- Mark paid/unpaid, delete, summary totals (tracked, outstanding, overdue count, paid)

### 5. Payment reminder sequence
- Day 3 polite nudge, day 7 firm, day 14 firm follow-up, day 30 final notice
- Per selected invoice (saved or the one currently in the form)
- Email (with subject line) / WhatsApp toggle with a **Copy message** button, plus an Open WhatsApp link

### 6. Pricing (shown on the page)
| Plan | Price | Highlights |
|---|---|---|
| Free | $0 | Invoice generator (freelancer + hotel + Partner Ledger), all calculators, 5 tracked invoices, reminder templates |
| Pro (Founder Launch Offer by AI 10X Business) | $5/month for early members (regular $9/month) | Unlimited invoices, automatic day 3/7/14/30 email reminders, client risk list |
| Agency | $19/month | Pro + 5 team/client groups, partial-payment tracking, priority support |
| Lifetime | $49 one-time | Pro forever, one payment |

Pro/Agency/Lifetime are presented as a waitlist on this free sample — no payment is taken on the page.

### 7. Lead capture — "Get Pro updates"
- Name (optional) + email (required, validated in the browser)
- POSTs JSON `{name, email, tool: "getpaidfast", summary, source}` to
  `https://n8n.umirai.ai/webhook/roomrewrite-tool-lead`
- Clear thank-you message on success and a clear error message on failure
- Privacy line on the form: no spam, unsubscribe any time

### 8. SEO / AEO
- Title, meta description, keywords, Open Graph and Twitter tags
- Valid JSON-LD: `SoftwareApplication`, `FAQPage`, `HowTo`
- How-to-use steps and FAQ sections on the page

## How to use

1. Open `index.html`.
2. Choose **Freelancer** or **Hotel** mode (Hotel me **Guest bill** ya **Partner Ledger**) and fill in the form — totals update live.
3. Click **Download PDF**, or use **Send to customer** — WhatsApp / Email / Copy message — to send it to your client/guest.
4. Click **Save to tracker** to watch the invoice status.
5. If payment is late, copy the day 3/7/14/30 reminder as an email or WhatsApp message.

## Notes & honest limits

- GetPaidFast is an invoicing/reminder tool, **not a debt collection service** — it cannot guarantee payment.
- Only charge a late fee if your contract allows it and local law permits.
- Calculator results are planning estimates, not financial or tax advice.
- Clearing browser data removes saved invoices (they never leave the browser).

## Files

- `index.html` — the complete tool (HTML + CSS + JavaScript in one file)
- `README.md` — this file
- `LICENSE` — proprietary licence (AI 10X Business)

## Licence

Proprietary — © 2026 AI 10X Business. See `LICENSE`. The free sample may be used as-is by end users to create their own invoices; redistribution or resale of the tool itself is not permitted without written permission.

Get the full products: Gumroad https://ansariverse6.gumroad.com | Payhip https://payhip.com/AI10XBUSINESS | Ballwool https://ballwool.com/shops/ROOMREWRITE

Support: ai10xbusiness@gmail.com
