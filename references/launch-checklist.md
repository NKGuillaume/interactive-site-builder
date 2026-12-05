# Launch checklist (20 items)

Mark each item **done**, **n/a (reason)** or **blocked on user (what's needed)**. Items tagged *(local)* apply only to a real business with a location or service area.

**Honesty rule:** reviews, case studies, team photos and the response-time promise must come from the user. If they're missing, leave a visible `TODO` placeholder and list it in the report. Never fill them with invented content.

| # | Item | How to do and check it |
|---|------|------------------------|
| 1 | Unique page titles | `generateMetadata`/`<title>` on each route; check that no two pages share one |
| 2 | CTA above the fold | primary CTA visible without scrolling at 375×667 and 1440×900 (screenshot) |
| 3 | Internal links | every page reachable within 2 clicks; no orphan pages; descriptive anchor text |
| 4 | Thank-you page | form submit goes to `/thank-you`; it's `noindex` and fires the analytics conversion event |
| 5 | Breadcrumbs | on nested pages, with `BreadcrumbList` JSON-LD |
| 6 | Case studies | real ones from the user only *(skip for a portfolio that has projects instead)* |
| 7 | FAQs | FAQ section with `FAQPage` JSON-LD; answers to questions customers really ask |
| 8 | Response-time promise *(local/service)* | for example "We reply within 24 hours" near the contact form, only if the user commits to it |
| 9 | Sticky mobile CTA | fixed bottom bar under 768px; doesn't cover content or the cookie banner; respects safe-area insets |
| 10 | robots.txt | `app/robots.ts`; allows crawling, links the sitemap; also add `app/sitemap.ts` |
| 11 | Custom 404 | `app/not-found.tsx` on-brand, with links home and to the main CTA; returns status 404 |
| 12 | Meta descriptions | unique, 120–160 characters, on every indexable page |
| 13 | Social share image | Open Graph and Twitter image 1200×630 (`opengraph-image.tsx` or a static file); check with a preview tool |
| 14 | Maps + directions *(local)* | Lazy-loaded embedded map (click-to-load keeps performance up) plus a "Get directions" link |
| 15 | Real reviews *(local/product)* | only real, attributed reviews from the user; `Review`/`AggregateRating` markup only if it truly reflects them |
| 16 | Alt text on images | descriptive alt on meaningful images, `alt=""` on decorative ones; the 3D canvas gets `aria-label` plus a text fallback |
| 17 | Local schema *(local)* | `LocalBusiness` JSON-LD: name, address, phone, hours, geo, matching what's shown on the page |
| 18 | Privacy policy page | `/privacy`, linked in the footer; lists what is collected (forms, analytics, cookies) |
| 19 | Google Analytics | GA4 via `@next/third-parties` or gtag, ID from env; cookie consent if EU/UK visitors; conversion event on the thank-you page |
| 20 | Team photo *(local/agency)* | real photo from the user; otherwise leave the section out |

Check the structured data with the Rich Results Test or a schema validator. Check titles, descriptions and OG tags with a crawl (Playwright) that prints each route's head.
