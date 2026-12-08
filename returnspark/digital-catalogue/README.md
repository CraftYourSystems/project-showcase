# ReturnSpark Digital Catalogue

A full-stack product catalogue with a public storefront-style browsing experience and an administration dashboard. It was designed as a **reusable CYS platform**; ReturnSpark was its **first client deployment**.

> Evidence: read-only review of the source repository (December 2026): 79 commits checked, about 461 files. The `master` branch and one integration branch were reviewed in full; **not every historical revision was reviewed in full**.
>
> **Reading guide:** the most recent implementation lives on an **unmerged branch**, and `master` is **stale**, so `master` is not described here as current. CYS's published case study describes a *different* deployment architecture (see [Architecture evolution](#architecture-evolution)). This document does **not** present either as the confirmed live production architecture. Feature, security and testing sections describe the newer branch unless labelled otherwise.

## Purpose

Let a business publish and maintain a browsable product catalogue without code changes, and let visitors find products and start a WhatsApp enquiry.

## Architecture overview

- **Verified:** one full-stack application using Next.js App Router and TypeScript. It is not a separate React SPA plus a Python backend.
- **Verified:** PostgreSQL for data.
- **Newer unmerged branch (repository review):** Railway Node hosting, Railway PostgreSQL and private S3-compatible storage, with Cloudflare for DNS, TLS and edge services.
- **Published case study:** Next.js on Cloudflare Workers (via OpenNext), Supabase for data and storage, Cloudflare Images for public image delivery. See below; the two are not merged into one description.
- Approximately 42,300 lines of non-test TypeScript in `src/` and 22,800 lines of tests (**Verified**).

Diagram: [catalogue-architecture](../diagrams/catalogue-architecture.md)

### Architecture evolution

Two sources describe the deployment. They disagree, and neither carries a date that allows a direct comparison, so **which one is live today is not established**.

| Aspect | Published case study (CYS Studio Log) | Newer unmerged branch (repository review) |
| --- | --- | --- |
| Runtime | Next.js on Cloudflare Workers via OpenNext; Workers is not a Node runtime, so runtime-specific behaviour was moved to the composition boundary | Railway Node hosting |
| Database | Supabase ("backend data") | Railway PostgreSQL |
| Authentication | Not stated | Custom Argon2-based auth; Supabase Auth removed |
| Image storage | Supabase Storage | Private S3-compatible storage |
| Public image delivery | Cloudflare Images | Not stated |
| Edge | Cloudflare | Cloudflare DNS, TLS and edge services |
| Source type | Published write-up, undated | Read-only repository review, December 2026 |

Hosting history from the repository review: Vercel → Cloudflare Workers → Railway (*Historical* for the first two stages). The case study's Workers + Supabase description matches the middle stage, so it **may** be outdated, but nothing establishes when it was written or when the migration happened (*Unverified*). Supabase Auth and Storage were removed in the newer architecture (*Historical*).

Treat the first column as *Reported* (published description) and the second as *Reported by the newer branch*. Confirming which is live would need deployment dates that these sources do not provide. Infrastructure identifiers, configuration and operational procedures are intentionally not documented here.

Diagrams of both: [catalogue-architecture](../diagrams/catalogue-architecture.md).

### Layered architecture (Verified)

| Layer | Responsibility |
| --- | --- |
| `core` | Domain model and rules. |
| `application` | Use cases and ports (interfaces to the outside world). |
| `infrastructure` | Adapters: database, authentication, storage, rate limiting, logging. |
| `interfaces` | HTTP handlers, security, server-side loaders, SEO, scheduled jobs. |
| `ui` | Public catalogue, administration, theming. |
| `app` | Next.js routes. |
| `config` | Environment and security configuration. |

Dependency boundaries between layers are enforced with ESLint (**Verified**). The exact rules are not described in the sources reviewed. The intent is that business logic does not depend on frameworks or vendors, so adapters (for example storage or authentication) can change; the migration away from the backend-as-a-service is consistent with that, but the sources do not state it as the motivation (**Unverified**).

## Public catalogue features (Verified)

- Home and category pages; product detail pages.
- Image galleries, specifications, related products.
- Sharing and WhatsApp enquiries.
- Search, metadata-driven filters and pagination.
- Markdown product descriptions.
- SEO: metadata, JSON-LD, Open Graph, canonical URLs, sitemap, robots.

## Admin capabilities (Verified)

- Authentication and password reset.
- Dashboard statistics.
- Product create/edit/delete, duplicate, restore, publish/unpublish, preview, reorder.
- Image management.
- Category and attribute-definition management.
- Price ranges.
- Branding, themes, social links.
- Publish-readiness checks.

## Data model and metadata-driven design

- 14 database tables, 15 SQL migrations, 18 SQL functions (**Verified**).
- Row-level security (RLS) applied to all tables (**Verified**).
- **Metadata-driven specifications:** administrators define attributes and categories as data, and products carry values for them. Specification display and filters follow from that metadata, so new product types need no code change. This is the main mechanism that makes the platform reusable across clients.
- SQL functions include atomic multi-table product writes, rate-limit consumption and trigger-maintained search documents (**Verified**).
- **Slug history** keeps old URLs working when a product or category is renamed (**Verified** as a feature; storage details not documented here).
- **Full-text search** documents are maintained by database triggers rather than application code (**Verified**).

The schema itself is not reproduced.

## API design (conceptual)

- 30 HTTP route handlers (**Verified**), implemented in the `interfaces` layer, so handlers stay thin and delegate to use cases.
- Public read paths serve the catalogue; authenticated paths serve administration; cron-style handlers serve scheduled jobs; a health check exists.
- Cross-cutting concerns applied at the HTTP boundary: CSRF protection, two-tier rate limiting, structured logging, error tracking.
- No endpoint inventory, request shapes or authentication token formats are published.

## Security architecture (Verified features)

| Concern | Feature |
| --- | --- |
| Authentication | Custom Argon2-based password hashing; session rotation and revocation. |
| Account safety | Brute-force throttling; non-enumerating password reset. |
| Authorisation | RLS-first access control; least-privilege database grants. |
| Browser security | Nonce-based Content Security Policy and security headers; CSRF protection. |
| Abuse control | Two-tier rate limiting. |
| Uploads | Validation and image re-encoding. |
| Secrets | Build/runtime secret isolation and build-artifact scanning. |
| Accountability | Audit logging. |

**No security certification, penetration test or vulnerability-free claim is made.** None was found in the sources reviewed.

## Testing

| Item | Status |
| --- | --- |
| 82 test files, about 22,800 lines of tests | Verified |
| 456 unit tests | **Reported** (from project documentation, not independently counted) |
| 252 live infrastructure checks | **Reported** |
| Browser-driven performance, accessibility and SEO measurement | Verified to exist |
| CI workflows | Verified to exist |
| Build-time WCAG AA contrast checks on theme tokens | Verified |

**No claim is made that these tests passed in production or in CI.** No pass rates, coverage figures or performance, accessibility or SEO scores are stated because the sources reviewed provide none.

## Engineering decisions and trade-offs

The project records decisions as architecture decision records, D-1 to D-22 (**Verified** to exist). Their contents are internal and not reproduced here. Decisions visible from the review's findings:

| Decision | Trade-off (interpretation) |
| --- | --- |
| One full-stack Next.js app instead of separate SPA and API | Less operational surface and shared types, at the cost of coupling UI and server deployment. |
| Metadata-driven specifications | Reusable across clients; more complex than fixed columns. |
| Logic in SQL (atomic writes, search triggers, rate limiting) | Consistency close to the data; logic split between TypeScript and SQL. |
| RLS on every table | Defence in depth; extra effort in migrations and tests. |
| Replace hosted auth/storage with custom Argon2 auth and S3-compatible storage | Greater control and portability; the team takes on security responsibility. |
| Not an e-commerce store: catalogue for discovery, WhatsApp for sales (*Reported*, published case study) | Fits an existing sales workflow with variable pricing; no cart, checkout, accounts, fixed pricing, inventory or order management by design. |
| Keep image processing rather than storing originals (*Reported*) | Preserves the privacy boundary (metadata removal); requires testing the real runtime. |
| Enforce layer boundaries with lint rules | Architecture stays honest over time; some boilerplate. |
| Theme tokens with contrast checks in the build | Branding can vary per client without breaking accessibility. |

Trade-offs are the author's interpretation, not statements from the ADRs. Reasons behind each decision are **Unverified**.

## Technical challenges

- Migrating hosting twice and replacing authentication and storage providers while keeping a layered design.
- Keeping multi-table product writes atomic.
- Keeping search consistent with product data.
- Preserving URLs across renames.
- Preventing secrets from leaking into build artifacts.
- **Image pipeline in production (Reported, published case study):** intermittent image failures were traced across upload, validation, processing, storage, delivery and browser. Different guarantees were failing at different boundaries, including the edge runtime's CPU budget during transformation and metadata-stripping behaviour that differed on the deployed processor. The team chose to keep image processing as a privacy and security boundary, normalised uploads to WebP, and tested the invariants (malformed, truncated, metadata-bearing and polyglot files, dimensions, re-encoding) against the deployed runtime. The repository review confirms upload validation and re-encoding exist; it does not cover this episode, and its relevance to the newer branch is **Unverified**.
- **Product-specific link previews (Reported):** the WhatsApp enquiry message carries the product page address, so the chat preview comes from that page's Open Graph metadata. This is why every product page needs correct, product-specific metadata.

## Known limitations and improvement opportunities

- **Unmerged branch / stale master (Verified):** the current implementation is not on the default branch. *Opportunity:* merge, or archive and document the canonical branch.
- **Review coverage (Verified):** not every historical revision was reviewed in full.
- **Test claims:** the 456 and 252 figures are *Reported* only. *Opportunity:* publish CI evidence if a quantified claim is wanted.
- **Operational maturity:** uptime and incident statistics are **Unverified**.
- **Reusability:** one client deployment only; multi-client operation is **Unverified**.
