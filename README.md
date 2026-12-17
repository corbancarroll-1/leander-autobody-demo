# Leander Autobody: demo site

Demo website concept for **Leander Autobody**, 1309 Leander Dr Ste 1001 (Bldg 1000), Leander, TX 78641 · (512) 762-1805 · 4.9★ (54) · open 9 AM–9 PM daily.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.

## Built in
- **Motion:** staggered scroll reveals and count-up numbers, all off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled forms with inline errors, AA contrast. axe-core scan: 0 violations.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts, headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. Forms have a honeypot and client-side checks and send nothing (demo). Wire to a real endpoint and validate on the server before launch.

## Pain points it answers
- No website: Gerber and Caliber own the search results for 'Leander auto body'. Site leads with the 4.9 rating and 'talks straight' honesty reviews praise.
- Estimates happen by phone or drive-in only: **photo estimate form** (up to 5 photos).
- The deductible offer is only on the building sign: an **Insurance** section with the $1,000 deductible callout.
- Live open/closed (9–9, 7 days) from `data/hours.json`, a real edge over the chains.

## Look
Chakra Petch + Red Hat Text. Graphite blueprint grid, electric cyan, amber for warnings.

## To confirm (marked * on the site)
- Deductible waiver terms ('up to $1,000' read off the sign in a photo).
- 'Usually same day' estimate turnaround.
- Before/after photos are customer shots from Google reviews and not proven to be the same car; replace with the shop's own.
- Owner/estimator first name Anthony (from reviews; not used on the page).
