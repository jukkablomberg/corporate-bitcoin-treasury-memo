# Section 5 · Accounting and Tax Treatment

**Audience:** CFO, group financial controller, external auditor, audit committee. **Length:** 3–5 pages. **Tone:** technical, sourced.

## Purpose of this section

A treasury Bitcoin allocation's accounting treatment determines its P&L volatility, its balance-sheet presentation, and its deferred-tax footprint. Finnish listed corporates report under IFRS as endorsed by the EU. This section produces the audit-defensible position on the company's preferred treatment.

The full standing write-up of Finnish IFRS treatment is at `accounting/ifrs-finnish-treatment.md`. This section names the questions and the choices.

## The three accounting paths under IFRS

| Path | Standard | Treatment | P&L volatility |
|---|---|---|---|
| **A. Intangible asset, cost less impairment** | IAS 38 default | Carried at cost; impaired only on objective indication; no upward revaluation | Low (only impairments hit P&L) |
| **B. Intangible asset, fair-value option** | IAS 38 (amended 2025) | Carried at fair value; gains and losses through other comprehensive income (OCI) | Medium (revaluation in OCI, not P&L) |
| **C. Financial asset, fair-value through P&L** | IFRS 9 if held for trading or designated FVTPL | Carried at fair value; gains and losses through P&L | High (every quarter mark-to-market hits earnings) |

**Path A** is the most conservative. It is also the most criticised: when BTC rallies, the asset stays at cost, materially understating equity book value. This drives subsequent IFRS guidance toward Path B.

**Path B** became available to most jurisdictions after the IAS 38 fair-value-option amendment (effective 1 January 2025 for IFRS-as-endorsed-by-EU). For most Finnish listed corporates holding BTC as a strategic reserve (not for trading), Path B is the default recommendation.

**Path C** is appropriate only if the company is genuinely holding BTC for trading purposes — which contradicts the treasury-reserve framing. Not normally recommended for treasury allocations.

## Decision questions for the board

1. Is BTC being held as a *strategic reserve* (Path B is appropriate) or as a *trading asset* (Path C is appropriate)?
2. Does the company want quarterly mark-to-market to flow through P&L or through OCI?
3. What is the implication for EPS guidance and analyst expectations?
4. Is the company's external auditor comfortable with the chosen path? *(This question must be answered before, not after, the board approves the allocation.)*
5. What is the company's policy for partial unwinds — first-in-first-out, weighted-average, or specific-identification?

## Finnish tax treatment

For a Finnish-resident company holding BTC as a treasury asset:

- **Corporate income tax (yhteisövero)** at 20% applies to realised gains on disposal. Unrealised mark-to-market under Path B (OCI) does not crystallise a tax event.
- **Deferred tax** must be recognised on unrealised gains under Paths B and C, increasing the deferred-tax liability.
- **VAT** (arvonlisävero) — BTC purchases and sales are exempt under CJEU Hedqvist (C-264/14); custody and wallet services are generally VAT-able.
- **Transfer pricing** — if BTC is held in a non-Finnish subsidiary, intra-group transfer pricing on any movement must be at arm's length.

Verohallinto guidance on corporate cryptoasset holdings is referenced in `accounting/ifrs-finnish-treatment.md`; check the date stamp before relying.

## The auditor-engagement question

Before the memo is delivered:

1. The CFO confirms in writing with the external auditor whether they have an existing position on the chosen treatment.
2. If the auditor has not previously audited a BTC position, allocate 2–4 weeks for them to consult their internal financial reporting board before the audit committee meeting.
3. Document the auditor's email confirmation as an annex to the memo.

## Common drafting failures

- Treating accounting as a footnote. The board cares about P&L visibility above all else; this section often determines whether the allocation gets approved.
- Asserting a treatment without naming the auditor's position. Auditor sign-off is the gating condition.
- Confusing IFRS treatment with Finnish-domestic-GAAP treatment. Finnish listed corporates report consolidated under IFRS-as-endorsed-by-EU; standalone statements may use FAS. The memo addresses the consolidated treatment.
- Omitting the deferred-tax discussion. Under Paths B and C this is material.
