# Review checklist
## Before
- Inspect project, instructions, dependencies, modules, component catalogue, design tokens, API contracts and tests.
- Choose or preserve approved stack and rendering strategy; identify state ownership and access boundaries.
- Search for reusable components/hooks/utilities; justify new dependencies, abstractions and public contract changes; ask for required approval.

## After
- Cohesive feature boundaries, inward dependencies where layered; no mandatory empty layers or new generic framework.
- Atomic Design taxonomy fits responsibility; shared UI independent of business features; functional organisms expose focused typed contracts; one owner per behavior; variants/composition avoid flag explosion.
- TypeScript strict; no unsafe assertions or any to evade typing; meaningful rule extraction, no overfragmentation.
- Global tokens/themes and semantic styles; icons, keyboard, focus, contrast, responsiveness and reduced motion appropriately handled.
- Local, shared, form, URL and server state not duplicated; no avoidable effects; typed centralized API boundaries, cache scope and error states.
- Authentication/authorization enforced server-side; no exposed secrets or cross-tenant data leakage; permission connector and storage boundaries appropriate.
- Rendering selected per surface; public SEO and hydration checked when applicable; performance optimization justified.
- Spanish behavior tests, TDD for complex logic/bugs, real implementations or functional fakes; run affected checks, report skipped verification. Do not silently weaken safeguards.
- Document relevant public changes. Correct violations or request explicit exception.
Final response: summarize changes, decisions, verified tests, and limitations briefly.
