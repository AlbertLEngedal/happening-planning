# 0006: The project is the main view

**Status:** Proposed 2026-11-28. Design call (builder); check that it feels right to Felix.

**Decision:** Ops is organised around **projects**. A project is one job for one customer: from the first contact to the gear back and the invoice paid. Everything about that job lives on one page.

**The project page:**
- **Lifecycle bar** at the top: Contact → Quote → Confirmed → Out → Back → Invoiced → Paid. The current step shows what to do next.
- **Customer and contact log:** who, B2B tier, emails and calls about this job.
- **Gear:** lines, packages, reserved dates, serials where tracked, return check.
- **Logistics:** delivery and pickup jobs, address, times.
- **Money:** quote, invoice and payment status (Tripletex, Stripe/Vipps).
- **Notes and files:** internal notes, quote PDF, photos from the return check.
- **Source:** where the customer came from (ad click, webshop, email).

**Around it:**
- The overview becomes a list or board of projects by step, plus "needs you today".
- Gear, deliveries and invoices screens stay, but each row links back to its project.

**Data:** the order record is the project (one row, status = lifecycle step). Quote revisions, lines, jobs and invoices hang off it. No separate "project" table unless one event needs several orders.

**Open:** is one event ever several orders (e.g. extra gear added later)? If yes, project = a group of orders.
