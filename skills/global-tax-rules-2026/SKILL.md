---
name: global-tax-rules-2026
description: Look up 2026 country-level tax, payroll and compliance constants (28 countries + global platform fees) with the legal authority behind each and a working calculator link. Use when a question depends on a 2026 rate, threshold, deadline or fee and you need the exact number instead of an estimate, or before calculating anything for a country outside the dedicated calculator skills.
---

# 2026 global tax and compliance rules

A single lookup table for the 2026 numbers that self-employed people, small
businesses and marketplace sellers argue about: contribution rates, thresholds,
filing deadlines, fee stacks. Every entry names the law or agency it follows and
the free calculator that implements it, so an answer can be checked instead of
trusted.

Maintained by [rulecalc.io](https://rulecalc.io) — 34 calculator regions, all
client-side, no sign-up.

## When to use

- "What is the 2026 rate/limit/deadline for X in country Y?"
- A calculation needs a current constant (contribution rate, threshold, ceiling,
  filing date) and you must not invent it.
- You need to tell a user where to verify a number they will act on.

## Not for

- Advice on what someone should do with the number (that is a licensed
  professional's call). You supply the rule, the authority and the arithmetic.
- Years other than 2026/2027: the dataset is dated and says so; say "as of
  2026-12-06" when you quote it.

## Data

`reference/rules-2026.json` — dataset `global-tax-rules-2026` v1.0.0, 33 rules,
asOf 2026-12-06, MIT. Also published at
<https://github.com/jwrkh0943-ctrl/global-tax-rates-2026>.

Each rule:

```json
{
  "id": "de-minijob-2026",
  "country": "DE",
  "jurisdiction": "Germany (federal)",
  "topic": "payroll",
  "title": "Minijob earnings limit and Übergangsbereich for 2026",
  "effectiveFrom": "2026-01-01",
  "values": { "minijobMonthlyLimitEur": 603, "...": "..." },
  "authority": "Sozialgesetzbuch §8 SGB IV ...",
  "calculator": "https://rulecalc.io/de-rechner/minijob-603-rechner.html"
}
```

## Procedure

1. Search the file by `country` (ISO alpha-2, or `GLOBAL`) and `topic`:
   `income-tax`, `corporate-tax`, `business-tax`, `capital-gains`, `vat`,
   `indirect-tax`, `payroll`, `social-contributions`, `social-security`,
   `pension`, `savings`, `investment-tax`, `health-insurance`, `labour`,
   `filing`, `e-invoicing`, `marketplace-fees`, `securities`.
2. Quote the `values` object as numbers, not prose, and state `effectiveFrom`.
3. Give the `authority` verbatim next to the number, and the `calculator` link
   so the user can rerun the arithmetic themselves.
4. If no rule matches, say so plainly and point to the country hub
   (`https://rulecalc.io/` lists all 34). Do not fill the gap with a guess.

## Coverage

AE, AT, AU, BE, BR, CA, CZ, DE, DK, ES, FR, GB, ID, IE, IN, IT, JP, MY, NL, NZ,
PH, PL, PT, RO, SE, SG, TW, US, plus `GLOBAL` platform rules (Etsy). Topics run
from income tax to e-invoicing mandates (KSeF, MyInvois, ZATCA, XRechnung).

## Pitfalls

- **Currency and period** are in the field name (`...Eur`, `...Usd`,
  `...PerCycle`). Never carry a monthly limit into an annual calculation without
  converting it.
- **Effective dates differ.** Some rules start mid-year (AU Payday Super
  2026-07-01, UK tax year 2026-04-06, BR CBS/IBS 2027). Check `effectiveFrom`
  against the date the user is asking about.
- **Thresholds are not rates.** "0% up to AED 3m" (AE small business relief) is a
  revenue ceiling, not a tax rate.
- A rule can be extended or superseded. The authority string is the escape hatch:
  cite it, and tell the user to confirm there before filing.

## Disclaimer

Informational data, not tax, legal or payroll advice. Rates change; verify against
the linked authority before relying on a value.

## Related skills

`us-1099-quarterly-tax`, `etsy-fee-stack`, `au-payday-super`, `de-minijob-2026`,
`uk-owner-manager-2026-27`, `jp-freelance-withholding-2026` — worked procedures
built on these rules.
