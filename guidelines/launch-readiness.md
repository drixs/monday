# Launch readiness

Non-visual work that makes a site feel real and finished. Check these before shipping any public site. Source S02 gave the base list; validation added the rest.

### LCH-01 — Metadata per page
**Rule:** A unique `<title>` and meta description for every page; an Open Graph image (1200×630) plus `og:title`/`og:description`; a favicon set (SVG + 32px PNG + 180px `apple-touch-icon`); `theme-color`.
**Sources:** S02 · **Confidence:** High

### LCH-02 — Crawling
**Rule:** `robots.txt` and `sitemap.xml` at the root; canonical URLs; no staging pages indexed.
**Sources:** S02 · **Confidence:** High

### LCH-03 — Error pages
**Rule:** A custom 404 that keeps the site's navigation and offers a way forward (search, home, top pages). A friendly 500/maintenance page too.
**Sources:** S02 · **Confidence:** High

### LCH-04 — States
**Rule:** Loading, empty and error states exist for every data view and form (CMP-40, INT-07).
**Sources:** S02 · **Confidence:** High

### LCH-05 — Accessibility baseline
**Rule:** Alt text on meaningful images; visible labels on inputs; visible focus rings; keyboard-reachable everything; contrast per COL-05; `lang` on `<html>`; respects reduced motion.
**Sources:** S02, EXT-WCAG · **Confidence:** High

### LCH-06 — Legal and privacy
**Rule:** A privacy policy page (and terms if you take accounts or payment). If you add analytics or marketing cookies, get consent where required (EU/UK: GDPR + ePrivacy), or use a cookieless analytics tool.
**Sources:** S02 · **Confidence:** High

### LCH-07 — Analytics
**Rule:** Install analytics before launch (see LCH-06 for consent) and define the one or two events that matter (signup, primary action).
**Sources:** S02 · **Confidence:** Medium

### LCH-08 — Primary action is easy to find
**Rule:** The primary call to action is visible in the first screen for simple offers. For complex or expensive offers, a later CTA after the explanation can perform better; keep a persistent one in the nav either way.
**Sources:** S02, EXT-NNG · **Confidence:** Medium
**Note:** S02 says "CTA above the fold" unconditionally. The research is more nuanced; this rule reflects that.

### LCH-09 — Responsive and performant
**Rule:** Works at 360px wide with no horizontal scroll. Images sized and compressed (AVIF/WebP), fonts subset with `font-display: swap`, Core Web Vitals in the "good" range (LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1).
**Sources:** EXT-WEBVITALS · **Confidence:** High
