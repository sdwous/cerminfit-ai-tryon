# 🪞 CerminFit — See it on you, before you buy it

**Live demo (judges, start here): https://sdwous.github.io/cerminfit-ai-tryon/**

CerminFit is an AI virtual try-on storefront built solo for **HackTheFashion Global'26**, powered by the official **Clothsy AI website widget**. One photo turns every product page into a personal fitting room.

![CerminFit](https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=1400&q=80)

## ✨ What it does
- **AI try-on on every product** — tap “🪞 Try it on me”, upload a full-body photo, Clothsy AI renders the garment on you in seconds.
- **Fit advisor** — height, weight and fit preference → recommended size, applied across the whole collection, with per-garment guidance (dress vs. denim).
- **30-second style quiz** — occasion + budget → your best first try-on.
- **Real storefront UX** — search, category filters, sorting, sizes, wishlist, shopping bag with totals (localStorage-persisted, demo checkout, no payment taken).
- **Impact calculator** — what fewer returns mean for CO₂ and reverse-logistics cost at your order volume.
- **Judge-friendly FAQ** — testing steps, privacy, and how a real store adopts this in two lines of code.

## 🧪 How to test (no login, no card, no install)
1. Open the live demo above.
2. Tap **Try it on me** under any product.
3. Upload a full-body photo facing the camera (or take one), tick the consent box, generate.
4. Try the fit advisor and style quiz, add pieces to the bag.

## 🛠 Built with
- Vanilla HTML/CSS/JS in a single `index.html` — zero build step, instant load, hosted free on GitHub Pages.
- **Clothsy AI widget** (`api.clothsyai.fabricvton.com/widget/v1.js`) with a public, domain-locked widget key (`clothsy_pub_…`) and a daily cap to protect credits. The secret server API key never reaches the browser, per Clothsy docs.
- Product photography: Unsplash.

## 🔐 Privacy & safety
Photos are handled by Clothsy AI under its consent text (kept up to 90 days for quality checks, then deleted; never kept if the person may be under 18). Only upload photos you have permission to use.

## 🚀 Run locally
Open `index.html` in a browser, or serve the folder with any static server. Note: the widget key is domain-locked, so try-on generation works on the live GitHub Pages domain (and localhost, which is allow-listed).

## 🔮 What's next
- Server-side Clothsy API integration for multi-garment outfits and saved try-on history.
- Real catalog/checkout integration via `data-add-to-cart` and product feeds.
- Size-confidence scoring trained on return reasons.

---
Built for HackTheFashion Global'26 · Try-on AI by Clothsy AI · Demo checkout — no payment is processed.
