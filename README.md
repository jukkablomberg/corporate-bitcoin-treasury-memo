# Corporate Bitcoin Treasury Memo

**A methodology for evaluating a 1% / 2.5% / 5% Bitcoin treasury allocation at a Finnish or Nordic listed corporate.**

Open-source framework. Private engagement layer.

---

## What this is

A complete, reusable methodology for producing a board-ready memo that answers a single question:

> *Should [Company] add Bitcoin to its treasury, and if yes, how?*

The repository contains:

- A nine-section memo template covering executive summary, precedents, quantitative stress test, custody options, accounting and tax treatment under Finnish IFRS, MiCA implications for listed corporates, an operational playbook, peer benchmarking, and recommendations.
- A plain-text CSV stress-test input template and the formulas to evaluate a 1% / 2.5% / 5% BTC allocation against a company's historical EBITDA volatility.
- A standing write-up of IFRS 9 vs IAS 38 treatment under the recent fair-value-option amendment, with Finnish Verohallinto context.
- A custody-vendor comparison rubric (criteria only — no vendor-specific scoring).
- A references folder of public peer benchmarks: MSTR, Strategy filings, Tesla, Block, Semler, AIMCo holdings, and the major Bitcoin treasury databases.
- One redacted sample deliverable using a fictional "Mid-Cap Industrial Plc" — what a finished memo actually looks like.

## Who this is for

Primarily:

- CFOs, Group CFOs, and Treasury Directors at Helsinki-listed (or Nordic-listed) mid-cap companies considering a treasury Bitcoin allocation.
- Board chairs and audit committee chairs who need a single source for the corporate-treasury Bitcoin question.
- Independent advisors and Big-4 teams who want a public-methodology starting point.

Secondarily: any operator, founder, or family-office principal evaluating the same question.

## Why this is open

The moat is not the framework. The moat is operator credibility plus the Finnish/EU operating context — and the buyer who values transparency self-selects. The same logic that makes Anthropic's prompting documentation a free product, Stripe Atlas a free product, and the OWASP top-ten a free product: the public methodology *is* the marketing.

A live engagement on a specific company in a specific quarter remains a paid service. Engagement-layer artifacts — actual delivered memos, client-specific stress-test outputs, board presentations with company names — never enter this repository.

## How to use

If you are a CFO or treasurer:

1. Read `methodology/01-executive-summary.md` to see what a completed memo answers.
2. Open `analysis/stress-test-input-template.csv`. Fill in your company's last 8 quarters of cash position, net income, EBITDA, and your reference equity index. The accompanying `analysis/stress-test-methodology.md` documents every cell.
3. Skim `accounting/ifrs-finnish-treatment.md` to understand how a BTC position would appear on your balance sheet under IFRS 9 / IAS 38 fair-value-option after the 2025 amendment.
4. Skim `custody/comparison-rubric.md` for the questions you would ask a custodian.

If you want a full engagement: see [Engaging NorthPoint](#engaging-northpoint) below.

If you are an advisor or auditor: fork the repo, propose changes via pull request, run the methodology against your client.

## Engaging NorthPoint

A 4-week fixed-fee engagement (~€80–180k depending on scope) produces:

- A delivered 30–50 page board-ready memo applying this methodology to your company.
- A 60-minute workshop with the CFO and Treasurer.
- A 30-minute board presentation, optionally with the author in the room.
- A signed-deliverable contract under Finnish law, fixed scope, no execution mandate, advisor-only positioning.

Contact: Jukka Blomberg — `jukka@northpoint.fi` — Helsinki.

General inquiries: `info@northpoint.fi`.

## About the author

Jukka Blomberg is the author of the forthcoming *Finnish Sovereign Bitcoin Reserve Whitepaper* (May 2026), ex-CMO of two international crypto exchanges (BTCC and Cobo), and a Helsinki-based independent advisor on cryptoasset marketing compliance (MiCA, FCA, GDPR) and corporate Bitcoin strategy.

## License

Released under the MIT License — see [LICENSE](LICENSE). You may use, fork, modify, and redistribute this methodology for any purpose, commercial or non-commercial. Attribution appreciated but not required.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Pull requests welcome on factual corrections, IFRS / tax updates, additional peer benchmarks, and translation (Finnish, Swedish, Norwegian, Danish, Estonian).

## Disclaimer

This methodology is informational. It does not constitute investment advice, legal advice, tax advice, or a recommendation to acquire any asset. Companies considering a treasury Bitcoin allocation should consult their own legal, tax, and audit counsel. The author accepts no liability for decisions made on the basis of this material.
