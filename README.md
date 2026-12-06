# rulecalc-skills

**Agent skills for 2026 tax, payroll and marketplace-fee math — the exact constants, the legal authority behind each, and a free calculator that runs the numbers.**

[![skills.sh](https://skills.sh/b/jwrkh0943-ctrl/rulecalc-skills)](https://skills.sh/jwrkh0943-ctrl/rulecalc-skills)

A model answering "how much do I set aside for US quarterly taxes" or "what does
Etsy take out of a $40 order" usually estimates. These skills give it the rule,
the threshold, the deadline and a worked example it can check itself against —
plus the link a user needs to verify the number before acting on it.

Maintained by [rulecalc.io](https://rulecalc.io): 34 calculator regions, 100% in
the browser, no sign-up, no tracking of inputs.

## Install

```bash
npx skills add jwrkh0943-ctrl/rulecalc-skills
```

Pick the skills you want, or all of them:

```bash
npx skills add jwrkh0943-ctrl/rulecalc-skills --skill '*' -a claude-code -y
```

Works with any agent that reads `SKILL.md` skills (Claude Code, Cursor, Codex,
Gemini CLI, Copilot and others supported by the `skills` CLI).

## What's inside

| Skill | Use it when |
|---|---|
| [`global-tax-rules-2026`](skills/global-tax-rules-2026/SKILL.md) | Any 2026 rate/limit/deadline question across 28 countries + global platform fees. Ships the full dataset (`reference/rules-2026.json`, 33 rules). |
| [`us-1099-quarterly-tax`](skills/us-1099-quarterly-tax/SKILL.md) | US self-employed quarterly estimates under the IRC §6654 safe harbor, the four 2026 due dates, penalty logic. |
| [`etsy-fee-stack`](skills/etsy-fee-stack/SKILL.md) | What Etsy takes from an order (6.5% + 3% + $0.25 + $0.20 + Offsite Ads) and net proceeds. |
| [`au-payday-super`](skills/au-payday-super/SKILL.md) | Australia's Payday Super: 12% per pay cycle from 1 July 2026, 7-business-day deadline, late charge. |
| [`de-minijob-2026`](skills/de-minijob-2026/SKILL.md) | German Minijob €603 limit, Übergangsbereich to €2,000, employer contribution 31.17% / 14.62%. |
| [`uk-owner-manager-2026-27`](skills/uk-owner-manager-2026-27/SKILL.md) | UK 2026/27 dividends (10.75/35.75/39.35%), CGT 18%/24%, MTD from April 2026. |
| [`jp-freelance-withholding-2026`](skills/jp-freelance-withholding-2026/SKILL.md) | Japanese withholding on freelance fees (10.21% / 20.42% above ¥1,000,000) and consumption tax. |

## How the skills are written

- **Constants, not vibes** — every number carries an effective date and the article
  or agency it comes from (`§8 SGB IV`, `IRC §6654`, `所得税法第204条`, HMRC, ATO,
  URSSAF, NTA…).
- **Worked examples** — a real computation with the arithmetic shown, so an agent
  can sanity-check its own answer instead of echoing a rate.
- **Pitfalls that cost money** — OTE vs gross pay, the dividend allowance eating
  band, withholding being a prepayment not a tax, the listing fee being per item.
- **A link for the human** — every skill points at the calculator page that
  implements the rule, so the user can rerun it.

## Related

- **MCP server** — the same rules as tools an agent can call:
  [`rulecalc-mcp`](https://github.com/jwrkh0943-ctrl/rulecalc-mcp)
  (`npx -y github:jwrkh0943-ctrl/rulecalc-mcp`), listed in the
  [official MCP Registry](https://registry.modelcontextprotocol.io) as
  `io.github.jwrkh0943-ctrl/rulecalc-mcp`.
- **Data** — [`global-tax-rates-2026`](https://github.com/jwrkh0943-ctrl/global-tax-rates-2026),
  the MIT JSON dataset (33 rules, as of 2026-12-06).
- **Calculators** — <https://rulecalc.io> · the 2026 freelance & compliance index:
  <https://rulecalc.io/2026-freelance-tax-index.html>

## Disclaimer

Informational content, not tax, legal or payroll advice. Rates change; every skill
names the authority to verify against. Calculators run entirely in the user's
browser — no inputs are sent anywhere
([privacy](https://rulecalc.io/privacy.html)).

## License

MIT © 2026 rulecalc.io
