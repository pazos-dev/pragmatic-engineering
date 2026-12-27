# Rendering and SEO
Choose rendering by project and route:
- CSR/SPA: private ERP/CRM/dashboard when indexing not needed and client-only behavior is appropriate.
- SSR: dynamic public content requiring initial HTML, including product/category pages where freshness matters.
- Static/prerendered (SSG): stable content suitable for build-time HTML.
- Hybrid: mix strategies; select by content, freshness, interactivity, deployment cost and accessibility.
SEO is conditional on indexable surfaces; do not impose SSR or SEO on private pages. Prevent private indexing where appropriate, but robots/noindex is not authorization. Public indexed pages must expose meaningful initial content. Preserve hydration determinism and server/client boundaries; do not leak personalized responses through shared caches.

## SEO checklist for public sites
Use unique titles and descriptions, semantic HTML and headings, descriptive stable URLs and correct status codes, canonical links, sitemap and appropriate robots/indexing controls. Define Open Graph and social previews when relevant. Use valid JSON-LD structured data aligned with visible content (products, offers, business, breadcrumbs where applicable). Handle pagination, filter duplication, redirects, missing products and localized pages/hreflang when relevant. Optimize images with dimensions, appropriate formats and meaningful alt text; lazy-load noncritical assets. Measure LCP, INP, CLS and actual rendering performance rather than promising rankings. Keep content usable before hydration where possible. Verify metadata, HTML, crawlability and canonical behavior in the final built output; report checks that were not performed.
