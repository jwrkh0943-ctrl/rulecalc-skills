---
name: etsy-fee-stack
description: Compute what Etsy actually takes from a 2026 order — 6.5% transaction fee, 3% + $0.25 payment processing, $0.20 listing fee, and 15%/12% Offsite Ads — and the net the seller keeps. Use when an Etsy seller asks about pricing, margins, "why is my payout smaller", or whether a discount still earns money.
---

# Etsy fee stack (2026)

Sellers lose money because they price against the 6.5% transaction fee and forget
processing, the listing fee and Offsite Ads. Compute the whole stack.

## When to use

- Pricing a new listing: "what should I charge to keep $25?"
- Explaining a payout: "the order was $45, why did I get $40?"
- Judging a sale/discount, or whether Offsite Ads is eating the margin.

## 2026 fee components

| Fee | Rate | Charged on |
|---|---|---|
| Transaction fee | 6.5% | item price + shipping |
| Payment processing | 3% + $0.25 | order total |
| Listing fee | $0.20 per item | each item sold |
| Offsite Ads | 15% — or 12% once the shop passed $10,000 in 365-day sales | item price + shipping |
| Regulatory operating fee | varies by country (not in this model) | order total |

Authority: Etsy Seller Handbook, Fees & Payments Policy. Calculator:
<https://rulecalc.io/microcalc/etsy-fee-calculator.html>

## Procedure

1. Order total `T = (item price × quantity) + shipping`.
2. Listing fee `= $0.20 × quantity`.
3. Transaction `= 0.065 × T`.
4. Processing `= 0.03 × T + $0.25` (per order, not per item).
5. Offsite Ads, only if the sale came from an ad `= 0.15 × T` (or `0.12 × T` above
   the $10,000 threshold).
6. Net `= T − (listing + transaction + processing + ads)`. Work in cents so the
   result is exact.
7. When the user is pricing, invert it: divide the target net by
   `(1 − effective fee %)` to get the price to list.

## Worked example

$40 item, $5 shipping, 1 unit, no ads:

- T = $45.00
- Listing $0.20 · Transaction $2.93 (6.5% of 45) · Processing $1.60 (3% of 45 + $0.25)
- Fees $4.73 → **net $40.27**, an effective 10.51% of the order.

With Offsite Ads at a shop over $10,000: ads = 12% × $45 = $5.40, so fees $10.13
and net $34.87 — the ad alone costs more than every other fee combined.

## Pitfalls

- **Tax collected from the buyer** (sales tax/VAT) is not seller income but still
  flows through processing — never count it as revenue.
- **Shipping charged at cost still pays 6.5%**; "free shipping" prices the fee into
  the item price.
- **Currency**: the $0.25 fixed part is per currency region on Etsy; this model is
  USD.
- **The listing fee is per item sold**, not once per listing — a 3-unit order pays
  $0.60.
- A refund does not always return fees; say so instead of promising a full refund.

## Disclaimer

Not financial advice; Etsy changes fees. Confirm against the Seller Handbook
before repricing a live shop.

## Related

`global-tax-rules-2026` (rule `etsy-fees-2026`); the `rulecalc-mcp` server exposes
`calculate_etsy_fees`.
