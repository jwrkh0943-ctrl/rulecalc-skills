---
name: au-payday-super
description: Calculate Australia's Payday Super — 12% super guarantee paid with every pay cycle from 1 July 2026, the 7-business-day deadline and the late-payment charge. Use when an Australian employer or payroll user asks how much super is due per pay run, when it must be paid, or what a late payment costs.
---

# Australia Payday Super

From **1 July 2026** super is no longer quarterly: it is paid with the pay cycle
it belongs to. The rule changes both the amount and the timing, and getting the
timing wrong triggers the super guarantee charge.

## When to use

- "How much super do I pay on this pay run?"
- "When is super due now?"
- "What happens if I am late?"

## Constants (from 2026-07-01)

| Item | Value |
|---|---|
| Super guarantee rate | **12%** of ordinary time earnings (OTE) |
| Payment deadline | within **7 business days** of the end of the pay cycle |
| Late charge | super guarantee charge (SGC) + general interest charge + administrative uplift of up to **60%** (not tax-deductible) |

Authority: Australian Taxation Office (ATO), Payday Super. Calculator:
<https://rulecalc.io/au-calc/payday-super-calculator.html>

## Procedure

1. Take **ordinary time earnings** for the pay cycle — not total salary. Overtime,
   some allowances and reimbursements sit outside OTE.
2. `super = 0.12 × OTE` for that cycle.
3. State the deadline as 7 business days after the cycle ends, and the date.
4. Annualise only for illustration (`per-cycle × cycles per year`), and label it
   as an estimate — the obligation is per cycle.
5. If the user is late, do not just show interest: point at the SGC, which is
   based on salary, not on the unpaid super, plus the uplift.

## Worked example

Monthly OTE of $5,000:

- Super per cycle: 12% × 5,000 = **$600**, due within 7 business days of month end.
- Annualised illustration: 600 × 12 = $7,200 on $60,000 of OTE.

## Pitfalls

- **OTE ≠ gross pay.** Including overtime inflates the contribution and is a
  common audit finding.
- The 12% rate is reached on 1 July 2026; earlier cycles use the earlier rate.
- **Contractors** are usually outside super unless they are paid mainly for labour.
- Choosing a super fund for a new employee (stapled fund rules) is a separate
  step — flag it rather than guessing a fund.

## Disclaimer

Not payroll or legal advice. Confirm against the ATO before a pay run.

## Related

`global-tax-rules-2026` (rule `au-payday-super-2026`); the `rulecalc-mcp` server
exposes `calculate_au_payday_super`.
