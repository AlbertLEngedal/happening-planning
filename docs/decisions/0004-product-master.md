# 0004: The webshop database owns the product list

**Status:** Proposed 2026-11-28. Confirm with Felix.

**Decision:** Products live in one place: the webshop's database (the same one Ops will use). Tripletex gets a copy of each product (number, name, price, VAT, account) pushed automatically when a product is created or changed. Nobody edits products in Tripletex.

**Why:**
- Today there is no master: products exist in both Tripletex and the webshop, kept apart by hand.
- The webshop already holds everything rental needs (rental price multipliers, quantity discounts, packages, add-ons, images). Tripletex holds only what invoicing needs.
- Ops needs products for availability anyway, so it reads them straight from the same database.

**How:**
- One-time match of existing Tripletex products to webshop products; store the Tripletex product id on each webshop product.
- The accountant sets the VAT code and revenue account per category; products inherit it.
- Packages are not products in Tripletex: invoice lines list the parts, or one line per package (decide with the accountant).
