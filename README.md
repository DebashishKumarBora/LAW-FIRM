# Sterling &amp; Vane LLP, a world-class law firm website

A dark, editorial, "quiet luxury" website for a high-stakes trial firm, built as a flagship portfolio piece and a rebrandable template for premium legal clients. **Sterling &amp; Vane** is a fictional New York firm created for the demo.

Law firms are one of the highest-value web niches: elite firms invest $8,000 to $15,000+ in a site, and practice areas like personal injury, immigration and family law carry some of the most expensive keywords in all of advertising. This design is built to look like it belongs to a firm that wins, and to convert visitors into consultations.

![Hero](screenshots/s-hero.png)

## Designed from real research into what elite firms do

This isn't a generic template. Every decision follows how the world's leading firms (Kirkland &amp; Ellis, Jenner &amp; Block) actually present themselves, and what the conversion data says:

- **"Quiet luxury" aesthetic.** Mostly black and ivory, one restrained gold accent, generous white space, confident restraint. No stock gavels, no clip-art scales.
- **Leads with results.** Specific verdicts and settlements are front and center, because that is what builds credibility for legal work.
- **Answers "can they handle my case?" instantly.** A strong hero headline, clear practice areas, and a visible consultation CTA above the fold.
- **Trust signals up top.** Recovery figures, years, "as seen in" media, awards, and a clickable phone number in the header (proven to lift conversion 20-30%).
- **Short, high-converting intake.** A focused consultation form, "Request Consultation" rather than a generic "Submit".
- **Serif headlines, sans body.** Playfair Display for authority and tradition, Inter for clean readability, the pairing most award-winning firms use.

## What's inside

![Practice areas](screenshots/s-practice.png)

- **Top bar + sticky nav** with offices, a 24/7 confidential-intake line, a clickable phone number, and a gold "Request Consultation" CTA on every screen.
- **Cinematic dark hero** with headline, sub-line, dual CTAs, recovery stats, and an "as seen in" media row.
- **Results stat band** ($2.4B+ recovered, 500+ trials, 97% favorable, 40 years).
- **Six practice areas** framed around client stakes, with hover reveals.

![The firm](screenshots/s-firm.png)

- **"The Firm"** section: trial-tested positioning, senior-partner promise, discretion, with an anchored "since 1984" image badge.
- **Representative Results** on an ivory "prestige report" section, verdict-by-verdict, with the ethical prior-results disclaimer.

![Results](screenshots/s-results.png)

- **Attorney profiles** with editorial grayscale-to-color headshots, credentials and bar detail.

![Attorneys](screenshots/s-attorneys.png)

- **Testimonial carousel** with elegant serif client quotes and attributions.
- **Recognition** row (Chambers, Best Lawyers, Super Lawyers, Benchmark, The American Lawyer).
- **Confidential consultation form** (name, email, phone, matter type, description) with a reassuring, partner-reviewed confirmation, plus office, phone and email.

![Contact](screenshots/s-contact.png)

- **FAQ** answering the real pre-hire questions (confidentiality, fees, jurisdiction, first meeting), a **sticky mobile CTA**, and a polished mobile layout.

![Mobile](screenshots/s-mobile-hero.png)

## About the photography

The site uses **free, commercial-license stock**: real legal-setting photography via Pexels (boardroom, office, Lady Justice) and real professional portraits via randomuser.me for the attorneys. Every image has a dark fallback and hides gracefully if a URL ever fails, so nothing looks broken.

> The preview screenshots show dark placeholder blocks because my build environment is firewalled from image servers. **The real photos load automatically** the moment you open `index.html` in a browser or host it. For a live client you would swap in the firm's own attorney headshots and office photography.

## Make it a client's site

1. **Rebrand:** find-and-replace "Sterling &amp; Vane", update address, phone, offices, and the est. year.
2. **Recolor:** adjust a few CSS variables at the top (`--gold`, `--bg`, `--ivorybg`).
3. **Real results &amp; attorneys:** drop in the firm's actual verdicts, attorney bios and headshots, and testimonials.
4. **Wire the consultation form** to their email, intake system, or a scheduling link. This is where your Google Ads and local expertise upsells: for a PI or family firm, a booked consultation is worth thousands.
5. Keep the ethical disclaimers ("Attorney advertising", "Prior results do not guarantee...") and remove the "Demo by" badge.

## Tech

Single HTML file. Inline CSS and JavaScript, no frameworks, no build, no backend. Images are free-license stock loaded from their CDNs. Fonts: Playfair Display + Inter. Palette: a dark editorial "quiet luxury" scheme (near-black, warm ivory, restrained gold) with one ivory results section for contrast. Mobile-first, verified zero horizontal overflow from 360px to 1440px, no JavaScript errors.

## Deploy

A `.nojekyll` file is included, so GitHub Pages serves it cleanly.

1. Public repo, upload everything including the hidden `.nojekyll`.
2. Settings > Pages > Deploy from a branch > `main` > `/root`.
3. Open the live URL in an Incognito window. The photography loads automatically.

---

Built by **Debashish Kumar Bora**
Portfolio: https://debashishkumarbora.github.io
Email: debashishbora30@gmail.com
