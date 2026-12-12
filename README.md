# Web analytics & e-commerce case studies

Three live WordPress websites I set up and run for small businesses: measurement (GA4, Consent Mode v2), paid search (Google Ads), local SEO and online store setup. This repo describes the problems, what I did and how I checked that it works. Site code is not included (themes and plugins are third-party).

**Tools:** WordPress · WooCommerce · Elementor · Google Analytics 4 · Google Tag / Site Kit · Google Ads · Google Search Console · Google Business Profile · PageSpeed Insights · Meta Ads

> 🇵🇱 Opis trzech wdrożeń stron na WordPressie: analityka GA4 i Consent Mode v2, kampanie Google Ads ze śledzeniem konwersji, lokalne SEO i sklep WooCommerce.

---

## 1. Markizeta Home Gorlice – window blinds & curtains salon + online store

**Context:** a local salon (blinds, pleated blinds, curtains, embroidery) serving Gorlice and Kraków. Over 80% of website traffic comes from phones, and most customers call instead of filling in forms.

**What I did**
- **Measurement:** cleaned up GA4 and the Google tag, added a cookie banner compliant with GDPR and **Google Consent Mode v2**, then verified that tags fire correctly with and without consent.
- **Conversions:** set up tracking of clicks on the phone number as the main conversion and connected it to Google Ads.
- **Google Ads (Search):** local targeting around the two service areas, negative keywords, ad schedule limited to 7:00–22:00, fixed monthly budget.
- **Local SEO:** page structure for each product category, meta descriptions written for local phrases in correct Polish grammatical forms, redirects of old URLs, indexing via Search Console, Google Business Profile management.
- **E-commerce:** WooCommerce store – products, Przelewy24 payments, InPost / pickup delivery, free shipping threshold, checkout flow.
- **Performance & security:** plugin and security audit, backups, page speed optimisation checked with PageSpeed Insights.

**Constraint I worked under:** the site runs a live ad campaign, so any change had to keep GA4, the Ads tag and the call conversion working – measurement was re-checked after every change.

## 2. Glossy Wrap – car detailing & wrapping studio

**Context:** my own studio (PPF, colour change wraps, window tinting, paint correction) in a small village, with customers coming from nearby towns.

**What I did**
- Rebuilt the WordPress site from scratch around one action – **a phone call** (no contact form, click-to-call everywhere, links to social profiles).
- Local SEO for the larger towns near the studio: service pages and content targeting "service + town" searches.
- Tested Meta Ads for the studio and evaluated them against real enquiries, not impressions – the result was poor, so I paused the ads. Lesson: measure leads, not reach.

## 3. D Tags – personalised NFC keychains (B2B)

**Context:** a small manufacturer of personalised 3D NFC keychains selling to businesses (minimum order: 100 pcs).

**What I did**
- Set up hosting and domain, built the site on WordPress with a clean black-and-white design.
- Contact form that delivers B2B enquiries straight to the owner's inbox; order form logic matching the minimum order quantity.

---

## What these projects taught me

- Analytics is only as good as its setup: consent, tag firing and conversion definitions need checking before reading any report.
- For local service businesses the real KPI is phone calls and enquiries, so that is what gets tracked and optimised.
- Small budgets need tight targeting (location, schedule, negative keywords) and fast decisions to stop what does not work.
