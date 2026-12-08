# Digital Catalogue Architecture

## Layers (newer unmerged branch)

Derived from the repository review. `master` is stale and not depicted.

```mermaid
flowchart TB
    APP[app: Next.js routes] --> IF[interfaces: HTTP handlers, security, loaders, SEO, cron]
    UI[ui: public catalogue, admin, theming] --> APP
    IF --> AP[application: use cases and ports]
    INF[infrastructure: database, auth, storage, rate limiting, logging] -. implements ports .-> AP
    AP --> CORE[core: domain]
    CFG[config: environment and security] -.-> INF
    CFG -.-> IF
```

The layer names and responsibilities are verified. Arrow directions are the author's conceptual reading of "use cases and ports" and "adapters"; the exact lint-enforced rules are not described in the sources reviewed.

## Deployment A: published case study description

Source: public CYS case study, undated. Reported; may be historical.

```mermaid
flowchart LR
    B[Browser] --> W[Cloudflare Workers<br/>Next.js via OpenNext]
    W --> SB[(Supabase<br/>data)]
    W --> SS[(Supabase Storage)]
    CI[Cloudflare Images<br/>public image delivery] --> B
    SS -.-> CI
```

The link between storage and image delivery is a simplification; the case study lists the components but not the wiring.

## Deployment B: newer unmerged branch (repository review)

Source: read-only repository review, December 2026. Reported by the branch; live status not established.

```mermaid
flowchart LR
    B[Browser] --> E[Cloudflare: DNS, TLS, edge]
    E --> N[Railway Node host<br/>Next.js app]
    N --> P[(Railway PostgreSQL<br/>RLS on all tables)]
    N --> S[(Private S3-compatible storage)]
    J[Scheduled cron calls] --> N
```

## Timeline status

```mermaid
flowchart LR
    V[Vercel] --> CW[Cloudflare Workers] --> R[Railway]
```

Stage order is from the repository review. Which stage was live when, and which is live now, is **unresolved**. Deployment A corresponds to the middle stage; Deployment B to the last.

No hostnames, project identifiers or configuration are shown by design.
