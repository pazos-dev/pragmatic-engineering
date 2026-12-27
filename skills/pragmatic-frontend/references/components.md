# Atomic Design and SOLID
Use Atomic Design as a taxonomy within presentation, not a prescription for business layers.
- Atom: reusable primitive (Button, Input, Icon).
- Molecule: small cohesive combination (SearchField, FormField).
- Organism: substantial functional or visual section (DataTable, PaymentMethodSelector).
- Template: reusable page layout structure.
- Page: concrete route composition.

Components may skip levels and compose peers when responsibility warrants it; avoid dependency cycles and empty directories. Domain-neutral atoms/molecules/organisms may live in shared UI; business organisms belong to their feature. A functional organism may call feature hooks and expose a simple reusable public contract; keep business decisions, transport, validation rules and orchestration in their owning functions/hooks/use cases. Separate presentation from logic when warranted, not one wrapper per component.

## Extensibility
- SRP: one cohesive responsibility; avoid god components and hooks.
- OCP: extend anticipated variation with typed props, discriminated unions, variants, children/slots and composition rather than editing every consumer.
- LSP: variants preserve documented semantics, interaction and accessibility; no surprising behavioral substitutions.
- ISP: expose only meaningful props and actions; favor focused contracts over boolean explosions.
- DIP: depend on relevant typed contracts at real boundaries; do not create an interface for every component.
Use boolean props for independent flags (disabled, loading); unions for mutually exclusive modes (primary/secondary/danger); slots/children for structural variation; feature hooks for reusable behavior. Prefer sensible defaults and avoid contradictory prop combinations. Do not use flags to bypass validation or authorization.

Every shared behavior has one owner. All Button consumers receive its common hover/focus/disabled behavior; changes to a payment feature's rules propagate to all its functional organisms. Reuse through composition instead of duplicated styles/events or inheriting React components. Search existing code before extracting. Do not merge semantically distinct components merely because they look alike.

## React-specific conventions
Use function components and hooks; keep render pure, do not call hooks conditionally, avoid mirroring props or derived state, and use effects for synchronization with external systems, including cleanup. Extract hooks for cohesive reused stateful behavior or complex coordination, not every useState. Keep event handlers explicit. Default to accessible native elements and meaningful controlled/uncontrolled APIs; avoid redundant prop drilling and global state.
