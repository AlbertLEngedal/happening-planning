# Status and handoff

Last updated 2026-12-02. Read this first when picking the work up on a new machine or in a new session.

## Where we are
Stage 1 (discovery and rough plan) from [stages.md](stages.md). Done so far:
- Repo set up: context, stages, principles, open questions.
- First mockup: [mockups/overview.html](../mockups/overview.html), live at https://albertlengedal.github.io/happening-planning/
  - **Overview view:** app shell with sidebar, "Needs you today" action cards, KPIs with sparklines, deliveries by day (click a day), order pipeline, revenue chart, gear booked per category, upcoming orders, ads (Google/Meta), money owed.
  - **System map view** (sidebar → System map, or `#system`): sources → Happening Ops modules → Tripletex / Google Ads / Meta Ads / maps, a "one order start to finish" strip, and the 3 big open questions.
- **System plan:** [diagrams/system.html](../diagrams/system.html), live at https://albertlengedal.github.io/happening-planning/ (the site root now opens it). The one place for how the system works underneath: big-picture diagram, one order start to finish, data sketch, a plan card per part (plan + open questions + who answers), and a register of every open question. Plan content lives in the `PLANS` array in the page's script; edit there and both the cards and the register update.
  - Researched 2026-11-28: Tripletex API needs no approval for our own integration (token made in Tripletex; free test company). Google Ads reporting: Cloud project + "Explorer" access, mostly auto-approved. Meta: own ad account needs Standard access; system user token may need App Review (unverified).
  - Works on phones (2026-11-28): below 760px the diagrams become grouped lists ("Full diagram" toggle shows the canvas), the order timeline is vertical, and the open-questions table is a list.
  - Phone web app (2026-11-28): bottom tab bar, no pinch zoom, home-screen install (`manifest.webmanifest`, `icons/`), keyboard-friendly inputs.
  - Notes on decisions: tap a decision, write, **Save** commits `docs/notes/notes.md` via the GitHub API (token pasted once per device). Read notes there at the start of a session.
- UI mockup (Overview) is still at `mockups/overview.html`, linked from the plan page.
- 2026-11-28 findings: the webshop is Felix's own Lovable app on Supabase (probably Lovable Cloud) with orders, customers, products, packages, admin, Stripe and Vipps already built. See [context.md](context.md). Orders are mostly typed into Tripletex by hand; products exist in both, with no master.
- [0006](decisions/0006-project-view.md) (proposed): Ops is organised around projects, one page per job from contact to paid. Next mockup.
- [0007](decisions/0007-open-source-scanning.md) (agreed): open-source scanning, Scandit only as fallback.
- Decisions: [0004](decisions/0004-product-master.md) webshop DB owns products (proposed), [0005](decisions/0005-separate-ops-app-shared-db.md) Ops is a separate app on the same database (agreed).
- Porting the website may become in scope. Not decided.
- Not yet shown to Felix.

## Answers so far (2026-11-28, from docs/notes/notes.md)
- Many orders come by email; Felix replies fast and personally → quick entry form v1, Claude drafting soon.
- Not decided, to discuss. Leaning: serials for lights, speakers and pricey gear, count for bulk; default buffer, tune per product later.
- Deliveries are ad hoc: no drivers, no own van (goal: rent per delivery). Keep it a simple job list; no driver app now.
- Ops is its own app with its own database (not Lovable Cloud); host still open (Supabase or other).
- Import Tripletex customers. Products edited in one place: Ops or webshop admin (Felix decides).
- Felix owns Google Ads and Meta Business Manager. Meta is analytics only, not day one.

## Inventory direction (2026-11-28, leaning)
- Check-out and check-in per project from the pick list. Blind count: staff scan/count what is there, Ops decides what is missing.
- Serialised: scan each. Bulk: count, or scan a labelled stack/crate. Consumables: count out, not expected back.
- Scanning must be near-instant: continuous camera mode, QR/Data Matrix labels. Open source first (BarcodeDetector + zxing-wasm); compare with a Scandit trial and only pay if clearly faster and cheap.
- 2026-12-02: replied to Scandit sales. Told them: own web app (PWA, iPhone + Android), mostly single scanning in continuous mode, multi-scan maybe for crates, about 3 devices to start (not fixed). Asked what they see as Scandit's advantages over open source. Did not ask for a trial or a quote; waiting for their reply.
- 2026-12-02: Scandit offer: Web SDK, minimum tier = up to 10 devices for 900 EUR/year (unlimited scans, MatrixScan Batch, support, updates). Their pitch vs open source: support, speed/accuracy, multi-scan. Replied: we go open source and may come back if it falls short. See [0007](decisions/0007-open-source-scanning.md).

## Who decides
- **Felix:** major calls (scope, money, keeping Lovable) and how the product feels to use. Only these go to him.
- **Me (builder):** all design decisions. Questions to the accountant, agency or Felix that are just facts are mine to gather.
- The system plan's Decisions section is split the same way ("For Felix" / "My calls"); tag each item `felix` or `me` in `PLANS`.

## Next steps
1. Share the live link with Felix. Go through the open-questions register on the system plan with him, starting with: Lovable Cloud or own Supabase (direct DB access?), keep Lovable or move to GitHub, webshop as product master.
   - Sign up for a Tripletex test company (no need to wait for Felix).
2. Get Happening's logo and brand colours. Swap them into the mockup (the current "h" mark is a placeholder; the Tripletex logo is a placeholder too).
3. Mock up the next screen in detail. Candidates: Orders, Gear & calendar, Deliveries, Invoices, Marketing. Let Felix's answers pick the order.
4. Start stage 2: data model (customer, order, line item, product/unit, booking period, delivery job, invoice, campaign) and integration boundaries. Write decisions in `decisions/`.

## How mockups are made
- Single self-contained HTML files in `mockups/`. Every push to `main` redeploys GitHub Pages (`index.html` at repo root redirects to the overview).
- The look copies shadcn/ui (Geist font, neutral cards, 8–12px radii) so screens map to real shadcn components later. Icons: Lucide (shadcn's icon set), loaded from unpkg.
- Light mode only for now.
- **Quality bar:** the user wants polished, intuitive, app-like mockups from the first iteration: real icons, integration logos, colour with meaning, action-first layout. A plain cards-and-charts dashboard was rejected.
- **The repo is public**, so example data must use invented company and person names. Never real local businesses next to fake invoices or debts.

## Colour key (used everywhere: nav, badges, charts, system map)
| Area | Colour | Hex |
|---|---|---|
| Orders | blue | `#2f6fdf` |
| Gear / availability | violet | `#7b4fd8` |
| Deliveries | orange | `#e46f17` |
| Money / invoicing | teal | `#0e9484` |
| Marketing / reports | magenta | `#cf3d8a` |
| Overdue only | red | `#d33a3a` |

Each colour has a soft tint for backgrounds (see the `:root` block in the mockup). See [decisions/0001-domain-colours.md](decisions/0001-domain-colours.md).

## Environment notes
- The git identity for this repo was set locally (`git config user.name/user.email`). Set it again on a new machine if commits fail with "Author identity unknown".
- `gh` CLI is used for GitHub (Pages was enabled with `gh api`).
- Node was not installed on the first machine, so JS in mockups was not syntax-checked locally.
