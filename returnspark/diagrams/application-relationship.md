# Application Relationship

```mermaid
flowchart TB
    subgraph LP[Landing Page - own codebase]
        L1[Static HTML, Tailwind Play CDN, vanilla JS]
        L2[(Static copies of some catalogue images)]
    end
    subgraph DC[Digital Catalogue - own codebase]
        D1[Next.js full-stack app]
        D2[(PostgreSQL)]
        D1 --- D2
    end
    V((Visitor))
    W[WhatsApp]
    V --> LP
    LP -. "hyperlink only" .-> DC
    LP --> W
    DC --> W
```

**Reading the diagram**

- The dotted line is a plain outbound link followed by the visitor's browser.
- There is **no** shared backend, API call, shared database or shared codebase (none identified in the sources reviewed).
- The static image copies are not fetched live from the catalogue.
