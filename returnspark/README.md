# ReturnSpark

ReturnSpark is the client company. This case study documents the work CraftYourSystems (CYS) undertook for it: **two independent applications**, a static landing page and a full-stack digital catalogue.

| Application | What it is | Write-up |
| --- | --- | --- |
| Landing Page | A static HTML5 website (Tailwind CSS Play CDN, vanilla JavaScript) presenting the business and its occasion-based gift collections. | [landing-page](landing-page/README.md) |
| Digital Catalogue | A full-stack Next.js (App Router) + TypeScript application with PostgreSQL, a layered architecture, an admin dashboard and a public product catalogue. Designed as a reusable CYS platform; ReturnSpark was its first client deployment. | [digital-catalogue](digital-catalogue/README.md) |

This engagement is showcased with the client's permission. That permission does not transfer intellectual property or ownership; see the [repository README](../README.md#ownership-and-licence).

## Business problem and solution

**Problem (Reported, published case study):** the client already sold through WhatsApp. Products were visual and numerous, and showing the range meant sending photographs one at a time, which does not scale to a catalogue of more than a hundred products. The real need was to let customers move from discovering a product to enquiring about it.

**Key product decision (Reported):** CYS deliberately did **not** build an online store. Pricing and quantities varied by conversation, so carts, checkout, accounts and fixed pricing would have replaced a sales workflow that already worked. The catalogue became the **discovery layer** and WhatsApp stayed the **sales layer**. Each product's enquiry action opens a WhatsApp conversation that identifies the product.

**Solution:** a lightweight static brand site introducing the business and its collections, paired with a separate catalogue application that lets the client manage products without a developer and lets visitors browse, search and enquire.

**Not built, by design (Reported):** cart, checkout, customer accounts, fixed product pricing, inventory management, order management.

**Outcomes:** the published case study says the system is live and "has generated customer enquiries", and deliberately publishes no traffic, conversion or revenue figures. Neither does this documentation. The enquiry statement is *Reported* and undated; it was not independently verified.

## Customer journey

**Discover the business → Browse the catalogue → Enquire through WhatsApp.**

1. A visitor arrives at the landing page and learns about the business and its curated collections.
2. The landing page links the visitor out to the catalogue.
3. In the catalogue the visitor browses categories, searches, filters and opens product pages.
4. Both applications provide a path to a WhatsApp enquiry.

Diagram: [customer-journey](diagrams/customer-journey.md)

## Relationship between the two applications

**Verified:**

- They are separate applications in separate codebases.
- The landing page links visitors to the catalogue.
- Both provide WhatsApp enquiry paths.
- The landing page contains **static copies** of some catalogue product images. It does not fetch them live.
- **No shared backend, API integration or shared codebase was identified.**

They are **not** one integrated full-stack system. The only runtime connection is an ordinary outbound hyperlink. (The published case study speaks of two "surfaces" of one system; in engineering terms they are independent applications.)

Diagram: [application-relationship](diagrams/application-relationship.md)

## Engineering themes across both applications

| Theme | Landing Page | Digital Catalogue |
| --- | --- | --- |
| Complexity budget | Deliberately minimal: one HTML page, no build step. | Layered, with enforced dependency boundaries. |
| Content changes | Edit the page and redeploy. | Admin dashboard, no code change needed. |
| SEO | Meta, Open Graph, JSON-LD, sitemap, robots. | Same families of signals, generated per page. |
| Testing | None identified. | Extensive (see catalogue write-up). |
| Release safety | Demonstrated release and rollback via pull requests. | CI workflows; architecture decision records. |

The contrast is deliberate: a simple static page suited the marketing need, while the catalogue needed a real data model, authentication and administration.

## Evidence and architecture timeline

The catalogue's most recent implementation lives on an **unmerged branch**, and its `master` branch is **stale**; `master` is not treated as the current implementation. The published case study and the newer branch describe different deployment architectures. Both are presented, and neither is claimed to be the confirmed live production architecture. See [Architecture evolution](digital-catalogue/README.md#architecture-evolution).

## Documents

- [Landing page](landing-page/README.md)
- [Digital catalogue](digital-catalogue/README.md)
- [Diagrams](diagrams/)

## Further reading

CYS's own published write-up of this engagement: [ReturnSpark: Turning a WhatsApp Sales Process into a Digital Catalogue](https://craftyoursystems.in/studio-log/returnspark/) (CYS Studio Log). This showcase adds engineering detail and does not reproduce that page.
