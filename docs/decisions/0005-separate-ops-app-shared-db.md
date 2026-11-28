# 0005: Ops is a separate app on the webshop's database

**Status:** Agreed 2026-11-28 (Albert). Confirm with Felix.

**Decision:** Happening Ops is its own app, not pages inside the webshop's `/admin`. It uses the same Supabase database as the webshop, so orders, products and customers are never synced or copied.

**Why:**
- Different users: staff, project managers and drivers on phones, not shop customers.
- An Ops change can't break checkout.
- Lovable's chat edits and hand-written Ops code would fight over the same files.
- A second database would mean syncing orders and products, the exact problem we're removing.

**Later:** product and discount pages stay in the webshop admin at first, then move into Ops. If the website is ported, shop and Ops become two apps in one repo with shared database types.

**Risk:** both apps depend on the same tables, so schema changes need one owner (today: whoever edits in Lovable).
