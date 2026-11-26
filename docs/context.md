# Business context

Snapshot from the public site (2026-11-26). Verify with Felix.

- **What:** rental of event gear: sound/PA, lighting/effects, tents and floors, tables/chairs, stages, fences, bars/fridges, toilet trailers, slush/popcorn/cotton-candy machines, plus drinks/snacks. Prebuilt packages ("Festpakke", "Scenepakke"). Also venue rental, DJ/entertainment booking, crew and rigging.
- **Where:** Kristiansand; serves Agder (Lyngdal to Arendal). Office Sagmyra 23, warehouse Skibåsen 8.
- **Ordering:** webshop cart with rental start/end dates, price by rental days × qty. Some items are "price on request" and need a quote. After checkout a project manager follows up.
- **Fulfilment:** Happening delivers/rigs/picks up, *or* self pickup, *or* "Klikk & hent" fixed slots (Thu pickup at Sørlandsparken, Sun return at Skibåsen).
- **Payment:** card, invoice, or reserve without paying. Vipps "coming soon".
- **B2B:** Standard (free, 5% bonus) and Premium (390 kr/mo, 8% bonus, member prices, dedicated PM). Custom framework agreements.
- **Existing tech:** custom SPA webshop by Proffnettside AS, **Supabase backend** (product images in Supabase storage). Matters a lot: it's either where orders already live, or something we integrate with.

## What Felix wants (rough)
An internal tool to plan orders, plan deliveries, create/track invoices, and connect Tripletex (accounting), Google Ads and Meta Ads. Later: Claude integrated on top, and an app or website.
