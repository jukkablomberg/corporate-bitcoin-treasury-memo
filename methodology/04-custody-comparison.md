# Section 4 · Custody Comparison

**Audience:** CFO, treasurer, audit committee, head of internal audit, named board IT-risk owner. **Length:** 3–4 pages. **Tone:** procurement-grade, vendor-neutral.

## Purpose of this section

A Bitcoin treasury allocation has two components: the asset and the custody arrangement. Boards routinely approve the asset and reject the custody. This section produces the custodian shortlist, the rubric used to compare them, and the recommended structure.

The full comparison rubric (criteria only, no vendor-specific scoring) is maintained at `custody/comparison-rubric.md`.

## Custody categories realistically available to a Finnish listed corporate

| Category | Examples | Typical fit |
|---|---|---|
| Institutional qualified custodian (US-regulated) | Coinbase Custody Trust, Anchorage Digital Bank, BitGo Trust Company | Most common for €5M–€500M positions; battle-tested operationally |
| Institutional qualified custodian (EU-regulated) | Komainu (Jersey + MiCA EU), Bitstamp Custody, Boerse Stuttgart Digital Custody | Preferred for boards with explicit EU-jurisdiction preference |
| Bank-affiliated custody | DZ Bank, BBVA Switzerland, SEBA / AMINA Bank (Switzerland) | Preferred where the company already has a banking relationship and wants minimal new counterparty exposure |
| Self-custody with MPC infrastructure | Fireblocks, Copper, Cobo Custody | Lowest counterparty risk but highest internal operational lift; typically requires a dedicated treasury operations function |
| Hybrid (insured cold + MPC hot) | Some custodians offer both | Preferred at €50M+ positions where operational rebalancing matters |

## The eight-criterion rubric

Score each shortlisted custodian against eight criteria. The rubric file in `custody/comparison-rubric.md` documents each criterion in full; this section names them for board navigation.

1. **Regulatory regime** — under whose supervision does the custodian operate, and is that regime acceptable to your audit committee?
2. **Asset segregation** — are client assets held in a segregated account legally bankruptcy-remote from the custodian's own balance sheet?
3. **Insurance** — what is the explicit insurance cover, what perils does it cover, what is the deductible, who is the insurer?
4. **Audit transparency** — does the custodian provide SOC 2 Type II reports, proof-of-reserves, and a named external auditor?
5. **Operational cost** — annual custody fee (typically 25–75 bps), transaction fees, withdrawal fees, minimum-balance fees.
6. **Withdrawal mechanics** — multi-sig requirements, time-locks, named-signatory governance, recovery procedures.
7. **Geographic and tax considerations** — does custodian jurisdiction trigger any Finnish tax-residence issue for the asset? Does it limit MiCA passporting?
8. **Reporting integration** — do they provide quarter-end mark-to-market in the company's reporting currency, with auditor-ready exports?

## Recommended shortlist process

1. Issue an information request to 4–6 custodians from at least two categories (institutional qualified + bank-affiliated).
2. Score against the eight-criterion rubric.
3. Eliminate any custodian with a score of zero on a single deal-breaker criterion (regulatory regime, asset segregation, insurance).
4. Reference-check the final 2: ask each for two existing clients of comparable size to your treasury position.
5. Recommend one primary custodian and one fallback. The board does not want a single point of failure.

## Drafting notes

- **Never recommend a custodian you have not personally diligenced.** Cite the diligence steps in the memo.
- **Do not score vendors in the public methodology.** Scoring depends on the company; comparison criteria do not.
- **Insurance language is a common board-rejection point.** Quote the insurance policy itself, not the marketing page.
- **Self-custody is rarely the right answer for a listed corporate.** It exists as an option in this section primarily to allow the board to dismiss it on the record.

## Common drafting failures

- Recommending a single custodian without a fallback.
- Confusing insurance ("if the custodian fails, do we recover?") with cyber cover ("if the custodian is hacked, do we recover?"). These are different policies.
- Omitting the withdrawal-mechanics question. Boards care intensely about whether one person at the company can withdraw the position.
