# happening-planning

Planning repo for an internal ops tool for **Happening Utleie** (happening-utleie.com), an event-equipment rental company in Kristiansand. Owner: Felix.

## What this repo is (and isn't)
- **Is:** the plan. Docs, decisions, mockups, diagrams, and the proposed structure of the product repo.
- **Isn't:** the product. Production code lives in a separate repo. Code here is throwaway (mockups, prototypes, rendered diagrams).
- Output of this repo = a good plan + a good skeleton/conventions for the product repo.

## Working rules
- Low threshold for committing and pushing straight to `main`. Small, frequent commits are fine.
- **Rule #1: use existing open-source frameworks instead of hand-rolling.** (shadcn/ui, TanStack, etc.) Borrow patterns from existing products and shape them around our system.
- UI is component-based. Mockups should use the same component library we plan for the product, so they translate directly.
- Build order: the system (data + integrations) first, then Claude/AI on top, then the app/website surface.
- Record decisions in `docs/decisions/` (one short file per decision, numbered) so the product repo can inherit them.
- **Start every session by reading `docs/status.md`** (where we are, next steps, mockup conventions, colour key). Update it before ending a session.
- Mockups must be polished from the first iteration: app-like layout, Lucide icons, integration logos, the colour key from `docs/status.md`, light mode.
- The repo is public and served on GitHub Pages: use invented names in example data.

## Layout
- `docs/` – context, stages, principles, open questions, decisions
- `mockups/` – rendered UI mockups (HTML/React)
- `diagrams/` – system/flow diagrams
