---
name: us-1099-quarterly-tax
description: Work out a US self-employed filer's federal quarterly estimated tax under the IRC §6654 safe harbor (90% of this year's tax, or 100%/110% of last year's), with the four 2026 due dates and the penalty logic. Use when a 1099/self-employed user asks how much to set aside each quarter, whether they are safe from the underpayment penalty, or how to split the annual figure.
---

# US quarterly estimated tax (1099 / self-employed)

The IRS does not wait for April: a self-employed filer pays four installments,
and the safe harbor decides whether a shortfall costs a penalty.

## When to use

- "How much should I set aside each quarter?"
- "Will I owe a penalty if I pay less than last year?"
- "I made $X this year — what do I send in?"

## Inputs you need

| Input | Why |
|---|---|
| Estimate of **this year's** total federal tax | for the 90% test |
| **Last year's** total federal tax (Form 1040 line 24) | for the 100%/110% test |
| Last year's **AGI** | picks 100% or 110% |
| Filing status | married filing separately uses a different high-income line |

If the user has only one of the two tax figures, use that one and say which test
you applied.

## Procedure

1. **90% test:** `0.90 × this year's estimated tax`.
2. **Prior-year test:** `prior-year tax × (1.00, or 1.10 when prior AGI > $150,000;
   $75,000 if married filing separately)`.
3. **Required annual payment = the smaller of the two** they qualify for. Paying
   that much in four equal installments avoids the §6654 penalty, whatever the
   final bill turns out to be.
4. Divide by 4, rounding to cents; put the rounding remainder in Q4 so the four
   installments sum exactly to the annual figure.
5. Give the dates: **2026-04-15, 2026-06-15, 2026-09-15, 2027-01-15**. Say which
   one is next if the user asks "what do I pay now".

## 2026 constants

| Constant | Value |
|---|---|
| Safe harbor — current year | 90% |
| Safe harbor — prior year | 100% (110% if prior AGI > $150,000, or > $75,000 MFS) |
| High-income AGI line | $150,000 ($75,000 married filing separately) |
| Due dates | 2026-04-15 · 2026-06-15 · 2026-09-15 · 2027-01-15 |

Authority: IRS, IRC §6654 and Form 1040-ES. Calculator:
<https://rulecalc.io/b2b-calc/quarterly-estimated-tax-calculator.html>

## Worked example

Expects $24,000 of 2026 tax; last year's tax was $20,000 with AGI $100,000.

- 90% × 24,000 = 21,600
- 100% × 20,000 = 20,000 ← smaller, so this is the required annual payment
- Per quarter: **$5,000** (due 2026-04-15, 06-15, 09-15 and 2027-01-15)

Paying $5,000 four times is safe even though the final bill is $24,000; the
$4,000 difference is settled with the return, not as a penalty.

Same facts but AGI $200,000: 110% × 20,000 = 22,000, still below 90% of 24,000, so
the required annual payment is **$22,000** → $5,500 per quarter.

## Pitfalls

- The safe harbor is about **when** tax is paid, not how much: a lower safe-harbor
  figure does not reduce the total tax owed.
- Withholding from a W-2 job counts toward the installments; ask before assuming
  the user must pay all four from savings.
- State estimated tax is separate; this covers federal only.
- Annualization (Form 2210 Schedule AI) can beat equal quarters for lumpy income.
  Mention it rather than compute it here.

## Disclaimer

Not tax advice. The authority above is the source to confirm before filing.

## Related

`global-tax-rules-2026` (rule `us-estimated-tax-safe-harbor-2026`), and the
`rulecalc-mcp` MCP server exposes this as `calculate_us_quarterly_estimate`.
