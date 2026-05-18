# Custodian Comparison Rubric

**Purpose:** A standing checklist of the eight criteria used to compare Bitcoin custodians for a corporate treasury allocation. The rubric is comparison-criteria only — no vendor-specific scoring is published in this repository.

## How to use

For each shortlisted custodian (typically 4–6 in a procurement round), score against each criterion below. The scoring scale, weightings, and final decision belong inside the engagement and are not version-controlled here.

## Criterion 1 — Regulatory regime

**Question.** Under whose supervision does the custodian operate?

**What to look for.**

- The custodian is a regulated entity under a named regulator (e.g. NYDFS trust charter, OCC national trust bank, FCA registration, BaFin licence, FINMA approval, MiCA CASP authorisation).
- The regulator has prior experience supervising digital-asset custody.
- The custodian is current on all required regulatory filings; check the regulator's public register.

**Common failures.**

- "Registered" without "regulated." Many custodians use the word loosely.
- Reliance on a single licence in a single jurisdiction with no operational redundancy.

## Criterion 2 — Asset segregation

**Question.** Are client assets held in a segregated account legally bankruptcy-remote from the custodian's own balance sheet?

**What to look for.**

- A legal opinion from the custodian's counsel stating segregation and bankruptcy-remoteness, addressable to the client.
- On-chain wallets held in addresses that are not commingled with custodian operating funds.
- Audit reports confirming segregation in practice (not just in policy).

**Common failures.**

- "Pooled" custody arrangements where assets are commingled across clients.
- "Beneficial ownership" arrangements that may not survive bankruptcy proceedings in the custodian's jurisdiction.

## Criterion 3 — Insurance

**Question.** What is the explicit insurance cover, what perils does it cover, what is the deductible, who is the insurer?

**What to look for.**

- Insurance certificate (not just a marketing-page assertion).
- Specie cover (loss from physical theft of keys) and crime cover (loss from internal fraud or external attack).
- Insurer is a named, rated underwriter (Lloyd's syndicate, Marsh, AON, or equivalent).
- The insured limit is sized appropriately for the position; per-incident vs aggregate limits clarified.

**Common failures.**

- Marketing pages that reference "industry-leading insurance" without naming the underwriter or the policy limits.
- Cover that excludes the specific peril most likely to occur (e.g. covers physical theft but not insider compromise).

## Criterion 4 — Audit transparency

**Question.** Does the custodian provide SOC 2 Type II reports, proof-of-reserves, and a named external auditor?

**What to look for.**

- SOC 2 Type II report current within the last 12 months, available under NDA.
- ISAE 3402 or equivalent for European clients.
- Proof-of-reserves attestation by a named external accountant, with the attestation date and scope.
- Auditor is a Big-4 firm or a named specialist firm.

**Common failures.**

- "Proof of reserves" that is a self-published wallet list with no auditor attestation.
- SOC 2 Type I (point-in-time) presented as if it were Type II (over a period).

## Criterion 5 — Operational cost

**Question.** What is the all-in annual cost of custody?

**What to look for.**

- Custody fee in basis points per annum (typical range 25–75 bps for institutional positions).
- Per-transaction fees for acquisitions, disposals, and internal movements.
- Withdrawal fees (especially relevant if the company expects to move position between custodians).
- Minimum balance fees; minimum monthly fees.
- Storage type included (hot, warm, cold) and any surcharge for higher security tiers.

**Common failures.**

- Headline custody fees that exclude transaction costs. Compute the all-in expected cost over 3 years.
- Minimum-balance fees that materially raise the effective rate for positions below €5M.

## Criterion 6 — Withdrawal mechanics

**Question.** Who at the company is required to authorise a withdrawal, and what is the protocol?

**What to look for.**

- Multi-signature requirements (typical: 3-of-5 or 2-of-3 with at least one custodian-side signer).
- Time-lock options (e.g. 24–72 hour withdrawal delay configurable by the client).
- Recovery procedures for lost or compromised signing devices.
- Approved-address whitelists (preventing withdrawal to unapproved addresses without an out-of-band confirmation).

**Common failures.**

- A single-signer override at the custodian-side that bypasses the multi-sig.
- No defined recovery procedure for lost devices; recovery becomes a custom engagement.

## Criterion 7 — Geographic and tax considerations

**Question.** Does the custodian's jurisdiction trigger any Finnish (or relevant European) tax-residence issue for the asset? Does it limit MiCA passporting?

**What to look for.**

- For Finnish-resident-company holdings, custody in an EU/EEA-regulated entity is typically preferred.
- US-regulated trust banks are widely accepted but may introduce US-tax-reporting overhead.
- A custody arrangement that creates a permanent establishment in another jurisdiction is to be avoided.

**Common failures.**

- Choosing a custodian on operational grounds without consulting tax counsel on permanent-establishment risk.

## Criterion 8 — Reporting integration

**Question.** Does the custodian provide quarter-end mark-to-market in the company's reporting currency, with auditor-ready exports?

**What to look for.**

- API or scheduled exports to the company's treasury management system.
- Quarter-end statement in EUR (for Finnish IFRS reporting) with prior-period comparatives.
- Independent valuation source for mark-to-market (not the custodian's internal price).
- Ability to deliver auditor-ready confirmations to the external auditor at year-end.

**Common failures.**

- Custodian's mark-to-market is sourced from a single exchange and lags consensus pricing.
- No auditor-confirmation workflow; the company's external auditor has to chase manually.

## Output

The output of a custodian comparison run is a scoring matrix (criteria × custodians), a recommendation of one primary and one fallback, and a one-paragraph rationale for the choice. Both the matrix and the rationale belong in the engagement deliverable, not in this repository.
