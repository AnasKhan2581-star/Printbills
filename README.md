# BulkPrint — Deployment Guide

## File Structure

```
bulkprint/
├── index.html              ← Main app (full SEO + tool)
├── privacy.html            ← Privacy policy
├── terms.html              ← Terms of use
├── 404.html                ← Custom 404 page
├── sitemap.xml             ← All pages for Google/Bing indexing
├── robots.txt              ← Search + AI crawler rules
├── ads.txt                 ← AdSense verification (fill in pub ID)
├── _redirects              ← Cloudflare Pages redirect rules
├── assets/
│   ├── favicon.svg         ← SVG favicon (works in all modern browsers)
│   ├── logo.svg            ← Brand logo (create or export from Figma)
│   └── og-image.png        ← Social share image, 1200×630px
└── blog/
    ├── index.html          ← Blog listing (all 20 posts)
    ├── how-to-print-multiple-pdfs.html      ← FULL ARTICLE (highest traffic)
    ├── bulk-pdf-printing-for-invoices.html  ← stub (fill in content)
    ├── batch-print-pdf-windows.html         ← stub
    ├── print-multiple-pdfs-mac.html         ← stub
    ├── best-free-pdf-batch-printers.html    ← stub
    ├── merge-pdf-and-print.html             ← stub
    ├── print-pdf-custom-copies-per-file.html← stub
    ├── why-pdf-printer-opens-multiple-dialogs.html ← stub
    ├── bulk-printing-for-accountants-lawyers.html  ← stub
    ├── print-invoices-without-adobe.html    ← stub
    ├── free-vs-paid-pdf-printing.html       ← stub
    ├── print-pdfs-mobile.html               ← stub
    ├── bulk-printing-shipping-labels.html   ← stub
    ├── bulk-printing-saves-time.html        ← stub
    ├── print-pdfs-from-google-drive.html    ← stub
    ├── bulk-printing-restaurants.html       ← stub
    ├── fastest-way-to-print-50-pdfs.html    ← stub
    ├── multi-page-pdf-different-copies.html ← stub
    ├── pdf-printing-privacy.html            ← stub
    └── bulkprint-vs-adobe-acrobat.html      ← stub
```

---

## Hosting: Cloudflare Pages (Free)

### Step 1 — Upload to GitHub
1. Create a free account at github.com
2. New repository → name it `bulkprint`
3. Upload all files (drag & drop in browser, or use Git)

### Step 2 — Deploy on Cloudflare Pages
1. Go to pages.cloudflare.com → Create account (free)
2. Create Project → Connect to Git → Select your GitHub repo
3. Build settings: leave blank (static site, no build command)
4. Deploy → Your site goes live at `bulkprint.pages.dev`

### Step 3 — Connect Your Domain
1. In Cloudflare Pages → Custom Domains → Add `bulkpdfprint.com`
2. In Namecheap → Domain → Nameservers → Custom → enter Cloudflare's nameservers
3. Wait 5–30 minutes → HTTPS is automatic ✓

---

## Domain: Namecheap
1. Go to namecheap.com → Search `bulkpdfprint.com`
2. Add to cart ($10–12/year)
3. Enable WhoisGuard (free privacy protection)
4. Complete checkout

---

## After Launch: Critical Steps

### 1. Google Search Console
- Go to search.google.com/search-console
- Add property → enter your domain
- Verify ownership (Cloudflare DNS TXT record method is easiest)
- Submit sitemap: `https://bulkpdfprint.com/sitemap.xml`

### 2. Bing Webmaster Tools
- Go to bing.com/webmasters
- Add site → submit sitemap

### 3. Google AdSense
- Apply at google.com/adsense (needs live site with content)
- Wait for approval (1–7 days)
- Get your publisher ID (pub-XXXXXXXXXXXXXXXX)
- Update ads.txt with your real publisher ID
- Add ad unit code to index.html where marked

### 4. Add AdSense to index.html
After approval, add inside <head>:
```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
```

Place ad units in the page:
- One banner between hero and tool
- One responsive ad in the sidebar

---

## Blog: Writing the Remaining 19 Articles

Each article should follow the structure of `how-to-print-multiple-pdfs.html`:
- 800–1200 words
- H1 = exact keyword target
- Intro paragraph with main keyword in first 100 words
- Schema.org Article structured data
- Related articles sidebar
- CTA linking back to the main tool
- Internal links to other blog posts

Use the `how-to-print-multiple-pdfs.html` file as your template.

---

## SEO Timeline (Realistic)

| Month | Expected Result |
|-------|----------------|
| 1     | Google indexes your site, appears for brand name |
| 2–3   | First blog posts rank page 2–3 for long-tail keywords |
| 4–6   | Main keywords climbing to page 1–2 |
| 6–12  | 2,000–10,000 monthly visitors with consistent content |
| 12+   | Domain authority builds, major keywords on page 1 |

---

## Revenue Estimate (AdSense)

| Monthly Visitors | Est. AdSense Revenue |
|-----------------|----------------------|
| 1,000           | $15–40/month         |
| 5,000           | $80–200/month        |
| 20,000          | $350–900/month       |
| 100,000         | $1,800–4,500/month   |

Utility tools have RPM (revenue per 1000 visitors) of $15–45 in Western markets.

---

© BulkPrint — bulkpdfprint.com
