---
name: de-minijob-2026
description: Check a German salary against the 2026 Minijob limit (€603/month), the Übergangsbereich (€603.01–€2,000) and the flat employer contribution (31.17% commercial / 14.62% private household). Use when a German employer or employee asks whether a job is a Minijob, what it costs the employer, or where the reduced-contribution band starts and ends.
---

# German Minijob (2026)

"Minijob" is a legal status with its own contribution rules, not just a small
salary. €603 a month is the line for 2026, and the band above it behaves
differently again.

## When to use

- "Is €X a Minijob?"
- "What does a Minijob cost me as the employer?"
- "Where does the Übergangsbereich start?"

## Constants (2026)

| Item | Value |
|---|---|
| Minijob ceiling | **€603 / month** (€7,236 / year) |
| Übergangsbereich (transition band) | €603.01 – **€2,000** / month |
| Employer contribution, commercial | **31.17%** of wages (flat) |
| Employer contribution, private household | **14.62%** |
| Statutory minimum wage | €13.90 / hour |
| Employee contribution inside a Minijob | none (exempt) |

Authority: Sozialgesetzbuch §8 SGB IV (Minijob) and §20 Abs. 2a SGB IV;
Mindestlohn 2026 of €13.90. Calculator:
<https://rulecalc.io/de-rechner/minijob-603-rechner.html>

## Procedure

1. Compare **monthly** gross earnings to €603 and €2,000.
2. `≤ €603` → Minijob: employee pays no social contributions; employer pays the
   flat percentage for its type.
3. `€603.01 – €2,000` → Übergangsbereich: the employee share ramps up on a sliding
   formula instead of the flat rate. Say that, and hand the exact split to the
   calculator rather than inventing a formula.
4. `> €2,000` → regular employment: normal contribution rates both sides.
5. Convert an hourly figure first if the user gives one (× hours), and check the
   result against the minimum wage.

## Worked example

€500/month, commercial employer:

- ≤ €603 → **Minijob**
- Employer flat contribution: 31.17% × 500 = **€155.85 / month**
- Employee: 0% social contributions (income tax may still apply under the
  Minijob tax options).

At €1,200: inside the Übergangsbereich — not a Minijob, and not full regular
contributions either.

## Pitfalls

- **The ceiling is monthly, not annual.** A €700 December bonus can push one month
  over the line; consecutive excess months end Minijob status.
- The 31.17% is the employer's **total** flat burden (health, pension, care,
  unemployment plus the Umlagen) — do not add a second set of percentages.
- A Minijob can still be income-taxed (Pauschalabgabe or individual assessment).
- **Private household** (cleaning, childcare) uses 14.62%, not 31.17%.
- The band upper limit and rate change most years; this is the 2026 figure.

## Disclaimer

Not tax or payroll advice. Confirm with the Minijob-Zentrale or a Steuerberater.

## Related

`global-tax-rules-2026` (rules `de-minijob-2026`, `de-kleinunternehmer-2025`);
the `rulecalc-mcp` server exposes `calculate_de_minijob`.
