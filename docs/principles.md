# Principles & candidate stack

## Principles
1. Open source first. Don't hand-roll what a maintained library does.
2. Copy good patterns. Rental-ops tools (Booqable, Current RMS, Rentman) already solved most of these UX problems. Study them, then shape them to Happening.
3. System before surface. Data model and integrations first, AI second, app/website third.
4. Components everywhere. Mockups use the real component library.

## Candidate stack (not decided; see open questions)
| Need | Candidates |
|---|---|
| UI components | shadcn/ui + Tailwind |
| Tables / data grids | TanStack Table (via shadcn data-table) |
| Server state | TanStack Query |
| Calendar / scheduling | Schedule-X, FullCalendar, or react-big-calendar |
| Charts | Recharts (shadcn charts) |
| Forms | react-hook-form + zod |
| Admin scaffolding | Refine (optional) |
| Backend / DB / auth | Supabase (the webshop already uses it) |
| Accounting | Tripletex API |
| Ads | Google Ads API, Meta Marketing API |
| Maps / routing | MapLibre + OSRM / Google Routes |
