# ReturnSpark Landing Page

A static HTML5 website that introduces the business and its occasion-based gift collections and sends visitors to the separate [Digital Catalogue](../digital-catalogue/README.md).

> Evidence: read-only review of the source repository (December 2026) covering 41 unique commits (28 Aug – 1 Nov 2026) and 43 files on the main branch. All text-file versions across those commits were reviewed. Images were inventoried by filename only; image metadata was **not** reviewed.

## Purpose

Give prospective customers a fast, simple first impression, explain who the business is, show its collections and hand off to the catalogue or to WhatsApp.

## Architecture (Verified)

- Static HTML5; no server-side component.
- One primary `index.html` (about 820 lines), plus `404.html`, `robots.txt` and `sitemap.xml`.
- Tailwind CSS via the **Play CDN** with inline runtime configuration.
- Vanilla JavaScript, as six inline scripts.
- **None identified:** framework, build system, package manager, automated tests, CI configuration.
- **Hosting:** the repository review could not verify the provider (**Unverified**). The published case study states the brand site is static HTML on Cloudflare Pages (**Reported**, undated).
- **Rationale (Reported, published case study):** content changes rarely and needs no application infrastructure, so static HTML was chosen instead of introducing a framework without a reason.

## Sections and visitor experience (Verified)

Navigation → Hero → Who We Are → Curations → Catalogue → Connect → Footer.

The Catalogue section links out to the catalogue application. The Connect section offers outbound links (WhatsApp, maps, social platforms, telephone, email). No forms, iframes or API calls were identified, so no data is collected or sent by the page itself other than analytics.

## JavaScript interactions (Verified)

| Script | Behaviour |
| --- | --- |
| Tailwind configuration | Runtime theme configuration for the Play CDN. |
| Analytics | Google Analytics 4 integration. |
| Mobile navigation | Toggle menu with ARIA attributes. |
| Scroll reveal | `IntersectionObserver`-based reveal of sections. |
| Hero rotation | Rotating hero images with preloading, decoding, crossfade and an error fallback. |
| Motion preference | Reduced-motion preference is honoured. |

## SEO (Verified)

- Meta description, canonical URL, theme colour, Open Graph metadata.
- JSON-LD graph with `Store`, `WebSite` and `WebPage` entities.
- `sitemap.xml` and `robots.txt` (policy covering nine crawler user agents and ten disallow rules).
- Custom 404 page.

No search ranking, traffic or indexing outcomes are claimed.

## Images and performance (Verified implementation)

- Six images use lazy loading with explicit dimensions (reducing layout shift by design).
- Four use responsive `srcset` and `sizes`.
- Asynchronous image decoding.
- WebP variants; catalogue images provided at 480 px and 800 px widths.
- Google Fonts preconnect/preload.

**No performance scores, load times or Core Web Vitals are claimed.** None were established by the review.

## Accessibility

**Strengths (Verified):** 18 ARIA attributes identified; ARIA on the mobile navigation; reduced-motion handling.

**Gap (Verified):** only two of the six images had non-empty alt text. **Unverified:** whether the remaining images are purely decorative; if they are not, this is a real defect.

No automated or manual accessibility audit results are claimed.

## Release and rollback example (Verified)

The history shows iteration with a safety net, using pull requests:

1. A grey-blue visual redesign was merged through a pull request.
2. The same day it was reverted through a second pull request.
3. A later pull request introduced the hero image rotation.

This shows that changes were released through reviewable units and could be backed out quickly. The reasons for the revert are **unverified**.

## Relationship to the catalogue

Separate codebase, no shared backend or API. Product images shown on the page are **static copies**, not live fetches. See the [application relationship diagram](../diagrams/application-relationship.md).

## Known limitations and improvement opportunities

Items marked *Verified* are findings; the rest are **Improvement opportunities**, not claims about the existing site.

| Area | Finding / opportunity |
| --- | --- |
| Styling | *Verified:* Tailwind Play CDN generates CSS at runtime. *Opportunity:* compile Tailwind at build time. |
| Images | *Verified:* PNG originals are shipped alongside WebP. *Opportunity:* serve only optimised formats. |
| Hero loading | *Verified:* no explicit hero fetch priority. *Opportunity:* set fetch priority on the first hero image. |
| Alt text | *Verified:* four of six images lack non-empty alt text. *Opportunity:* review and write appropriate alternatives. |
| Quality gates | *Verified:* no automated tests or CI identified. *Opportunity:* add HTML validation, link checking and accessibility checks in CI. |
| Image product data | *Verified:* catalogue images are static copies. *Opportunity:* risk of drift from the catalogue; refresh process would need defining. |
| Image metadata | *Unverified:* EXIF metadata was not checked. |
