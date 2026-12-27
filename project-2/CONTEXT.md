# CONTEXT.md — Project 2: KhanaBox Supplier Invoice Checker

## Goal
Build a single-file web app (`index.html`) that compares KhanaBox supplier invoices against purchase orders (POs) and marks each invoice **OK** or **CHECK** with clear reasons.

## Who uses it
KhanaBox accounts staff in Karachi before deciding which supplier bills to pay.

## Data files
- `data/invoices.csv`: `invoice_no, date, supplier, po_no, item, qty, unit_price, total`
- `data/purchase_orders.csv`: `po_no, supplier, item, qty, unit_price, type` (`ONE-TIME` or `MONTHLY`)

## Rules
1. Mark every invoice **OK** or **CHECK**. Every **CHECK** must explain why.
2. Mark **CHECK** if:
   - Math total is wrong (`qty * unit_price != total`, after parsing commas like `"18,000"`).
   - Unit price differs from the PO.
   - Billed quantity exceeds PO quantity (for `ONE-TIME` POs, sum quantities across all invoices for that PO).
   - The PO number does not exist.
   - The invoice is a duplicate.
3. **Duplicate rule**:
   - Same `invoice_no` appearing more than once is always a duplicate.
   - A `ONE-TIME` PO billed again after its ordered quantity was already fulfilled is a duplicate / over-billing.
   - A `MONTHLY` PO billed in **different months** (YYYY-MM) is normal (NOT a duplicate), whereas two bills for the same `MONTHLY` PO in the **same month** is a duplicate.
   - Split/partial deliveries on a `ONE-TIME` PO whose combined quantity does not exceed the PO quantity are normal (NOT duplicates).
4. Never display "Approved" or "Paid". A human decides that.

## Do not
- One file called `index.html`, only HTML, CSS and JavaScript, do not install anything, do not change the CSV files.

## Done when
- Both CSV files load, all 15 invoices are evaluated accurately with reasons, summary shows OK/CHECK counts and Rupee totals, CHECK-only filter works, and each CHECK row has a "Reviewed by me" toggle.

## Done so far
- Full CSV parser (handles quoted comma numbers), PO comparison engine, summary KPIs (OK/CHECK counts + Rs totals), CHECK filter, and "Reviewed by me" button implemented in `index.html`.

## Next
- Verify all 15 rows against hand calculations.
