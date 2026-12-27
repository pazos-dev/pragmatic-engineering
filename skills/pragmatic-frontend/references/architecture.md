# Adaptable Clean Architecture
Organize complex applications by business feature; simple pages may use a flat structure. Create domain, application, infrastructure and presentation layers only where their responsibilities exist. Keep dependencies pointing toward inner policy; never import UI/framework/HTTP in pure domain. Presentation owns view state and interaction; application owns orchestration; infrastructure connects API, persistence and other external services. Domain owns intrinsic client-side rules when meaningful; backend remains authoritative for business invariants and writes. Do not mirror every backend entity or create a repository, mapper, use case or interface for each API endpoint by habit.
Group queries and commands logically when helpful. Use cohesive typed ports only at real seams. Use named rules/guards for repeatable business predicates or preconditions; preserve simple local conditions. Validate boundary data and never hide network I/O in a rule.

## Illustrative structure (create only used directories)
```
src/
  app/                         # providers, composition, route setup
  shared/
    ui/                        # domain-neutral atoms, molecules, organisms, templates
    styles/                    # design tokens and global style entry
    api/                       # shared transport/client
  features/
    payments/
      domain/                  # if real domain logic exists
      application/             # if orchestration warrants it
      infrastructure/          # payment-specific API integration
      presentation/            # functional organism, hooks, feature UI
  routes/                      # framework-conventional pages
```
Keep feature UI with its owning feature. Shared UI cannot import business features. Cross-feature consumption uses a narrow public API; avoid cycles. Pages compose features, templates and widgets, not raw transport calls. Keep logical responsibilities cohesive and avoid overfragmentation. Favor shallow directory depth, framework naming conventions and explicit exports. Index/barrel files may define public boundaries; never create unnecessary barrels, cycles or empty folders. Review files over 300 lines; justify over 500 as in the original standard (advisory, not a mechanical split).
