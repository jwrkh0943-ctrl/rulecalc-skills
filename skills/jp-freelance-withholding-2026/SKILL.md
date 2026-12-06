---
name: jp-freelance-withholding-2026
description: Work out Japanese withholding tax on freelance and side-job fees (10.21%, or 20.42% above ¥1,000,000 per payment) and the consumption-tax treatment under the qualified invoice system. Use when a Japanese freelancer or a company paying a Japanese contractor asks how much withholding applies, what the contractor actually receives, or how to issue an invoice with the right tax.
---

# Japan: freelance withholding and consumption tax (2026)

When a company pays an individual (sole proprietor, freelancer, side-job worker)
for a service, Japanese law requires the payer to withhold income tax at source —
so the invoice total and the money received are different numbers.

## When to use

- "How much withholding comes out of a ¥X fee?"
- "What will I actually receive?"
- "Do I charge 10% consumption tax, and what do the invoice transitional measures mean?"

## Constants (2026)

| Item | Value |
|---|---|
| Withholding rate on fees | **10.21%** (10% income tax + 0.21% reconstruction surtax) |
| Above ¥1,000,000 on a single payment | **20.42%** on the excess over ¥1,000,000 |
| Withholding threshold | ¥1,000,000 per payment |
| Consumption tax, standard | 10% |
| Consumption tax, reduced | 8% |
| Qualified-invoice transitional measures | 20% or 30% deduction for certain untaxed suppliers |

Authority: National Tax Agency (NTA) Japan — 所得税法第204条 withholding, and the
qualified invoice system transitional measures. Calculator:
<https://rulecalc.io/jp-calc/freelance-tax-invoice-calculator.html>

## Procedure

1. Start from the **fee excluding consumption tax** (報酬).
2. `withholding = fee × 10.21%` when the payment is ¥1,000,000 or less.
3. Above ¥1,000,000 in one payment: `¥1,000,000 × 10.21% + (fee − ¥1,000,000) × 20.42%`.
4. Consumption tax (10%) is added separately and **is not itself withheld**.
5. `amount received = fee + consumption tax − withholding`.
6. Ask whether the payer is a company: withholding is the payer's obligation on
   fees paid to individuals, not something the freelancer elects.

## Worked example

Fee ¥300,000, consumption tax 10%, paid by a company:

- Consumption tax: ¥30,000 → invoice total ¥330,000
- Withholding: 300,000 × 10.21% = **¥30,630**
- Received: 330,000 − 30,630 = **¥299,370**

A ¥1,500,000 single payment: withholding = 100,000 × 10.21% (= 102,100) + 500,000
× 20.42% (= 102,100) = ¥204,200.

## Pitfalls

- **Withholding is a prepayment of the freelancer's income tax**, not an extra tax;
  it is credited on the final return. Saying "you lost ¥30,630" is wrong.
- The 20.42% tier applies to the **excess** over ¥1,000,000 per payment, not the
  whole amount.
- Splitting one job into several payments changes the tier — but deliberately
  splitting to dodge withholding is not advice you should give.
- **Consumption tax and withholding bases differ**: withholding is computed on the
  fee excluding consumption tax.
- A freelancer whose income is small may be exempt from charging consumption tax;
  the invoice transitional measures (20%/30%) cover how the buyer credits it —
  explain, do not decide.

## Disclaimer

Not tax advice. Confirm with the NTA or a 税理士 before invoicing or withholding.

## Related

`global-tax-rules-2026` (rule `jp-freelance-withholding-2026`).
