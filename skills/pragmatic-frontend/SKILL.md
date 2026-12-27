---
name: pragmatic-frontend
description: Design, implement, refactor and review pragmatic frontend applications using framework-independent engineering principles, adaptable Clean Architecture, Atomic Design, SOLID, typed component contracts, accessible design systems, state ownership, API integration, rendering and SEO. Use for new or existing web frontends, including React, TanStack Start, Astro, ERP, CRM, ecommerce and informational websites.
---
# Pragmatic Frontend v1.0
Derived from Pragmatic Engineering v3.0. Retain its simplicity, strict typing, composition, behavioral tests and approval rules; use this skill's frontend-specific guidance where generic backend conventions do not fit. Do not require object-oriented UI, layered architecture for simple features or an obligatory framework.

## Workflow
1. Inspect existing instructions, stack, module boundaries, shared components, design tokens, hooks, utilities and contracts. Search before adding.
2. Identify requirements, security boundaries, rendering and SEO needs, state ownership and the smallest complete solution.
3. For a new project, propose and obtain approval for the stack. For an existing project, preserve its stack. Obtain approval before adding dependencies, changing public contracts or undertaking major architectural changes.
4. Read the relevant references below. Apply adaptable architecture and Atomic Design without empty layers. Reuse or extend existing components through typed contracts and composition.
5. Implement the smallest complete solution. Use TDD for complex logic and bug fixes. Preserve behavior, accessibility, security and correctness.
6. Review the diff using the checklist, run relevant checks, report actual verification and remaining limitations. Fix violations or ask for an exception.

## References
- [Stack selection](references/stack-selection.md): greenfield projects, choosing frameworks and optional libraries.
- [Architecture and structure](references/architecture.md): boundaries, feature ownership and layout.
- [Atomic Design and SOLID](references/components.md): component contracts, variants, composition, hooks, reusable behavior.
- [Coding style](references/coding-style.md): TypeScript, frontend conventions and anti-overengineering.
- [State and data](references/state-and-data.md): local/global/remote state, API clients, forms, tables, persistence.
- [Design system](references/design-system.md): tokens, semantic CSS, themes, icons and UI primitives.
- [Rendering and SEO](references/rendering-seo.md): CSR/SSR/static/hybrid, indexing, metadata and performance.
- [Security and errors](references/security-errors.md): authorization, sessions, validation, tenant isolation and error states.
- [React and TanStack profile](references/react-tanstack.md): recommended interactive application stack.
- [Astro profile](references/astro.md): content-first sites, selective interactivity and optional integrations.
- [Testing](references/testing.md): tests, TDD, real implementations and functional fakes.
- [Review checklist](references/review-checklist.md): final quality gates.
