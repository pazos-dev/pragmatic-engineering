# Stack selection
Keep framework-independent requirements separate from implementation choices. Ask only questions that materially affect the stack: project type, interactivity, public/indexable content, rendering, existing API, authentication, deployment constraints, accessibility and team experience. Propose a minimal stack with rationale, alternatives, optional additions, tradeoffs and rendering mode. Obtain approval before a greenfield implementation or adding/replacing dependencies. Preserve existing choices unless a change is authorized.

## Profiles (recommendations, not requirements)
- Interactive management applications, ERP/CRM, complex ecommerce: React with TanStack Start or existing equivalent; prefer CSR for private screens when appropriate; SSR or prerender public pages when useful.
- Informational portal, landing, documentation, blog: Astro with static output by default when content permits; add server rendering only when requirements warrant it and hydrate interactive islands selectively.
- Client-only app with existing backend and no full-stack framework requirements: React/Vite or compatible existing stack.
- Other stacks: justify using the same criteria. Verify official docs for the installed versions before relying on framework-specific behavior.

Choose libraries by responsibility and actual needs. TanStack Query, Router, Form, Table, Zustand, CASL and OpenAPI clients are recommended in the React profile when applicable, not mandatory for every project. TanStack DB requires a demonstrated local reactive data/optimistic synchronization need not met by existing tools. Base UI, other component kits, icon sets, motion, charts and additional libraries are optional; ask before adoption. Do not install dependencies merely to satisfy a checklist.
